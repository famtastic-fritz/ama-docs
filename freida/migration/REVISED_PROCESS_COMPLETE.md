# FREIDA Data Migration - Revised Complete Process

## Document Purpose

This document describes the complete, revised end-to-end process for FREIDA data migrations, incorporating all lessons learned from December 2025. It is designed to be:

1. **Executable** - Every step has exact commands
2. **Verifiable** - Every step has verification checks
3. **Recoverable** - Every failure point has a recovery path
4. **Autonomous** - Can run unattended after configuration

---

## Process Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        FREIDA DATA MIGRATION PROCESS                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                   │
│  │ PHASE 1      │    │ PHASE 2      │    │ PHASE 3      │                   │
│  │ Preparation  │───▶│ Local Setup  │───▶│ Pre-Migration│                   │
│  │ (Manual)     │    │ (Automated)  │    │ Analysis     │                   │
│  └──────────────┘    └──────────────┘    └──────────────┘                   │
│         │                   │                   │                            │
│         ▼                   ▼                   ▼                            │
│  • Get CSV files     • Load PROD DB      • Detect new programs              │
│  • Review changes    • Start Lando       • Identify dependencies            │
│  • Backup plan       • Verify CSVs       • Plan import order                │
│                                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                   │
│  │ PHASE 4      │    │ PHASE 5      │    │ PHASE 6      │                   │
│  │ FULL DATA    │───▶│ Export       │───▶│ Server       │                   │
│  │ LOAD(4-5 hr) │    │ (10 min)     │    │ Preflight    │                   │
│  └──────────────┘    └──────────────┘    └──────────────┘                   │
│         │                   │                   │                            │
│         ▼                   ▼                   ▼                            │
│  • Import new first  • SQL dump         • SSH connectivity                  │
│  • FULL migration    • Gzip compress    • Disk space                        │
│  • All 14,000 pgms   • SHA256 checksum  • Drush availability                │
│                                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                   │
│  │ PHASE 7      │    │ PHASE 8      │    │ PHASE 9      │                   │
│  │ Deploy       │───▶│ Post-Deploy  │───▶│ Verification │                   │
│  │ (per env)    │    │ Config       │    │ & Cleanup    │                   │
│  └──────────────┘    └──────────────┘    └──────────────┘                   │
│         │                   │                   │                            │
│         ▼                   ▼                   ▼                            │
│  • Upload (rsync)    • SAML config      • Node counts                       │
│  • Import (nohup)    • Entity queues    • Field verification                │
│  • Wait/monitor      • Cache clear      • User acceptance                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Phase 1: Preparation (Manual)

### 1.1 Obtain CSV Files

**Source:** MERI team provides updated CSV files

**Files required:**
```
FREIDA.PROGRAM.csv                    # Core program data
FREIDA.PROGRAM_INDIVIDUAL.csv         # Directors/contacts
FREIDA.PROGRAM_YEAR.csv               # Year-specific data
FREIDA.EXPANDED_PROGRAM.csv           # Extended program info
FREIDA.PROGRAM_AFFILIATN.csv          # Institution affiliations
FREIDA.PROGRAM_WEBSITE.csv            # Website URLs
```

**Verification:**
```bash
# Check file existence and row counts
for f in FREIDA.PROGRAM.csv FREIDA.PROGRAM_INDIVIDUAL.csv FREIDA.PROGRAM_YEAR.csv \
         FREIDA.EXPANDED_PROGRAM.csv FREIDA.PROGRAM_AFFILIATN.csv FREIDA.PROGRAM_WEBSITE.csv; do
  if [ -f "$f" ]; then
    ROWS=$(wc -l < "$f")
    echo "$f: $ROWS rows"
  else
    echo "MISSING: $f"
  fi
done

# Check delimiter (should be pipe |)
head -1 FREIDA.PROGRAM.csv | grep -o '|' | wc -l
# Expected: Many pipes (depends on column count)

# Check encoding
file FREIDA.PROGRAM.csv
# Expected: "ASCII text" or "UTF-8 Unicode text"
```

### 1.2 Review Changes

**Identify what changed:**
```bash
# Compare program counts
OLD_COUNT=$(wc -l < old_FREIDA.PROGRAM.csv)
NEW_COUNT=$(wc -l < new_FREIDA.PROGRAM.csv)
echo "Programs: $OLD_COUNT → $NEW_COUNT (diff: $((NEW_COUNT - OLD_COUNT)))"

# Find new program IDs
cut -d'|' -f1 old_FREIDA.PROGRAM.csv | tail -n +2 | sort > /tmp/old_programs.txt
cut -d'|' -f1 new_FREIDA.PROGRAM.csv | tail -n +2 | sort > /tmp/new_programs.txt
comm -13 /tmp/old_programs.txt /tmp/new_programs.txt > /tmp/added_programs.txt
echo "New programs: $(wc -l < /tmp/added_programs.txt)"

# Find removed program IDs
comm -23 /tmp/old_programs.txt /tmp/new_programs.txt > /tmp/removed_programs.txt
echo "Removed programs: $(wc -l < /tmp/removed_programs.txt)"
```

### 1.3 Create Backup Plan

**Document rollback strategy:**
```
Rollback Plan for [DATE] Data Load
==================================
1. PROD DB backup location: ~/freida_backup_before_[DATE].sql.gz
2. Rollback command: gunzip -c ~/freida_backup_before_[DATE].sql.gz | drush sql-cli
3. Estimated rollback time: 30-45 minutes
4. Notification list: [names/emails]
5. Decision maker: [name]
```

---

## Phase 2: Local Setup (Automated)

### 2.1 Start Local Environment

```bash
# Navigate to project root
cd /Users/fmedine/Sites/freida

# Start Lando
lando start

# Verify Lando is running
lando drush status | grep -E "Drupal version|Database|Site URI"
# Expected output shows Drupal version, database connection, site URL
```

**Verification:**
```bash
# Test database connection
lando drush sqlq "SELECT 1" 2>/dev/null
if [ $? -eq 0 ]; then
  echo "✓ Database connection OK"
else
  echo "✗ Database connection FAILED"
  exit 1
fi
```

### 2.2 Load Production Database

**Why:** Start with current PROD state to ensure migration updates existing data correctly.

```bash
# Download latest PROD backup (if not already have it)
# Option A: From Acquia backup
lando acli api:applications:database-backup-download \
  ec74ae55-13e5-4b4b-81a1-3bf0d1738780 \
  freida \
  --environment=66391-ec74ae55-13e5-4b4b-81a1-3bf0d1738780 \
  --latest

# Option B: Create fresh backup and download
ssh freida.prod@freida.ssh.prod.acquia-sites.com \
  "cd /var/www/html/freida.prod/docroot && ../vendor/bin/drush sql-dump --gzip > ~/freida_prod_$(date +%Y%m%d).sql.gz"
rsync -avz --progress freida.prod@freida.ssh.prod.acquia-sites.com:~/freida_prod_*.sql.gz ./
```

