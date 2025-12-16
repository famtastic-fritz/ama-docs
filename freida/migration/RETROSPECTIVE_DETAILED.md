# December 2025 Dataload - Detailed Retrospective

## Purpose

This document examines every step we took during the December 2025 dataload, what went wrong, why it went wrong, and exactly how we would do it differently with the knowledge we have now.

---

## Timeline of Events

### Phase 1: Initial Migration Attempt

#### What We Did
```bash
# Step 1: Loaded fresh PROD database locally
lando drush sql-drop -y
gunzip -c freida_prod_backup.sql.gz | lando drush sql-cli

# Step 2: Updated CSV files in source_files/
cp ~/Downloads/FREIDA.PROGRAM.csv docroot/modules/custom/freida_migration/source_files/
# ... (all CSV files)

# Step 3: Ran migration with --update flag
cd docroot
bash ../scripts/migration/migrate-update.sh -a local -g none -r none -o no
# This runs: lando drush mim freida_migration_* --update
```

#### What Went Wrong
- Migration completed "successfully" but 21 new programs were missing sponsor/participant institutions
- We didn't know this until user verification days later

#### Root Cause Analysis
The `--update` flag only re-processes records that exist in the migration map. New programs in the CSV were:
1. Created by `freida_migration_program_prt1` (Step 12)
2. But `freida_migration_program_affiliated_institutions` (Step 13) ran with `--update`
3. Step 13 checked its own map - new programs weren't in IT yet
4. Result: Programs exist but affiliations never imported

#### How We Should Have Done It

**Before any migration:**
```bash
# 1. Extract program IDs from CSV
cut -d'|' -f1 docroot/modules/custom/freida_migration/source_files/FREIDA.PROGRAM.csv | \
  tail -n +2 | sort -u > /tmp/csv_programs.txt

# 2. Get program IDs from migration map
lando drush sqlq "SELECT DISTINCT sourceid1 FROM migrate_map_freida_migration_program_prt1" | \
  grep -v '^$' | grep -v '^sourceid1$' | grep -v -E '^(\+|-)' | sort -u > /tmp/map_programs.txt

# 3. Find NEW programs (in CSV but not in map)
comm -23 /tmp/csv_programs.txt /tmp/map_programs.txt > /tmp/new_programs.txt
NEW_COUNT=$(wc -l < /tmp/new_programs.txt)

# 4. If new programs exist, import them FIRST without --update
if [ "$NEW_COUNT" -gt 0 ]; then
  NEW_IDS=$(cat /tmp/new_programs.txt | tr '\n' ',' | sed 's/,$//')

  # Import in correct order: survey → years → expanded → website → program
  lando drush mim freida_migration_survey_2025 --idlist="$NEW_IDS"
  lando drush mim freida_migration_program_years --idlist="$NEW_IDS"
  lando drush mim freida_migration_program_expanded --idlist="$NEW_IDS"
  lando drush mim freida_migration_program_website --idlist="$NEW_IDS"
  lando drush mim freida_migration_program_prt1 --idlist="$NEW_IDS"

  # Now affiliations can find these programs
  lando drush mim freida_migration_program_affiliated_institutions
fi

# 5. THEN run full migration with --update
bash ../scripts/migration/migrate-update.sh -a local -g none -r none -o no
```

**Key insight:** The migration system has an implicit dependency graph. New records must traverse the graph WITHOUT --update first.

---

### Phase 2: Verification Failure

#### What We Did
```bash
# After migration, we tried to verify programs existed
lando drush sqlq "SELECT COUNT(*) FROM node_field_data WHERE title IN ('1201200001', '1202800007', ...)"
# Result: 0
```

#### What Went Wrong
- Query returned 0, causing panic that programs weren't created
- We wasted hours investigating a non-problem

#### Root Cause Analysis
Program titles are descriptive names like "Mayo Clinic Alix School of Medicine Anesthesiology Program", NOT numeric Program IDs like "1201200001". The Program ID is stored in `node__field_program_id`, not `node_field_data.title`.

