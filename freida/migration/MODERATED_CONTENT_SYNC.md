# Syncing Moderated Content Between Environments

## Overview

This document describes how to sync pending draft revisions (moderated content) from one Drupal environment to another. This was developed after a TEST→PROD database copy overwrote 23 pending draft revisions that existed on PROD.

## The Problem

**Scenario:** PROD had 23 survey nodes with unpublished draft revisions (editorial changes awaiting review). A database sync from TEST overwrote PROD, losing these drafts.

**Why it's complex:**
- Drupal's Content Moderation creates separate revision records for drafts
- Survey nodes reference **paragraph entities** for Program Director and Program Contact
- Paragraphs have their own revision system
- Entity reference fields store both `target_id` AND `target_revision_id`
- Revision IDs are auto-incremented and differ across environments

## What We Tried (And Why It Failed)

### Approach 1: Raw SQL Export/Import

**What we did:**
1. Exported `node_revision`, `node_field_revision` tables
2. Exported all `node_revision__field_*` tables (124 tables)
3. Exported `content_moderation_state_field_revision`
4. Remapped revision IDs to avoid conflicts

**Problems encountered:**

| Issue | Cause | Symptom |
|-------|-------|---------|
| "Program Director required" | Paragraph entities missing | Form validation failed |
| Paragraph exists but empty | `target_revision_id` mismatch | Field showed empty |
| Duplicate key error | Moderation state conflicts | Save failed |
| First/Last name empty | Paragraph field tables not exported | Validation failed |

**Lesson:** Drupal's entity system has deep dependencies. Raw SQL misses layers.

### Approach 2: Entity API (What Worked)

**Key insight:** Let Drupal handle the complexity. Export field VALUES, not database rows.

## The Solution

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     SOURCE (LOCAL)                          │
│  ┌─────────────┐    ┌──────────────┐    ┌───────────────┐  │
│  │ Node Draft  │───▶│ Export Script│───▶│ JSON File     │  │
│  │ Revision    │    │ (PHP)        │    │ (Field Values)│  │
│  └─────────────┘    └──────────────┘    └───────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     TARGET (PROD)                           │
│  ┌───────────────┐    ┌──────────────┐    ┌─────────────┐  │
│  │ JSON File     │───▶│ Import Script│───▶│ New Draft   │  │
│  │ (Field Values)│    │ (PHP)        │    │ Revision    │  │
│  └───────────────┘    └──────────────┘    └─────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### What Gets Exported

```json
{
  "47116": {
    "nid": 47116,
    "title": "Florida State University...",
    "bundle": "survey_2025",
    "fields": {
      "field_first_year_salary": [{"value": "65000"}],
      "field_total_positions": [{"value": "4"}],
      // ... 100+ fields
    },
    "paragraphs": {
      "field_program_contact": [{
        "type": "program_individual",
        "fields": {
          "field_first_name": [{"value": "Hanna"}],
          "field_last_name": [{"value": "Lewis"}],
          "field_email": [{"value": "hlewis@datfl.com"}],
          "field_phone": [{"value": "8508774134"}]
        }
      }],
      "field_program_director": [{...}]
    }
  }
}
```

### What Import Does

1. Loads current published node on target
2. Creates NEW revision (Drupal assigns IDs)
3. Sets all field values from JSON
4. For paragraph fields:
   - Creates NEW paragraph entities
   - Sets paragraph field values
   - Drupal handles references automatically
5. Sets `moderation_state = 'draft'`
6. Saves

**Key benefit:** No ID conflicts because Drupal generates all IDs fresh.

## Step-by-Step Process

### Prerequisites

- SSH access to source and target environments
- Drush available on both
- List of node IDs to sync

### Step 1: Identify Draft Revisions (Source)

```bash
lando drush sqlq "
SELECT n.nid, n.vid as published, MAX(nfr.vid) as draft
FROM node_field_data n
JOIN node_field_revision nfr ON n.nid = nfr.nid
WHERE nfr.vid > n.vid
GROUP BY n.nid, n.vid
"
```

### Step 2: Create Export Script

Save as `export_drafts.php`:

```php
<?php
$nids = [47116, 48016, ...]; // Your node IDs

$storage = \Drupal::entityTypeManager()->getStorage('node');
$database = \Drupal::database();

$paragraph_fields = ['field_program_director', 'field_program_contact'];
$para_field_list = [
  'field_first_name', 'field_last_name', 'field_middle_name',
  'field_suffix', 'field_degrees', 'field_email',
  'field_phone', 'field_phone_ext', 'field_fax', 'field_address',
];

$skip_fields = [
  'nid', 'vid', 'uuid', 'langcode', 'type', 'revision_timestamp',
  'revision_uid', 'revision_log', 'status', 'uid', 'title', 'created',
  'changed', 'promote', 'sticky', 'default_langcode', 'revision_default',
  'revision_translation_affected', 'moderation_state', 'path', 'metatag',
];

$export = [];

foreach ($nids as $nid) {
  $current_vid = $database->query(
    "SELECT vid FROM node_field_data WHERE nid = :nid",
    [':nid' => $nid]
  )->fetchField();

  $draft_vid = $database->query(
    "SELECT MAX(vid) FROM node_field_revision WHERE nid = :nid AND vid > :vid",
    [':nid' => $nid, ':vid' => $current_vid]
  )->fetchField();

  if (!$draft_vid) continue;

  $draft = $storage->loadRevision($draft_vid);
  if (!$draft) continue;

  $export[$nid] = [
    'nid' => $nid,
    'title' => $draft->getTitle(),
    'bundle' => $draft->bundle(),
    'fields' => [],
    'paragraphs' => [],
  ];

  foreach ($draft->getFields() as $field_name => $field) {
    if (in_array($field_name, $skip_fields)) continue;

    if (in_array($field_name, $paragraph_fields)) {
      foreach ($field as $delta => $item) {
        $para = $item->entity;
        if ($para) {
          $para_data = ['type' => $para->bundle(), 'fields' => []];
          foreach ($para_field_list as $pf) {
            if ($para->hasField($pf)) {
              $para_data['fields'][$pf] = $para->get($pf)->getValue();
            }
          }
          $export[$nid]['paragraphs'][$field_name][$delta] = $para_data;
        }
      }
    } else {
      $value = $field->getValue();
      if (!empty($value)) {
        $export[$nid]['fields'][$field_name] = $value;
      }
    }
  }
}

file_put_contents('/tmp/draft_export.json', json_encode($export, JSON_PRETTY_PRINT));
echo "Exported " . count($export) . " drafts\n";
```