**Import locally:**
```bash
# Drop existing database
lando drush sql-drop -y

# Import with optimizations
gunzip -c freida_prod_YYYYMMDD.sql.gz | lando drush sql-cli

# Alternative: Use helper script for faster import
./scripts/migration/helpers/import_db.sh freida_prod_YYYYMMDD.sql.gz
```

**Verification:**
```bash
# Check node counts match PROD
lando drush sqlq "SELECT type, COUNT(*) as count FROM node_field_data GROUP BY type ORDER BY count DESC"
# Expected: program ~14000, survey_2025 ~14000, institution ~2000, etc.
```

### 2.3 Update CSV Source Files

```bash
# Copy new CSV files to migration source directory
cp ~/Downloads/FREIDA.*.csv docroot/modules/custom/freida_migration/source_files/

# Verify files in place
ls -la docroot/modules/custom/freida_migration/source_files/FREIDA.*.csv
```

**Verification:**
```bash
# Check each file is readable and has expected columns
for f in docroot/modules/custom/freida_migration/source_files/FREIDA.*.csv; do
  COLS=$(head -1 "$f" | grep -o '|' | wc -l)
  ROWS=$(wc -l < "$f")
  echo "$(basename $f): $ROWS rows, $((COLS+1)) columns"
done
```

---

## Phase 3: Pre-Migration Analysis

### 3.1 Detect New Programs

**Critical:** New programs must be imported FIRST, before running `--update` migration.

```bash
# Extract program IDs from CSV
cut -d'|' -f1 docroot/modules/custom/freida_migration/source_files/FREIDA.PROGRAM.csv | \
  tail -n +2 | \
  sort -u > /tmp/csv_programs.txt

# Get program IDs from migration map
# CRITICAL: Use --format=list to avoid parsing issues with table formatting
lando drush sqlq "SELECT DISTINCT sourceid1 FROM migrate_map_freida_migration_program_prt1" --format=list 2>/dev/null | \
  grep -v '^$' | \
  sort -u > /tmp/map_programs.txt

# Sanity check: Verify we got reasonable output
MAP_LINE_COUNT=$(wc -l < /tmp/map_programs.txt)
if [ "$MAP_LINE_COUNT" -lt 1000 ]; then
  echo "⚠️  WARNING: Only $MAP_LINE_COUNT programs in map - expected ~14000"
  echo "Check if drush sqlq output is correct"
fi

# Find NEW programs (in CSV but not in map)
comm -23 /tmp/csv_programs.txt /tmp/map_programs.txt > /tmp/new_programs.txt

# Report
CSV_COUNT=$(wc -l < /tmp/csv_programs.txt)
MAP_COUNT=$(wc -l < /tmp/map_programs.txt)
NEW_COUNT=$(wc -l < /tmp/new_programs.txt)

echo "Programs in CSV:    $CSV_COUNT"
echo "Programs in map:    $MAP_COUNT"
echo "NEW programs:       $NEW_COUNT"

if [ "$NEW_COUNT" -gt 0 ]; then
  echo ""
  echo "⚠️  NEW PROGRAMS DETECTED - Must import these FIRST"
  echo "Program IDs:"
  cat /tmp/new_programs.txt
fi
```

**Store for later use:**
```bash
if [ "$NEW_COUNT" -gt 0 ]; then
  NEW_IDS=$(cat /tmp/new_programs.txt | tr '\n' ',' | sed 's/,$//')
  echo "$NEW_IDS" > /tmp/new_program_ids.txt
  # CRITICAL: Also persist the count for later phases
  echo "$NEW_COUNT" > /tmp/new_program_count.txt
  echo "New program IDs saved to /tmp/new_program_ids.txt"
  echo "New program count saved to /tmp/new_program_count.txt"
fi
```

### 3.2 Identify Pending Draft Revisions (Pre-Migration)

**Why:** Document which nodes have unpublished drafts BEFORE migration, so we can verify they're preserved.

```bash
lando drush sqlq "
  SELECT n.nid, n.title, n.type, MAX(nfr.vid) as draft_vid, n.vid as published_vid
  FROM node_field_data n
  JOIN node_field_revision nfr ON n.nid = nfr.nid
  WHERE nfr.vid > n.vid
  GROUP BY n.nid, n.title, n.type, n.vid
" > /tmp/pre_migration_drafts.txt

DRAFT_COUNT=$(wc -l < /tmp/pre_migration_drafts.txt)
echo "Pending drafts before migration: $DRAFT_COUNT"
```

### 3.3 Create Pre-Migration Snapshot

```bash
# Record current state for comparison
lando drush sqlq "
  SELECT
    (SELECT COUNT(*) FROM node_field_data WHERE type='program') as programs,
    (SELECT COUNT(*) FROM node_field_data WHERE type='survey_2025') as surveys,
    (SELECT COUNT(*) FROM node_field_data WHERE type='institution') as institutions,
    (SELECT COUNT(*) FROM node__field_sponsor_institution) as sponsor_links,
    (SELECT COUNT(*) FROM node__field_participant_institution) as participant_links
" > /tmp/pre_migration_counts.txt

cat /tmp/pre_migration_counts.txt
```

---

## Phase 4: Migration Execution

This phase runs a **COMPLETE data load** - updating ALL ~14,000 programs with current MERI data.

**The Two Steps:**
- **4.1 (Precursor):** Import new programs first using `--idlist` - creates placeholder records
- **4.2 (MAIN EVENT):** Run full migration with `--update` - updates ALL programs (new + existing)

The precursor step exists because `--update` only updates EXISTING records. Without 4.1, new programs would be silently skipped.

### 4.1 Import New Programs First (If Any)

**Critical:** This must happen BEFORE the `--update` migration.