#### How We Should Have Done It
```bash
# CORRECT: Query the field table, not the base table
lando drush sqlq "
  SELECT COUNT(DISTINCT p.field_program_id_value)
  FROM node__field_program_id p
  JOIN node_field_data n ON p.entity_id = n.nid
  WHERE n.type = 'program'
  AND p.field_program_id_value IN ('1201200001', '1202800007', ...)
"

# Or for a single program with all details:
lando drush sqlq "
  SELECT
    n.nid,
    n.title,
    p.field_program_id_value as program_id,
    s.field_sponsor_institution_target_id as sponsor_nid,
    i.field_institution_target_id as institution_nid
  FROM node_field_data n
  JOIN node__field_program_id p ON n.nid = p.entity_id
  LEFT JOIN node__field_sponsor_institution s ON n.nid = s.entity_id
  LEFT JOIN node__field_institution i ON n.nid = i.entity_id
  WHERE n.type = 'program'
  AND p.field_program_id_value = '1201200001'
"
```

**Key insight:** Always trace from field name → field table name. In Drupal:
- `field_program_id` → `node__field_program_id`
- `field_sponsor_institution` → `node__field_sponsor_institution`
- Base entity data → `node_field_data`

---

### Phase 3: drush sqlq Output Parsing Bug

#### What We Did
```bash
# In detection script:
QUERY_OUTPUT=$(lando drush sqlq "SELECT DISTINCT sourceid1 FROM migrate_map_freida_migration_program_prt1")
echo "$QUERY_OUTPUT" | grep -v '^$' | sort -u > /tmp/map_programs.txt
```

#### What Went Wrong
- Script reported 13,953 "new" programs when only 21 were actually new
- New program import phase was skipped entirely

#### Root Cause Analysis
`drush sqlq` returns formatted output including:
```
+---------------+
| sourceid1     |
+---------------+
| 1100621001    |
| 1100621002    |
+---------------+
```

Our filter (`grep -v '^$'`) only removed empty lines, leaving:
- Header row: `sourceid1`
- Border lines: `+---------------+`

When compared with CSV file, everything appeared "new".

#### How We Should Have Done It
```bash
# CORRECT: Filter ALL non-data output
QUERY_OUTPUT=$(lando drush sqlq "SELECT DISTINCT sourceid1 FROM migrate_map_freida_migration_program_prt1")
echo "$QUERY_OUTPUT" | \
  grep -v '^$' | \                    # Remove empty lines
  grep -v '^sourceid1$' | \           # Remove header row
  grep -v -E '^(\+|-)' | \            # Remove border lines (+---, ----)
  grep -v -E '^\|' | \                # Remove any pipe-formatted lines
  sed 's/^[[:space:]]*//;s/[[:space:]]*$//' | \  # Trim whitespace
  sort -u > /tmp/map_programs.txt

# Or better: Use drush with --format option
lando drush sqlq "SELECT DISTINCT sourceid1 FROM migrate_map_freida_migration_program_prt1" --format=list
```

**Key insight:** Never trust raw drush sqlq output for programmatic parsing. Always:
1. Use `--format=list` or `--format=csv` if available
2. Filter headers, borders, and formatting characters
3. Test with `wc -l` and spot-check output

---

### Phase 4: SSH/Upload Issues

#### What We Did
```bash
# Initial upload attempt
scp freida_migrated.sql.gz freida.test@freidastg.ssh.prod.acquia-sites.com:/tmp/
```

#### What Went Wrong
1. SSH failed with "Host key verification failed"
2. Upload to /tmp/ was lost when Acquia cleaned the directory
3. Large file uploads failed mid-transfer with no resume capability

#### Root Cause Analysis
1. Acquia rotates server IPs; known_hosts had stale entries
2. Acquia periodically cleans /tmp/ on all servers
3. scp has no built-in resume capability

#### How We Should Have Done It
```bash
# 1. Pre-flight SSH check with auto-fix
ssh_preflight() {
  local HOST=$1

  # Remove stale entries
  ssh-keygen -R "$HOST" 2>/dev/null

  # Add fresh key
  ssh-keyscan -H "$HOST" >> ~/.ssh/known_hosts 2>/dev/null

  # Test connection
  ssh -o ConnectTimeout=10 -o BatchMode=yes "$HOST" "echo ok" 2>/dev/null
  return $?
}

# 2. Upload to HOME directory, not /tmp/
# 3. Use rsync with resume capability
rsync -avz --progress --partial \
  -e "ssh -o StrictHostKeyChecking=no -o ServerAliveInterval=5 -o TCPKeepAlive=yes" \
  freida_migrated.sql.gz \
  freida.test@freidastg.ssh.prod.acquia-sites.com:~/

# 4. Auto-retry on failure
MAX_RETRIES=100
RETRY_COUNT=0
while [ $RETRY_COUNT -lt $MAX_RETRIES ]; do
  rsync ... && break
  RETRY_COUNT=$((RETRY_COUNT + 1))
  echo "Retry $RETRY_COUNT of $MAX_RETRIES..."
  sleep 5
done
```