### Step 3: Run Export (Source)

```bash
lando drush php:script export_drafts.php
# Output: Exported 23 drafts
```

### Step 4: Create Import Script

Save as `import_drafts.php`:

```php
<?php
$json_file = '/tmp/draft_export.json';
$export = json_decode(file_get_contents($json_file), TRUE);

$node_storage = \Drupal::entityTypeManager()->getStorage('node');
$para_storage = \Drupal::entityTypeManager()->getStorage('paragraph');

foreach ($export as $nid => $data) {
  echo "Processing node $nid...\n";

  $node = $node_storage->load($nid);
  if (!$node) {
    echo "  Node not found, skipping\n";
    continue;
  }

  try {
    $node->setNewRevision(TRUE);
    $node->setRevisionLogMessage('Restored draft from sync');

    // Set regular fields
    foreach ($data['fields'] as $field_name => $value) {
      if ($node->hasField($field_name)) {
        $node->set($field_name, $value);
      }
    }

    // Handle paragraph fields
    foreach ($data['paragraphs'] as $field_name => $para_items) {
      $new_paragraphs = [];
      foreach ($para_items as $para_data) {
        $para = $para_storage->create(['type' => $para_data['type']]);
        foreach ($para_data['fields'] as $pf_name => $pf_value) {
          if ($para->hasField($pf_name) && !empty($pf_value)) {
            $para->set($pf_name, $pf_value);
          }
        }
        $para->setParentEntity($node, $field_name);
        $para->save();
        $new_paragraphs[] = [
          'target_id' => $para->id(),
          'target_revision_id' => $para->getRevisionId(),
        ];
      }
      $node->set($field_name, $new_paragraphs);
    }

    $node->set('moderation_state', 'draft');
    $node->save();
    echo "  SUCCESS: VID " . $node->getRevisionId() . "\n";

  } catch (\Exception $e) {
    echo "  ERROR: " . $e->getMessage() . "\n";
  }
}
```

### Step 5: Deploy to Target

```bash
# Upload files
rsync -avz /tmp/draft_export.json /tmp/import_drafts.php user@target:~/

# Copy to accessible location
ssh user@target "cp ~/draft_export.json ~/import_drafts.php /tmp/"

# Run import
ssh user@target "cd /path/to/docroot && drush php:script /tmp/import_drafts.php"

# Clear cache
ssh user@target "cd /path/to/docroot && drush cr"
```

### Step 6: Verify

```bash
# Check moderation queue
ssh user@target "cd /path/to/docroot && drush sqlq \"
SELECT COUNT(*) FROM content_moderation_state_field_revision
WHERE moderation_state = 'draft'
AND content_entity_id IN (47116, 48016, ...)
\""

# Verify paragraph data
ssh user@target "cd /path/to/docroot && drush php:eval '
\$node = \Drupal::entityTypeManager()->getStorage(\"node\")->load(47116);
\$contact = \$node->get(\"field_program_contact\")->entity;
echo \$contact->get(\"field_first_name\")->value;
'"
```

## Gotchas & Lessons Learned

### 1. Paragraph Entities Have Deep Dependencies

```
Node Revision
  └── node_revision__field_program_director
        └── target_id (paragraph ID)
        └── target_revision_id (paragraph revision ID)
              └── paragraphs_item_revision
                    └── paragraph_revision__field_first_name
                    └── paragraph_revision__field_last_name
                    └── paragraph_revision__field_email
                    └── ... (many more)
```

**Lesson:** Always trace entity references to the leaf level.

### 2. Revision IDs Are Environment-Specific

Each environment has its own auto-increment sequences. You cannot copy revision IDs between environments.

**Lesson:** Export VALUES, not IDs. Let the target generate its own IDs.

### 3. Content Moderation State Is Separate

The `content_moderation_state` entity tracks moderation separately from the node revision. If you manipulate node revisions directly, moderation state can get out of sync.

**Lesson:** Use `$node->set('moderation_state', 'draft')` and let Drupal handle the rest.

### 4. Entity References Store Two IDs

Entity reference fields (like paragraph references) store:
- `target_id`: The entity ID
- `target_revision_id`: The specific revision

If `target_revision_id` doesn't exist on the target, the reference appears empty.

**Lesson:** Create new entities on import; don't try to reference existing IDs.

### 5. Test on DEV/TEST First

Always run the import on non-production first. We caught several issues on DEV that would have broken PROD.

## When to Use This

- After database syncs that overwrite editorial changes
- Migrating draft content between environments
- Recovering lost drafts from backups
- Syncing specific content without full DB copy

## Files

- `scripts/migration/export_drafts.php` - Export script
- `scripts/migration/import_drafts.php` - Import script
- `scripts/migration/MODERATED_CONTENT_SYNC.md` - This documentation

## Related

- Drupal Content Moderation: https://www.drupal.org/docs/8/core/modules/content-moderation
- Paragraphs module: https://www.drupal.org/project/paragraphs