```bash
if [ -f /tmp/new_program_ids.txt ]; then
  NEW_IDS=$(cat /tmp/new_program_ids.txt)
  # Recompute NEW_COUNT from persisted file (in case running in fresh shell)
  if [ -f /tmp/new_program_count.txt ]; then
    NEW_COUNT=$(cat /tmp/new_program_count.txt)
  else
    NEW_COUNT=$(echo "$NEW_IDS" | tr ',' '\n' | wc -l)
  fi

  echo "Importing $NEW_COUNT new programs..."

  # Import in correct order (dependencies matter):
  # 1. Survey nodes first (programs reference these)
  echo "Step 1: Importing surveys for new programs..."
  lando drush mim freida_migration_survey_2025 --idlist="$NEW_IDS"

  # 2. Program years data
  echo "Step 2: Importing program years..."
  lando drush mim freida_migration_program_years --idlist="$NEW_IDS"

  # 3. Expanded program data
  echo "Step 3: Importing expanded program data..."
  lando drush mim freida_migration_program_expanded --idlist="$NEW_IDS"

  # 4. Program websites
  echo "Step 4: Importing program websites..."
  lando drush mim freida_migration_program_website --idlist="$NEW_IDS"

  # 5. Program nodes themselves
  echo "Step 5: Importing program nodes..."
  lando drush mim freida_migration_program_prt1 --idlist="$NEW_IDS"

  # 6. Affiliated institutions
  # NOTE: This migration has a COMPOSITE KEY (program_id + institution_id + type)
  # --idlist does NOT work on composite key migrations!
  # Run WITHOUT --idlist - it will only process new programs since they're now in the map
  echo "Step 6: Importing affiliated institutions for new programs..."
  lando drush mim freida_migration_program_affiliated_institutions
  # The migration will process all records, but only new programs need affiliations

  echo "New program import complete."
fi
```

**Verification after new program import:**
```bash
if [ -f /tmp/new_program_ids.txt ]; then
  # Convert comma-separated to SQL IN clause
  NEW_IDS_SQL=$(cat /tmp/new_program_ids.txt | sed "s/,/','/g" | sed "s/^/'/;s/$/'/")

  # Verify programs created
  CREATED=$(lando drush sqlq "
    SELECT COUNT(DISTINCT p.field_program_id_value)
    FROM node__field_program_id p
    JOIN node_field_data n ON p.entity_id = n.nid
    WHERE n.type = 'program'
    AND p.field_program_id_value IN ($NEW_IDS_SQL)
  ")
  echo "New programs created: $CREATED of $NEW_COUNT"

  # Verify sponsor institutions linked
  WITH_SPONSOR=$(lando drush sqlq "
    SELECT COUNT(DISTINCT p.field_program_id_value)
    FROM node__field_program_id p
    JOIN node_field_data n ON p.entity_id = n.nid
    JOIN node__field_sponsor_institution s ON n.nid = s.entity_id
    WHERE n.type = 'program'
    AND p.field_program_id_value IN ($NEW_IDS_SQL)
  ")
  echo "New programs with sponsor: $WITH_SPONSOR of $NEW_COUNT"
fi
```

### 4.2 Run Full Migration with --update

```bash
cd docroot

# Start time
START_TIME=$(date +%s)
echo "Migration started at $(date)"

# Run migration script
# -a local = local environment
# -g none = no geocoding
# -r none = no revision cleanup
# -o no = not one-only (run all migrations)
bash ../scripts/migration/migrate-update.sh -a local -g none -r none -o no 2>&1 | \
  tee ~/logs/migration-$(date +%Y%m%d%H%M).log

# End time
END_TIME=$(date +%s)
DURATION=$((END_TIME - START_TIME))
echo "Migration completed in $((DURATION / 3600))h $(((DURATION % 3600) / 60))m $((DURATION % 60))s"
```

**Alternative: Unattended execution**
```bash
# Use the wrapper script for fully unattended operation
./scripts/migration/local-migration-run.sh
```

### 4.3 Post-Migration Verification

```bash
# Compare counts to pre-migration
lando drush sqlq "
  SELECT
    (SELECT COUNT(*) FROM node_field_data WHERE type='program') as programs,
    (SELECT COUNT(*) FROM node_field_data WHERE type='survey_2025') as surveys,
    (SELECT COUNT(*) FROM node_field_data WHERE type='institution') as institutions,
    (SELECT COUNT(*) FROM node__field_sponsor_institution) as sponsor_links,
    (SELECT COUNT(*) FROM node__field_participant_institution) as participant_links
" > /tmp/post_migration_counts.txt

echo "=== Count Comparison ==="
echo "Before:"
cat /tmp/pre_migration_counts.txt
echo ""
echo "After:"
cat /tmp/post_migration_counts.txt

# Verify all programs have sponsor institutions
MISSING_SPONSOR=$(lando drush sqlq "
  SELECT COUNT(*)
  FROM node_field_data n
  LEFT JOIN node__field_sponsor_institution s ON n.nid = s.entity_id
  WHERE n.type = 'program'
  AND s.entity_id IS NULL
")
echo "Programs missing sponsor institution: $MISSING_SPONSOR"

# Verify drafts preserved
lando drush sqlq "
  SELECT COUNT(*)
  FROM node_field_data n
  JOIN node_field_revision nfr ON n.nid = nfr.nid
  WHERE nfr.vid > n.vid
" > /tmp/post_migration_drafts.txt

echo "Pending drafts after migration: $(cat /tmp/post_migration_drafts.txt)"
```

### 4.4 Verify Affiliations for New Programs (Critical - The 21-Program Bug Check)

**Why:** This catches the exact bug from December 2025 where programs were CREATED but MISSING affiliations.

This is different from Phase 3's "detect new programs" check:
- Phase 3 detects: Programs in CSV but not yet in migration map (need initial import)
- This check detects: Programs that EXIST in Drupal but LACK sponsor/participant institutions