**Key insight:** For Acquia specifically:
- Upload to `~/` (home directory), never `/tmp/`
- Use rsync with `--partial` for resume
- Pre-scan SSH host keys before any operation
- Use SSH keepalive to prevent timeouts

---

### Phase 5: SAML Configuration After DB Import

#### What We Did
```bash
# After importing DB on TEST
# Tried to log in via SAML
# Got redirect errors
```

#### What Went Wrong
- DB import from PROD overwrote 6 SAML settings
- PROD SAML config points to prod URLs, not test URLs
- Login completely broken

#### Root Cause Analysis
SAML authentication settings are stored in database config. When we import PROD DB to TEST:
- `login_redirect_url`: https://freida.ama-assn.org → should be https://freida-test.ama-assn.org
- `sp_entity_id`: https://freida-admin.ama-assn.org → should be https://freida-admin-test.ama-assn.org
- (4 more settings similarly wrong)

#### How We Should Have Done It

**Option A: Config Import (Recommended)**
```bash
# After DB import, import config from repo
cd /var/www/html/freida.test/docroot
../vendor/bin/drush cim -y
../vendor/bin/drush cr
```

The config files in `conf/drupal/config/sync/` contain correct per-environment settings.

**Option B: Manual Fix (if config import not possible)**
```bash
# Create a function to fix all 6 settings
fix_saml_test() {
  local DRUSH="../vendor/bin/drush"
  $DRUSH cset samlauth.authentication login_redirect_url 'https://freida-test.ama-assn.org/' -y
  $DRUSH cset samlauth.authentication logout_redirect_url 'https://fsso-test.ama-assn.org/account/logout?returnurl=https://freida-test.ama-assn.org' -y
  $DRUSH cset samlauth.authentication error_redirect_url 'https://freida-test.ama-assn.org/' -y
  $DRUSH cset samlauth.authentication sp_entity_id 'https://freida-admin-test.ama-assn.org' -y
  $DRUSH cset samlauth.authentication idp_single_sign_on_service 'https://fsso-test.ama-assn.org/amafim/sps/AMASaml20/saml20/logininitial?NameIdFormat=email&PartnerId=https://freida-admin-test.ama-assn.org' -y
  $DRUSH cset samlauth.authentication idp_single_log_out_service 'https://fsso-test.ama-assn.org/amafim/sps/AMASaml20/saml20/slo?RequestBinding=HTTPRedirect' -y
  $DRUSH cr
}
```

**Key insight:** SAML fix must be part of every non-PROD deployment. Build it into the deployment script, not as an afterthought.

---

### Phase 6: TEST→PROD Database Copy

#### What We Did
```bash
# Attempted to copy TEST database to PROD
lando acli api:environments:database-copy \
  66391-ec74ae55-13e5-4b4b-81a1-3bf0d1738780 \  # PROD env
  freida \
  66392-ec74ae55-13e5-4b4b-81a1-3bf0d1738780   # TEST env (source)
```

#### What Went Wrong
- Error: "A database cannot be copied to an environment that is currently in production mode"
- Confusion between Acquia Production Mode and Drupal Maintenance Mode

#### Root Cause Analysis
Two completely different systems:

| System | Level | Purpose | Command |
|--------|-------|---------|---------|
| Acquia Production Mode | Platform | Prevents DB copies TO environment | `acli api:environments:production-mode-disable` |
| Drupal Maintenance Mode | Application | Shows "under maintenance" to users | `drush state:set system.maintenance_mode 1` |

We tried to disable Drupal maintenance mode, but the blocker was Acquia Production Mode.

#### How We Should Have Done It
```bash
# 1. Disable Acquia Production Mode on PROD
lando acli api:environments:production-mode-disable \
  66391-ec74ae55-13e5-4b4b-81a1-3bf0d1738780

# 2. Enable Drupal Maintenance Mode on PROD (user-facing message)
ssh freida.prod@freida.ssh.prod.acquia-sites.com \
  "cd /var/www/html/freida.prod/docroot && ../vendor/bin/drush state:set system.maintenance_mode 1 -y"

# 3. Perform database copy
lando acli api:environments:database-copy \
  66391-ec74ae55-13e5-4b4b-81a1-3bf0d1738780 \
  freida \
  66392-ec74ae55-13e5-4b4b-81a1-3bf0d1738780 \
  --task-wait

# 4. Disable Drupal Maintenance Mode
ssh freida.prod@freida.ssh.prod.acquia-sites.com \
  "cd /var/www/html/freida.prod/docroot && ../vendor/bin/drush state:set system.maintenance_mode 0 -y && ../vendor/bin/drush cr"

# 5. Re-enable Acquia Production Mode
lando acli api:environments:production-mode-enable \
  66391-ec74ae55-13e5-4b4b-81a1-3bf0d1738780
```