```bash
# Find programs that exist but are missing sponsor institutions
echo "=== Checking for Programs Missing Affiliations (21-Program Bug Check) ==="

lando drush sqlq "
  SELECT
    p.field_program_id_value as program_id,
    n.title
  FROM node_field_data n
  JOIN node__field_program_id p ON n.nid = p.entity_id
  LEFT JOIN node__field_sponsor_institution s ON n.nid = s.entity_id
  WHERE n.type = 'program'
  AND s.entity_id IS NULL
  ORDER BY p.field_program_id_value
" --format=list > /tmp/programs_missing_sponsor.txt

MISSING_SPONSOR_COUNT=$(wc -l < /tmp/programs_missing_sponsor.txt)

if [ "$MISSING_SPONSOR_COUNT" -gt 0 ]; then
  echo "⚠️  WARNING: $MISSING_SPONSOR_COUNT programs are missing sponsor institutions!"
  echo ""
  echo "These programs exist but have no affiliations (the 21-program bug):"
  head -20 /tmp/programs_missing_sponsor.txt
  echo ""
  echo "Full list saved to: /tmp/programs_missing_sponsor.txt"
  echo ""
  echo "To fix, you may need to:"
  echo "  1. Re-run affiliation migration for these programs"
  echo "  2. Or use direct SQL inserts (see LESSONS_LEARNED.md)"
else
  echo "✓ All programs have sponsor institutions"
fi

# Also check participant institutions
lando drush sqlq "
  SELECT COUNT(*)
  FROM node_field_data n
  LEFT JOIN node__field_participant_institution pi ON n.nid = pi.entity_id
  WHERE n.type = 'program'
  AND pi.entity_id IS NULL
" > /tmp/missing_participant_count.txt

MISSING_PARTICIPANT=$(cat /tmp/missing_participant_count.txt | tr -d '[:space:]')
echo "Programs missing participant institutions: $MISSING_PARTICIPANT"

# Specifically check NEW programs if we imported any
if [ -f /tmp/new_program_ids.txt ]; then
  NEW_IDS_SQL=$(cat /tmp/new_program_ids.txt | sed "s/,/','/g" | sed "s/^/'/;s/$/'/")

  echo ""
  echo "=== Specifically Checking NEW Programs ==="

  NEW_WITH_SPONSOR=$(lando drush sqlq "
    SELECT COUNT(DISTINCT p.field_program_id_value)
    FROM node__field_program_id p
    JOIN node_field_data n ON p.entity_id = n.nid
    JOIN node__field_sponsor_institution s ON n.nid = s.entity_id
    WHERE n.type = 'program'
    AND p.field_program_id_value IN ($NEW_IDS_SQL)
  ")

  NEW_COUNT=$(cat /tmp/new_program_count.txt 2>/dev/null || echo "?")
  echo "New programs with sponsor: $NEW_WITH_SPONSOR of $NEW_COUNT"

  if [ "$NEW_WITH_SPONSOR" != "$NEW_COUNT" ]; then
    echo "⚠️  WARNING: Some new programs are missing sponsors!"
    echo "This is the 21-program bug. Check /tmp/programs_missing_sponsor.txt"
  else
    echo "✓ All new programs have sponsors"
  fi
fi
```

---

## Phase 5: Database Export

### 5.1 Create Export

```bash
cd /Users/fmedine/Sites/freida

# Generate filename with date
EXPORT_FILE="freida_migrated_$(date +%Y%m%d).sql"

# Create SQL dump
lando drush sql-dump --result-file=/app/$EXPORT_FILE

# Compress
gzip $EXPORT_FILE

# Verify
ls -lh ${EXPORT_FILE}.gz
# Expected: 2-4 GB compressed

# Create checksum for verification (SHA256 is more robust than MD5)
shasum -a 256 ${EXPORT_FILE}.gz > ${EXPORT_FILE}.gz.sha256
cat ${EXPORT_FILE}.gz.sha256
# Save just the hash for remote verification
LOCAL_CHECKSUM=$(shasum -a 256 ${EXPORT_FILE}.gz | awk '{print $1}')
echo "$LOCAL_CHECKSUM" > /tmp/export_checksum.txt
echo "Local SHA256: $LOCAL_CHECKSUM"
```

### 5.2 Verify Export Integrity

```bash
# Test the export is valid SQL
gunzip -c ${EXPORT_FILE}.gz | head -100 | grep -E "^(CREATE|INSERT|DROP)"
# Should see SQL statements

# Check file is actually gzipped
file ${EXPORT_FILE}.gz
# Expected: "gzip compressed data"
```

---

## Phase 6: Server Preflight

### 6.1 SSH Connectivity Check

```bash
# Function to test and fix SSH
ssh_preflight() {
  local USER=$1
  local HOST=$2
  local NAME=$3

  echo "Testing SSH to $NAME..."

  # Remove stale known_hosts entry
  ssh-keygen -R "$HOST" 2>/dev/null

  # Add fresh host key
  ssh-keyscan -H "$HOST" >> ~/.ssh/known_hosts 2>/dev/null

  # Test connection
  if ssh -o ConnectTimeout=10 -o BatchMode=yes ${USER}@${HOST} "echo 'SSH OK'" 2>/dev/null; then
    echo "✓ $NAME SSH OK"
    return 0
  else
    echo "✗ $NAME SSH FAILED"
    return 1
  fi
}

# Test all environments
ssh_preflight "freida.dev" "freidadev.ssh.prod.acquia-sites.com" "DEV"
ssh_preflight "freida.test" "freidastg.ssh.prod.acquia-sites.com" "TEST"
ssh_preflight "freida.prod" "freida.ssh.prod.acquia-sites.com" "PROD"
```

### 6.2 Disk Space Check

```bash
check_disk_space() {
  local USER=$1
  local HOST=$2
  local NAME=$3
  local REQUIRED_GB=$4

  AVAIL=$(ssh ${USER}@${HOST} "df -BG ~ | tail -1 | awk '{print \$4}'" | tr -d 'G')

  if [ "$AVAIL" -ge "$REQUIRED_GB" ]; then
    echo "✓ $NAME: ${AVAIL}GB available (need ${REQUIRED_GB}GB)"
    return 0
  else
    echo "✗ $NAME: Only ${AVAIL}GB available (need ${REQUIRED_GB}GB)"
    return 1
  fi
}

# Need ~10GB for upload + import
check_disk_space "freida.dev" "freidadev.ssh.prod.acquia-sites.com" "DEV" 10
check_disk_space "freida.test" "freidastg.ssh.prod.acquia-sites.com" "TEST" 10
check_disk_space "freida.prod" "freida.ssh.prod.acquia-sites.com" "PROD" 10
```

### 6.3 Drush Availability Check

```bash
check_drush() {
  local USER=$1
  local HOST=$2
  local NAME=$3

  DRUSH_VERSION=$(ssh ${USER}@${HOST} "cd /var/www/html/freida.*/docroot && ../vendor/bin/drush --version 2>/dev/null | head -1")

  if [ -n "$DRUSH_VERSION" ]; then
    echo "✓ $NAME: $DRUSH_VERSION"
    return 0
  else
    echo "✗ $NAME: Drush not found or not working"
    return 1
  fi
}

check_drush "freida.dev" "freidadev.ssh.prod.acquia-sites.com" "DEV"
check_drush "freida.test" "freidastg.ssh.prod.acquia-sites.com" "TEST"
check_drush "freida.prod" "freida.ssh.prod.acquia-sites.com" "PROD"
```

---

## Phase 7: Deployment (Per Environment)

### 7.1 Upload Database Dump

**Critical:** Upload to `~/` (home directory), NOT `/tmp/`