**Key insight:** Know the difference between platform-level and application-level controls. Document the exact commands for each.

---

### Phase 7: Lost Draft Revisions

#### What We Did
After TEST→PROD DB copy, users reported 23 pending drafts were gone.

Initial approach: Raw SQL export/import
```bash
# Exported from LOCAL (which had the drafts)
lando drush sqlq "SELECT * FROM node_revision WHERE vid IN (...)" > node_revision.sql
lando drush sqlq "SELECT * FROM node_field_revision WHERE vid IN (...)" > node_field_revision.sql
# ... 124 more tables

# Imported to PROD with VID remapping
# Result: Drafts appeared but couldn't be saved
```

#### What Went Wrong (Multiple Iterations)

**Iteration 1:** Drafts appeared in queue but "Program Director field is required"
- Cause: `field_program_director` references paragraph entities, not simple values
- We hadn't exported paragraph entities

**Iteration 2:** Exported paragraph entities, still got empty fields
- Cause: `target_revision_id` in node references pointed to LOCAL revision IDs
- PROD had different revision IDs for same paragraphs

**Iteration 3:** Fixed revision IDs, got duplicate key error
- Cause: Content moderation state conflicts
- Previous failed attempts left orphaned records

**Iteration 4:** Cleared conflicts, but "First Name, Last Name required"
- Cause: Paragraph FIELD tables weren't exported
- `paragraphs_item` exists but `paragraph__field_first_name` was empty

#### Root Cause Analysis
Drupal's entity system has deep, nested dependencies:

```
Node Draft Revision
├── node_revision (row)
├── node_field_revision (row)
├── node_revision__field_program_director
│   ├── target_id (paragraph entity ID)
│   └── target_revision_id (paragraph revision ID) ← MUST MATCH TARGET ENV
│       └── paragraphs_item_revision
│           ├── paragraph_revision__field_first_name
│           ├── paragraph_revision__field_last_name
│           ├── paragraph_revision__field_email
│           └── ... (10+ more field tables)
└── content_moderation_state_field_revision
```

Raw SQL export missed multiple layers. Each environment has its own auto-increment sequences for revision IDs.

#### How We Should Have Done It

**Use Drupal Entity API instead of raw SQL:**

```php
<?php
// export_drafts.php - Run on SOURCE environment
$nids = [47116, 48016, ...]; // Node IDs with drafts

$storage = \Drupal::entityTypeManager()->getStorage('node');
$database = \Drupal::database();

// Fields that reference paragraphs
$paragraph_fields = ['field_program_director', 'field_program_contact'];

// All fields on program_individual paragraphs
$para_field_list = [
  'field_first_name', 'field_last_name', 'field_middle_name',
  'field_suffix', 'field_degrees', 'field_email',
  'field_phone', 'field_phone_ext', 'field_fax', 'field_address',
];

// Fields to skip (computed, internal)
$skip_fields = [
  'nid', 'vid', 'uuid', 'langcode', 'type', 'revision_timestamp',
  'revision_uid', 'revision_log', 'status', 'uid', 'title', 'created',
  'changed', 'promote', 'sticky', 'default_langcode', 'revision_default',
  'revision_translation_affected', 'moderation_state', 'path',
];

$export = [];

foreach ($nids as $nid) {
  // Find the draft revision (latest VID > published VID)
  $published_vid = $database->query(
    "SELECT vid FROM node_field_data WHERE nid = :nid",
    [':nid' => $nid]
  )->fetchField();

  $draft_vid = $database->query(
    "SELECT MAX(vid) FROM node_field_revision WHERE nid = :nid AND vid > :vid",
    [':nid' => $nid, ':vid' => $published_vid]
  )->fetchField();

  if (!$draft_vid) continue;

  // Load the draft revision via Entity API
  $draft = $storage->loadRevision($draft_vid);
  if (!$draft) continue;

  $export[$nid] = [
    'nid' => $nid,
    'title' => $draft->getTitle(),
    'bundle' => $draft->bundle(),
    'fields' => [],
    'paragraphs' => [],
  ];

  // Export all field VALUES (not database rows)
  foreach ($draft->getFields() as $field_name => $field) {
    if (in_array($field_name, $skip_fields)) continue;

    if (in_array($field_name, $paragraph_fields)) {
      // Extract paragraph field values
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

// Write JSON (not SQL)
file_put_contents('/tmp/draft_export.json', json_encode($export, JSON_PRETTY_PRINT));
echo "Exported " . count($export) . " drafts\n";
```