```bash
deploy_upload() {
  local USER=$1
  local HOST=$2
  local NAME=$3
  local FILE=$4

  echo "Uploading to $NAME..."

  # Use rsync with resume capability
  rsync -avz --progress --partial \
    -e "ssh -o StrictHostKeyChecking=no -o ServerAliveInterval=5 -o TCPKeepAlive=yes -o ServerAliveCountMax=3" \
    "$FILE" \
    ${USER}@${HOST}:~/

  if [ $? -eq 0 ]; then
    echo "✓ Upload to $NAME complete"

    # Verify file size on server
    REMOTE_SIZE=$(ssh ${USER}@${HOST} "ls -la ~/${FILE##*/} | awk '{print \$5}'")
    LOCAL_SIZE=$(ls -la "$FILE" | awk '{print $5}')

    if [ "$REMOTE_SIZE" != "$LOCAL_SIZE" ]; then
      echo "✗ Size mismatch: local=$LOCAL_SIZE remote=$REMOTE_SIZE"
      return 1
    fi
    echo "✓ File size verified: $REMOTE_SIZE bytes"

    # Verify checksum on server (catches silent corruption)
    if [ -f /tmp/export_checksum.txt ]; then
      LOCAL_CHECKSUM=$(cat /tmp/export_checksum.txt)
      echo "Verifying checksum on $NAME..."
      REMOTE_CHECKSUM=$(ssh ${USER}@${HOST} "shasum -a 256 ~/${FILE##*/} | awk '{print \$1}'" 2>/dev/null)

      if [ "$LOCAL_CHECKSUM" = "$REMOTE_CHECKSUM" ]; then
        echo "✓ Checksum verified: $REMOTE_CHECKSUM"
      else
        echo "✗ Checksum mismatch!"
        echo "  Local:  $LOCAL_CHECKSUM"
        echo "  Remote: $REMOTE_CHECKSUM"
        return 1
      fi
    fi

    return 0
  else
    echo "✗ Upload to $NAME failed"
    return 1
  fi
}

# Upload to each environment
EXPORT_FILE="freida_migrated_$(date +%Y%m%d).sql.gz"
deploy_upload "freida.dev" "freidadev.ssh.prod.acquia-sites.com" "DEV" "$EXPORT_FILE"
deploy_upload "freida.test" "freidastg.ssh.prod.acquia-sites.com" "TEST" "$EXPORT_FILE"
deploy_upload "freida.prod" "freida.ssh.prod.acquia-sites.com" "PROD" "$EXPORT_FILE"
```

### 7.2 Import Database

**Critical:** Use `nohup` so import survives SSH disconnection.

```bash
deploy_import() {
  local USER=$1
  local HOST=$2
  local NAME=$3
  local FILE=$4

  echo "Starting import on $NAME..."

  # Start import with nohup and capture PID
  # NOTE: We track the bash process PID, not mysql (mysql daemon always runs on Acquia)
  ssh ${USER}@${HOST} "cd /var/www/html/freida.*/docroot && \
    nohup bash -c 'gunzip -c ~/${FILE} | ../vendor/bin/drush sql-cli; echo IMPORT_COMPLETE' > ~/import.log 2>&1 & \
    echo \$! > ~/import.pid"

  # Get the PID for monitoring
  IMPORT_PID=$(ssh ${USER}@${HOST} "cat ~/import.pid" 2>/dev/null)
  echo "Import started on $NAME (PID: $IMPORT_PID). Monitoring..."

  # Monitor progress
  local WAIT_TIME=0
  local MAX_WAIT=7200  # 2 hours max
  local CHECK_INTERVAL=60

  while [ $WAIT_TIME -lt $MAX_WAIT ]; do
    sleep $CHECK_INTERVAL
    WAIT_TIME=$((WAIT_TIME + CHECK_INTERVAL))

    # Check if the specific import process is still running
    PROC_RUNNING=$(ssh ${USER}@${HOST} "ps -p $IMPORT_PID -o pid= 2>/dev/null | wc -l" 2>/dev/null || echo "0")

    # Also check log for completion marker
    LOG_COMPLETE=$(ssh ${USER}@${HOST} "grep -c 'IMPORT_COMPLETE' ~/import.log 2>/dev/null" || echo "0")

    if [ "$PROC_RUNNING" = "0" ] || [ "$LOG_COMPLETE" != "0" ]; then
      # Import finished - check success
      IMPORT_RESULT=$(ssh ${USER}@${HOST} "tail -10 ~/import.log" 2>/dev/null)

      if echo "$IMPORT_RESULT" | grep -qi "error\|fatal\|failed"; then
        echo "✗ Import on $NAME failed. Check ~/import.log"
        ssh ${USER}@${HOST} "tail -20 ~/import.log" 2>/dev/null
        return 1
      elif echo "$IMPORT_RESULT" | grep -q "IMPORT_COMPLETE"; then
        echo "✓ Import on $NAME complete ($((WAIT_TIME / 60)) minutes)"
        # Cleanup PID file
        ssh ${USER}@${HOST} "rm -f ~/import.pid" 2>/dev/null
        return 0
      else
        echo "⚠️  Import process ended but completion marker not found"
        echo "Check ~/import.log on $NAME"
        return 1
      fi
    fi

    # Show progress indicator
    LOG_SIZE=$(ssh ${USER}@${HOST} "ls -lh ~/import.log 2>/dev/null | awk '{print \$5}'" || echo "?")
    echo "  Still importing on $NAME... ($((WAIT_TIME / 60)) min elapsed, log size: $LOG_SIZE)"
  done

  echo "✗ Import on $NAME timed out after $((MAX_WAIT / 60)) minutes"
  echo "Process may still be running. Check: ssh ${USER}@${HOST} 'ps -p $IMPORT_PID'"
  return 1
}

# Import on each environment
deploy_import "freida.dev" "freidadev.ssh.prod.acquia-sites.com" "DEV" "$EXPORT_FILE"
deploy_import "freida.test" "freidastg.ssh.prod.acquia-sites.com" "TEST" "$EXPORT_FILE"
deploy_import "freida.prod" "freida.ssh.prod.acquia-sites.com" "PROD" "$EXPORT_FILE"
```

---

## Phase 8: Post-Deployment Configuration

### 8.1 SAML Configuration (DEV/TEST Only)

**Critical:** SAML settings must be fixed after importing PROD database to non-PROD environments.

```bash
fix_saml() {
  local USER=$1
  local HOST=$2
  local NAME=$3
  local ENV_SUFFIX=$4  # "dev" or "test"

  if [ "$NAME" = "PROD" ]; then
    echo "Skipping SAML fix for PROD (not needed)"
    return 0
  fi

  echo "Fixing SAML configuration on $NAME..."

  # Determine correct URLs based on environment
  local BASE_URL
  local ADMIN_URL
  local SSO_URL

  case "$ENV_SUFFIX" in
    dev)
      BASE_URL="https://freida-dev.ama-assn.org"
      ADMIN_URL="https://freida-admin-dev.ama-assn.org"
      SSO_URL="https://fsso-dev.ama-assn.org"
      ;;
    test)
      BASE_URL="https://freida-test.ama-assn.org"
      ADMIN_URL="https://freida-admin-test.ama-assn.org"
      SSO_URL="https://fsso-test.ama-assn.org"
      ;;
  esac

  # Apply SAML configuration
  ssh ${USER}@${HOST} "cd /var/www/html/freida.*/docroot && \
    ../vendor/bin/drush cset samlauth.authentication login_redirect_url '${BASE_URL}/' -y && \
    ../vendor/bin/drush cset samlauth.authentication logout_redirect_url '${SSO_URL}/account/logout?returnurl=${BASE_URL}' -y && \
    ../vendor/bin/drush cset samlauth.authentication error_redirect_url '${BASE_URL}/' -y && \
    ../vendor/bin/drush cset samlauth.authentication sp_entity_id '${ADMIN_URL}' -y && \
    ../vendor/bin/drush cset samlauth.authentication idp_single_sign_on_service '${SSO_URL}/amafim/sps/AMASaml20/saml20/logininitial?NameIdFormat=email&PartnerId=${ADMIN_URL}' -y && \
    ../vendor/bin/drush cset samlauth.authentication idp_single_log_out_service '${SSO_URL}/amafim/sps/AMASaml20/saml20/slo?RequestBinding=HTTPRedirect' -y"

  if [ $? -eq 0 ]; then
    echo "✓ SAML configuration fixed on $NAME"
    return 0
  else
    echo "✗ SAML configuration failed on $NAME"
    return 1
  fi
}

fix_saml "freida.dev" "freidadev.ssh.prod.acquia-sites.com" "DEV" "dev"
fix_saml "freida.test" "freidastg.ssh.prod.acquia-sites.com" "TEST" "test"
```

### 8.2 Clear Entity Queues (If Needed)

**Why:** Entity queues may reference content that doesn't exist in the imported database.

```bash
clear_entity_queues() {
  local USER=$1
  local HOST=$2
  local NAME=$3

  echo "Clearing problematic entity queues on $NAME..."

  ssh ${USER}@${HOST} "cd /var/www/html/freida.*/docroot && \
    ../vendor/bin/drush ev '\
      \$queues = [\"announcement_banner\", \"system_wide_message\"];\
      foreach (\$queues as \$q) {\
        \$subqueue = \\Drupal::entityTypeManager()->getStorage(\"entity_subqueue\")->load(\$q);\
        if (\$subqueue) {\
          \$subqueue->set(\"items\", []);\
          \$subqueue->save();\
          echo \"Cleared: \$q\\n\";\
        }\
      }\
    '"

  echo "✓ Entity queues cleared on $NAME"
}

clear_entity_queues "freida.dev" "freidadev.ssh.prod.acquia-sites.com" "DEV"
clear_entity_queues "freida.test" "freidastg.ssh.prod.acquia-sites.com" "TEST"
clear_entity_queues "freida.prod" "freida.ssh.prod.acquia-sites.com" "PROD"
```

### 8.3 Clear All Caches

```bash
clear_caches() {
  local USER=$1
  local HOST=$2
  local NAME=$3

  echo "Clearing caches on $NAME..."

  ssh ${USER}@${HOST} "cd /var/www/html/freida.*/docroot && \
    ../vendor/bin/drush p:invalidate everything -y 2>/dev/null || true && \
    ../vendor/bin/drush cr"

  echo "✓ Caches cleared on $NAME"
}

clear_caches "freida.dev" "freidadev.ssh.prod.acquia-sites.com" "DEV"
clear_caches "freida.test" "freidastg.ssh.prod.acquia-sites.com" "TEST"
clear_caches "freida.prod" "freida.ssh.prod.acquia-sites.com" "PROD"
```

---

## Phase 9: Verification & Cleanup

### 9.1 Verify Node Counts

```bash
verify_counts() {
  local USER=$1
  local HOST=$2
  local NAME=$3

  echo "Verifying counts on $NAME..."

  ssh ${USER}@${HOST} "cd /var/www/html/freida.*/docroot && \
    ../vendor/bin/drush sqlq \"\
      SELECT\
        (SELECT COUNT(*) FROM node_field_data WHERE type='program') as programs,\
        (SELECT COUNT(*) FROM node_field_data WHERE type='survey_2025') as surveys,\
        (SELECT COUNT(*) FROM node_field_data WHERE type='institution') as institutions,\
        (SELECT COUNT(*) FROM node__field_sponsor_institution) as sponsor_links\
    \""
}

verify_counts "freida.dev" "freidadev.ssh.prod.acquia-sites.com" "DEV"
verify_counts "freida.test" "freidastg.ssh.prod.acquia-sites.com" "TEST"
verify_counts "freida.prod" "freida.ssh.prod.acquia-sites.com" "PROD"
```

### 9.2 Verify Specific Programs (Spot Check)

```bash
verify_program() {
  local USER=$1
  local HOST=$2
  local NAME=$3
  local PROGRAM_ID=$4

  echo "Verifying program $PROGRAM_ID on $NAME..."

  ssh ${USER}@${HOST} "cd /var/www/html/freida.*/docroot && \
    ../vendor/bin/drush sqlq \"\
      SELECT\
        n.nid,\
        n.title,\
        p.field_program_id_value as program_id,\
        (SELECT COUNT(*) FROM node__field_sponsor_institution WHERE entity_id = n.nid) as sponsors,\
        (SELECT COUNT(*) FROM node__field_participant_institution WHERE entity_id = n.nid) as participants\
      FROM node_field_data n\
      JOIN node__field_program_id p ON n.nid = p.entity_id\
      WHERE n.type = 'program'\
      AND p.field_program_id_value = '$PROGRAM_ID'\
    \""
}

# Spot check a few programs (especially new ones)
if [ -f /tmp/new_programs.txt ]; then
  head -3 /tmp/new_programs.txt | while read PROG_ID; do
    verify_program "freida.prod" "freida.ssh.prod.acquia-sites.com" "PROD" "$PROG_ID"
  done
fi
```

### 9.3 Verify Moderation Queue

```bash
verify_drafts() {
  local USER=$1
  local HOST=$2
  local NAME=$3

  echo "Checking moderation queue on $NAME..."

  DRAFT_COUNT=$(ssh ${USER}@${HOST} "cd /var/www/html/freida.*/docroot && \
    ../vendor/bin/drush sqlq \"\
      SELECT COUNT(*)\
      FROM content_moderation_state_field_revision\
      WHERE moderation_state = 'draft'\
    \"")

  echo "Pending drafts on $NAME: $DRAFT_COUNT"
}

verify_drafts "freida.prod" "freida.ssh.prod.acquia-sites.com" "PROD"
```

### 9.4 Cleanup Temporary Files