```php
<?php
// import_drafts.php - Run on TARGET environment
$export = json_decode(file_get_contents('/tmp/draft_export.json'), TRUE);

$node_storage = \Drupal::entityTypeManager()->getStorage('node');
$para_storage = \Drupal::entityTypeManager()->getStorage('paragraph');

foreach ($export as $nid => $data) {
  $node = $node_storage->load($nid);
  if (!$node) continue;

  // Create NEW revision (Drupal assigns IDs)
  $node->setNewRevision(TRUE);
  $node->setRevisionLogMessage('Restored draft from sync');

  // Set regular field values
  foreach ($data['fields'] as $field_name => $value) {
    if ($node->hasField($field_name)) {
      $node->set($field_name, $value);
    }
  }

  // Handle paragraphs - CREATE NEW entities
  foreach ($data['paragraphs'] as $field_name => $para_items) {
    $new_paragraphs = [];
    foreach ($para_items as $para_data) {
      // Create fresh paragraph (Drupal generates IDs)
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

  // Set as draft
  $node->set('moderation_state', 'draft');
  $node->save();

  echo "Created draft for node $nid (VID {$node->getRevisionId()})\n";
}
```

**Key insight:** Export VALUES, not database rows. Let Drupal create fresh entities with appropriate IDs for the target environment. This eliminates all revision ID mismatch problems.

---

### Phase 8: Entity Queue Issues After DB Copy

#### What We Did
After DB copy to PROD, users couldn't log in or saw broken front-end.

#### What Went Wrong
Entity queues (`announcement_banner`, `system_wide_message`) referenced node IDs that existed on TEST but not PROD (or had different content).

#### How We Should Have Done It
```php
// Clear problematic entity queues after DB copy
$queues_to_clear = ['announcement_banner', 'system_wide_message'];

foreach ($queues_to_clear as $queue_name) {
  $subqueue = \Drupal::entityTypeManager()
    ->getStorage('entity_subqueue')
    ->load($queue_name);
  if ($subqueue) {
    $subqueue->set('items', []);
    $subqueue->save();
    echo "Cleared queue: $queue_name\n";
  }
}
```

Add this to post-import steps:
```bash
ssh freida.prod@freida.ssh.prod.acquia-sites.com "cd /var/www/html/freida.prod/docroot && \
  ../vendor/bin/drush ev '\$q = \\Drupal::entityTypeManager()->getStorage(\"entity_subqueue\")->load(\"announcement_banner\"); if(\$q){\$q->set(\"items\",[]);\$q->save();}' && \
  ../vendor/bin/drush ev '\$q = \\Drupal::entityTypeManager()->getStorage(\"entity_subqueue\")->load(\"system_wide_message\"); if(\$q){\$q->set(\"items\",[]);\$q->save();}' && \
  ../vendor/bin/drush cr"
```

---

## Summary: Key Principles Learned

### 1. Understand Dependency Graphs Before Acting
- Migration steps have implicit dependencies
- Entity references have multiple levels (entity → revision → field tables)
- Map the FULL graph before any export/import operation

### 2. Test Parsing/Filtering Logic Separately
- drush sqlq output varies by context
- Always verify parsed output with `wc -l` and spot checks
- Use structured output formats (`--format=list`) when available

### 3. Use APIs, Not Raw SQL for Complex Operations
- Drupal Entity API handles revision IDs, references, dependencies
- Raw SQL requires knowledge of every table and relationship
- Export VALUES, import as new entities

### 4. Build Verification Into Every Step
- Verify counts after migrations
- Verify field values after imports
- Use correct field tables for queries

### 5. Document Environment-Specific Differences
- SAML URLs differ per environment
- Entity queues may reference different content
- Acquia Production Mode is separate from Drupal Maintenance Mode

### 6. Plan for Failure and Resume
- Use rsync --partial for resumable uploads
- Upload to persistent locations (~/), not temporary (/tmp/)
- Pre-check SSH connectivity before long operations

### 7. Automate Lessons Into Scripts
- Every manual fix should become a script function
- Every gotcha should become a pre-flight check
- Document WHY, not just WHAT