```bash
cleanup_server() {
  local USER=$1
  local HOST=$2
  local NAME=$3

  echo "Cleaning up on $NAME..."

  ssh ${USER}@${HOST} "rm -f ~/freida_migrated_*.sql.gz ~/import.log"

  echo "✓ Cleanup complete on $NAME"
}

cleanup_server "freida.dev" "freidadev.ssh.prod.acquia-sites.com" "DEV"
cleanup_server "freida.test" "freidastg.ssh.prod.acquia-sites.com" "TEST"
cleanup_server "freida.prod" "freida.ssh.prod.acquia-sites.com" "PROD"
```

---

## Special Procedure: Restoring Lost Draft Revisions

If draft revisions are lost (e.g., after database sync), use this procedure.

### Identify Nodes with Lost Drafts

```bash
# On SOURCE environment (where drafts exist)
lando drush sqlq "
  SELECT n.nid, n.title, MAX(nfr.vid) as draft_vid, n.vid as published_vid
  FROM node_field_data n
  JOIN node_field_revision nfr ON n.nid = nfr.nid
  WHERE nfr.vid > n.vid
  GROUP BY n.nid, n.title, n.vid
" > /tmp/drafts_on_source.txt

# On TARGET environment (where drafts are missing)
ssh freida.prod@freida.ssh.prod.acquia-sites.com "cd /var/www/html/freida.prod/docroot && \
  ../vendor/bin/drush sqlq \"
    SELECT n.nid, n.title, MAX(nfr.vid) as draft_vid, n.vid as published_vid
    FROM node_field_data n
    JOIN node_field_revision nfr ON n.nid = nfr.nid
    WHERE nfr.vid > n.vid
    GROUP BY n.nid, n.title, n.vid
  \"" > /tmp/drafts_on_target.txt

# Compare
echo "Drafts on source: $(wc -l < /tmp/drafts_on_source.txt)"
echo "Drafts on target: $(wc -l < /tmp/drafts_on_target.txt)"
```

### Export Drafts from Source

Create `export_drafts.php`:
```php
<?php
// Update this list with actual node IDs
$nids = [47116, 48016, 51596, ...];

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
  'revision_translation_affected', 'moderation_state', 'path',
];

$export = [];

foreach ($nids as $nid) {
  $published_vid = $database->query(
    "SELECT vid FROM node_field_data WHERE nid = :nid",
    [':nid' => $nid]
  )->fetchField();

  $draft_vid = $database->query(
    "SELECT MAX(vid) FROM node_field_revision WHERE nid = :nid AND vid > :vid",
    [':nid' => $nid, ':vid' => $published_vid]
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
echo "Exported " . count($export) . " drafts to /tmp/draft_export.json\n";
```

Run on source:
```bash
lando drush php:script export_drafts.php
```

### Import Drafts to Target

Upload JSON:
```bash
rsync -avz /tmp/draft_export.json freida.prod@freida.ssh.prod.acquia-sites.com:~/
```

Create `import_drafts.php`:
```php
<?php
$export = json_decode(file_get_contents('/home/freida.prod/draft_export.json'), TRUE);
if (empty($export)) {
  echo "ERROR: Failed to load export file\n";
  exit(1);
}

$node_storage = \Drupal::entityTypeManager()->getStorage('node');
$para_storage = \Drupal::entityTypeManager()->getStorage('paragraph');

$success = 0;
$failed = 0;

foreach ($export as $nid => $data) {
  echo "Processing node $nid ({$data['title']})...\n";

  $node = $node_storage->load($nid);
  if (!$node) {
    echo "  ERROR: Node not found\n";
    $failed++;
    continue;
  }

  try {
    $node->setNewRevision(TRUE);
    $node->setRevisionLogMessage('Restored draft from sync');

    foreach ($data['fields'] as $field_name => $value) {
      if ($node->hasField($field_name)) {
        $node->set($field_name, $value);
      }
    }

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

    echo "  SUCCESS: VID {$node->getRevisionId()}\n";
    $success++;
  } catch (\Exception $e) {
    echo "  ERROR: " . $e->getMessage() . "\n";
    $failed++;
  }
}

echo "\n=== Complete ===\n";
echo "Success: $success\n";
echo "Failed: $failed\n";
```

Run on target:
```bash
ssh freida.prod@freida.ssh.prod.acquia-sites.com "cd /var/www/html/freida.prod/docroot && \
  ../vendor/bin/drush php:script ~/import_drafts.php && \
  ../vendor/bin/drush cr"
```

---

## Quick Reference: Environment Details

### Acquia Application
- **UUID:** `ec74ae55-13e5-4b4b-81a1-3bf0d1738780`
- **Database:** `freida`

### Environment IDs
| Environment | ID |
|-------------|-----|
| PROD | `66391-ec74ae55-13e5-4b4b-81a1-3bf0d1738780` |
| TEST | `66392-ec74ae55-13e5-4b4b-81a1-3bf0d1738780` |

### SSH Hosts
| Environment | User | Host |
|-------------|------|------|
| PROD | freida.prod | freida.ssh.prod.acquia-sites.com |
| TEST | freida.test | freidastg.ssh.prod.acquia-sites.com |
| DEV | freida.dev | freidadev.ssh.prod.acquia-sites.com |

### Docroot Paths
| Environment | Path |
|-------------|------|
| PROD | /var/www/html/freida.prod/docroot |
| TEST | /var/www/html/freida.test/docroot |
| DEV | /var/www/html/freida.dev/docroot |

---

## Troubleshooting Quick Reference

| Issue | Cause | Fix |
|-------|-------|-----|
| SSH "Host key verification failed" | Stale known_hosts | `ssh-keygen -R <host> && ssh-keyscan -H <host> >> ~/.ssh/known_hosts` |
| Upload lost | Used /tmp/ | Upload to ~/ instead |
| Programs missing after migration | --update skips new | Pre-detect and import new programs first |
| "0 programs found" in verification | Wrong SQL query | Use `node__field_program_id`, not `node_field_data.title` |
| SAML login broken | PROD config imported | Run SAML fix commands |
| Drafts lost after DB sync | DB overwrite | Use Entity API export/import |
| "Program Director required" | Paragraphs missing | Use Entity API, not raw SQL |
| drush sqlq returns wrong count | Output not filtered | Filter headers and formatting |

---

## File Locations

| Purpose | Location |
|---------|----------|
| Main script | `scripts/migration/local-migration-run.sh` |
| Core migration | `scripts/migration/migrate-update.sh` |
| Pre-migration check | `scripts/migration/helpers/pre-migration-check.sh` |
| Status monitor | `scripts/migration/helpers/check-status.sh` |
| Upload helper | `scripts/migration/helpers/auto_rsync.sh` |
| Local import helper | `scripts/migration/helpers/import_db.sh` |
| Export drafts | `scripts/migration/export_drafts.php` |
| Import drafts | `scripts/migration/import_drafts.php` |
| CSV source files | `docroot/modules/custom/freida_migration/source_files/` |
| Run logs | `scripts/migration/dataload_rpts/<env>/<date>/` |
| Lessons learned | `scripts/migration/LESSONS_LEARNED.md` |

---

## Future Improvements (Strategic Roadmap)

Based on feedback from multiple AI agents (Codex, Amp, Gemini), the following strategic improvements would elevate this process from "excellent reactive work" to "proactive prevention."

### 1. Staging Environment for Full Dry Runs

**Current state:** Local → Dev → Test → Prod

**Improvement:** Add a dedicated "Staging" environment that is an exact, isolated replica of Production.

```
Before Production:
1. Create fresh PROD DB copy on Staging
2. Run entire migration end-to-end on Staging
3. Verify ALL checks pass
4. Only then proceed to PROD
```

**Benefits:**
- Perfect dress rehearsal with real data
- Would have caught the 21-program bug safely
- Ultimate confidence builder before production

### 2. Automated Data Validation Pipeline

**Current state:** Manual verification steps documented but run by hand

**Improvement:** Create a CI/CD pipeline that automatically validates any database.

```yaml
# Example GitHub Actions workflow
name: Data Validation
on: workflow_dispatch
inputs:
  db_dump: Database dump to validate

jobs:
  validate:
    steps:
      - name: Run validation suite
        run: |
          # All verification queries from Phase 4.3 and 4.4
          ./scripts/validation/run_all_checks.sh ${{ inputs.db_dump }}

      - name: Generate report
        run: |
          # Output pass/fail for each check
          ./scripts/validation/generate_report.sh
```

**Benefits:**
- Decouples verification from manual execution
- Can validate any environment at any time
- Turns checklist into automated test suite

### 3. Convert Scripts to First-Class Drush Commands

**Current state:** `export_drafts.php` and `import_drafts.php` run via `drush php:script`

**Improvement:** Refactor into custom Drush commands.

```php
// drush/Commands/FreidaCommands.php
namespace Drush\Commands;

class FreidaCommands extends DrushCommands {

  /**
   * Export draft revisions to JSON.
   *
   * @command freida:export-drafts
   * @option nids Comma-separated node IDs
   * @option output Output file path
   * @usage drush freida:export-drafts --nids=47116,48016 --output=/tmp/drafts.json
   */
  public function exportDrafts($options = ['nids' => '', 'output' => '/tmp/draft_export.json']) {
    // Implementation here
  }

  /**
   * Import draft revisions from JSON.
   *
   * @command freida:import-drafts
   * @option file Input JSON file
   * @usage drush freida:import-drafts --file=/tmp/draft_export.json
   */
  public function importDrafts($options = ['file' => '']) {
    // Implementation here
  }

  /**
   * Validate migration data.
   *
   * @command freida:validate-migration
   * @usage drush freida:validate-migration
   */
  public function validateMigration() {
    // Run all Phase 4.3 and 4.4 checks
  }
}
```

**Benefits:**
- Discoverable: `drush list | grep freida`
- Self-documenting: `drush help freida:export-drafts`
- Proper arguments/options instead of editing PHP files
- Integrates into Drupal framework

### 4. Test-Driven Migration Approach

**Current state:** Run full migration, discover problems after

**Improvement:** Write failing tests FIRST for any migration changes.

```php
// tests/MigrationTest.php
class MigrationTest extends BrowserTestBase {

  /**
   * Test that new programs get sponsor institutions.
   */
  public function testNewProgramGetsSponsor() {
    // 1. Create minimal CSV with ONE new program
    $csv = "PROGRAM_ID|NAME|SPONSOR_ID\n999999|Test Program|12345";

    // 2. Run migration for just this program
    $this->runMigration('freida_migration_program_prt1', ['999999']);
    $this->runMigration('freida_migration_program_affiliated_institutions');

    // 3. Assert the program has a sponsor
    $program = $this->loadProgramById('999999');
    $this->assertNotNull($program->get('field_sponsor_institution')->target_id);
  }

  /**
   * Test that --update doesn't skip new programs.
   */
  public function testUpdateFlagBehavior() {
    // This would have caught the 21-program bug
  }
}
```

**Benefits:**
- Forces understanding of system behavior on micro-level
- Builds regression test suite
- Catches problems BEFORE full migration run

### 5. Documentation as Code

**Current state:** Documentation in Markdown files, may drift from actual scripts

**Improvement:** Generate documentation FROM the scripts.

```bash
# local-migration-run.sh
# @doc-section Phase 1: Preparation
# @doc-description Get CSV files from MERI team
function phase1_preparation() {
  # ...
}

# Build script extracts @doc annotations and generates markdown
./scripts/build-docs.sh > REVISED_PROCESS_COMPLETE.md
```

**Benefits:**
- Documentation can never drift from code
- Single source of truth
- Changes to scripts automatically update docs

### 6. State File for Resume Capability

**Current state:** Script must restart from beginning on failure

**Improvement:** Track completed phases in a state file.

```bash
# State file: /tmp/migration_state.json
{
  "run_id": "2025-12-15_143022",
  "completed_phases": ["phase1", "phase2", "phase3"],
  "current_phase": "phase4",
  "last_checkpoint": "step_5_program_import",
  "variables": {
    "NEW_COUNT": 21,
    "EXPORT_FILE": "freida_migrated_20251215.sql.gz"
  }
}

# On restart, script reads state and resumes from last checkpoint
./scripts/migration/local-migration-run.sh --resume
```

**Benefits:**
- 6-hour migration doesn't restart from scratch on failure
- All variables persisted across sessions
- Clear visibility into progress

### Implementation Priority

| Priority | Improvement | Effort | Impact |
|----------|-------------|--------|--------|
| 1 | State file for resume | Medium | High |
| 2 | Drush commands | Medium | High |
| 3 | Automated validation pipeline | High | High |
| 4 | Test-driven migration | High | Medium |
| 5 | Staging environment | Low (infrastructure) | High |
| 6 | Documentation as code | Medium | Medium |

### Summary

The current process is robust and well-documented. These improvements would transform it from excellent **reactive** problem-solving into **proactive** prevention. The key shift is:

> "Instead of fixing problems as they appear, prevent them from happening in the first place."

Each improvement adds a layer of protection:
- **Staging** catches issues before PROD
- **Automated validation** catches issues without manual effort
- **Drush commands** make tooling discoverable and standardized
- **Test-driven migration** catches issues during development
- **Documentation as code** prevents knowledge drift
- **State files** enable graceful recovery
