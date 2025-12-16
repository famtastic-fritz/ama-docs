# FREIDA Migration - Lessons Learned

This file is automatically updated after migration runs that encounter errors or warnings.
Use this to track recurring issues and document solutions.

---

## December 2025 Dataload - Critical Lessons

### 1. Migration Order Matters (The 21-Program Bug)

**Problem:** 21 new programs were created but missing sponsor/participant institutions.

**Root Cause:** Migration order was wrong. The `--update` flag only re-processes records IN the migration map. New programs weren't in the map, so:
- Step 12 (program_prt1) created programs
- Step 13 (affiliated_institutions) ran with `--update` but new programs weren't in ITS map yet
- Result: Programs exist but affiliations missing

**Solution (now in script):**
1. Detect new programs by comparing CSV vs migration map (Phase 2)
2. Import new programs FIRST using Steps 8-12 with `--idlist` (Phase 3)
3. THEN run main migration with `--update` (Phase 4)

**Correct order:**
```
Survey nodes FIRST (Step 8) → Years data (Step 9) → Expanded (Step 10) →
Website (Step 11) → Programs (Step 12) → THEN affiliated_institutions (Step 13)
```

### 2. --update Flag Behavior After DELETE

**Problem:** After deleting records from migration map, running with `--update` does nothing.

**Why:** `--update` = re-processes records IN the map. After DELETE, records aren't in map.

**Solution:** After DELETE from map, run WITHOUT `--update`:
```bash
drush sqlq "DELETE FROM migrate_map_xxx WHERE sourceid1 IN ('...')"
drush mim freida_migration_xxx  # NO --update flag!
```

### 3. Composite Key Migrations Don't Support --idlist

**Problem:** `freida_migration_program_affiliated_institutions` has 3-part key (program_id + institution_id + type).

**Error:** `ValueError: array_combine(): Argument #1 ($keys) and argument #2 ($values) must have the same number of elements`

**Workaround:** Use direct SQL inserts for targeted fixes:
```sql
INSERT INTO node__field_sponsor_institution
(bundle, deleted, entity_id, revision_id, langcode, delta, field_sponsor_institution_target_id)
VALUES ('program', 0, <pgm_nid>, <pgm_nid>, 'en', 0, <inst_nid>);
```

### 4. field_institution vs field_sponsor_institution

**Confusion cleared:** These are DIFFERENT fields:
- `field_institution` = Primary teaching site (from XPP_MAX_SITE in EXPANDED_PROGRAM.csv)
- `field_sponsor_institution` = Sponsor institution (from PROGRAM_AFFILIATN.csv type='S')

If field_institution is NULL but field_sponsor_institution is populated, that's EXPECTED when source data has empty XPP_MAX_SITE.

### 5. SSH known_hosts Issues

**Problem:** SSH fails with "Host key verification failed" after Acquia server changes.

**Quick fix:**
```bash
rm ~/.ssh/known_hosts  # or fix symlink
ssh-keyscan -H freidadev.ssh.prod.acquia-sites.com >> ~/.ssh/known_hosts
ssh-keyscan -H freidastg.ssh.prod.acquia-sites.com >> ~/.ssh/known_hosts
ssh-keyscan -H freida.ssh.prod.acquia-sites.com >> ~/.ssh/known_hosts
```

### 6. Director Names NULL is Expected

**Why NULL:** FREIDA.PROGRAM_INDIVIDUAL.csv doesn't have director records (code "D") for new programs. This is source data limitation, not migration bug.

### 7. New Program Detection Broken (drush sqlq Output Parsing)

**Date:** 2025-12-09

**Problem:** Script reported 13,953 "new" programs when there should only be 21.

**Symptoms:**
- Phase 2 comparison incorrectly flagged all CSV programs as "new"
- This caused Phase 3 (Import New Programs) to be skipped entirely
- The `comm -23` comparison failed because map file contained header rows and table formatting characters
- Migration would proceed to Phase 4 without properly importing new programs first

**Root Cause:** Line 1162 in `local-migration-run.sh` didn't properly filter `drush sqlq` output. The query returns formatted table output including:
- Header row: `sourceid1`
- Table border lines starting with `+` or `-`
- Empty lines

Original code:
```bash
echo "$QUERY_OUTPUT" | grep -v '^$' | sort -u > /tmp/map_programs.txt
```

This only filtered empty lines, leaving header and formatting characters in the file.

**Fix Applied:**
```bash
echo "$QUERY_OUTPUT" | grep -v '^$' | grep -v '^sourceid1$' | grep -v -E '^(\+|-)' | sort -u > /tmp/map_programs.txt
```

New filters:
- `grep -v '^$'` - Remove empty lines
- `grep -v '^sourceid1$'` - Remove header row
- `grep -v -E '^(\+|-)'` - Remove table formatting lines starting with `+` or `-`

**Verification:**
After the fix, detection works correctly:
- CSV programs: 13,953
- Map programs: 14,614
- NEW programs: 21 (correct!)

**Prevention:** Always filter drush sqlq output to remove formatting:
1. Header rows (column names)
2. Border characters (`+`, `-`)
3. Empty lines
4. Any other non-data output

**Related:** This same pattern should be checked in other places where drush sqlq output is parsed.

---

## Common Issues & Solutions

### SSH Connection Failures
- **Cause**: Host key changes on Acquia servers
- **Solution**: SSH options include `StrictHostKeyChecking=no`

### Upload Progress Lost
- **Cause**: Acquia cleans `/tmp/` periodically
- **Solution**: Upload to `~/` (home directory) instead

### Programs Missing After Migration
- **Cause**: `--update` flag skips NEW programs
- **Solution**: Pre-migration check detects new programs and auto-imports them (Phase 3)

### SAML Login Broken on DEV/TEST
- **Cause**: DB import from PROD overwrites SAML config
- **Solution**: Auto-fix 6 SAML settings after import (built into script)

### Import Appears Stuck
- **Cause**: Large database imports take 30-60 minutes
- **Solution**: Check `~/import.log` on server, look for mysql processes

---

## Script Improvements Added (December 2025)

1. **Phase 3 Verification** - After importing new programs, verify:
   - Program nodes created
   - field_survey linked
   - Sponsor institutions (noted for Phase 4)

2. **Phase 4 Verification** - After main migration, verify:
   - Sponsor institutions populated for new programs
   - Overall programs missing sponsors
   - Participant institution count

3. **PROD Backup Before Import** - Creates rollback point:
   - File: `~/freida_backup_before_<RUN_ID>.sql.gz`
   - Aborts PROD deployment if backup fails

4. **Bug Fix** - Variable name mismatch ($proc_count → $PROC_COUNT)

---

## Run: 2025-12-05_073135
**Data Load:** DEcmber2025-c
**Date:** 2025-12-05 07:34
**Environments:** dev

### Errors Encountered
- [Phase 2] Failed to start Lando

### Warnings
- [Phase 1] DROP permission not granted - skipping database load

### Notes
[Add manual notes here]

---

## December 2025 Deployment - Additional Critical Lessons

### 8. Critical Bug - Wrong SQL Query Pattern for Program Verification

**Date:** 2025-12-10

**Problem:** Verification queries were checking `node_field_data.title` instead of `node__field_program_id.field_program_id_value` to find programs by their Program ID.

**Impact:** False "0 programs found" reports during overnight migration, causing confusion about whether programs were actually created.

**Root Cause:** Program titles are descriptive names (e.g., "Mayo Clinic Alix School of Medicine Anesthesiology Program"), NOT numeric Program IDs (e.g., "1100621145"). The Program ID is stored in a separate field table.

**Wrong Query:**
```sql
SELECT COUNT(*) FROM node_field_data WHERE title IN ('1201200001', '1202800007', ...)
-- Returns 0 because titles don't match Program IDs!
```

**Correct Query:**
```sql
SELECT COUNT(DISTINCT field_program_id_value)
FROM node__field_program_id p
JOIN node_field_data n ON p.entity_id = n.nid
WHERE n.type = 'program'
AND field_program_id_value IN ('1201200001', '1202800007', ...)
```

**Key Insight:** Always use field tables (`node__field_*`) when querying by field values, not the base `node_field_data` table.

**Verification:** User caught this error after spot-checking 9 programs - all were present with complete data.

---

### 9. Acquia Production Mode vs Drupal Maintenance Mode

**Critical Distinction:** These are TWO COMPLETELY DIFFERENT SYSTEMS.

| Feature | Acquia Production Mode | Drupal Maintenance Mode |
|---------|----------------------|------------------------|
| Level | Platform (Acquia Cloud) | Application (Drupal) |
| Purpose | Prevents DB copies TO environment | Shows "Site under maintenance" |
| Disable | `lando acli api:environments:production-mode-disable <env-id>` | `drush state:set system.maintenance_mode 0 -y` |
| Enable | `lando acli api:environments:production-mode-enable <env-id>` | `drush state:set system.maintenance_mode 1 -y` |

**Error Message When Acquia Production Mode Blocks:**
```
A database cannot be copied to an environment that is currently in production mode
```

**Best Practice for PROD Deployments:**
1. Disable Acquia Production Mode (platform level)
2. Enable Drupal Maintenance Mode (shows message to users)
3. Perform deployment
4. Disable Drupal Maintenance Mode
5. Re-enable Acquia Production Mode

---

### 10. SAML Configuration - Use Config Import, Not Manual Settings

**Wrong Way:** Manually setting each SAML value with `drush cset`:
```bash
drush cset samlauth.authentication login_redirect_url 'https://...' -y
drush cset samlauth.authentication logout_redirect_url 'https://...' -y
# ... 6 more commands, error-prone
```

**Right Way:** Single command to import all config:
```bash
drush cim -y  # Config import - reads from repo config files
drush cr      # Clear cache
```

**Why This Works:** Config files in `conf/drupal/config/sync/` already contain correct settings for each environment. No chance of typos.

---

### 11. FREIDA Acquia Environment Reference

**Application UUID:** `ec74ae55-13e5-4b4b-81a1-3bf0d1738780`

**Environment IDs:**
| Environment | ID |
|-------------|-----|
| PROD | `66391-ec74ae55-13e5-4b4b-81a1-3bf0d1738780` |
| Test/Stage | `66392-ec74ae55-13e5-4b4b-81a1-3bf0d1738780` |

**SSH Hosts:**
| Environment | SSH Host |
|-------------|----------|
| PROD | `freida.prod@freida.ssh.prod.acquia-sites.com` |
| Test | `freida.test@freidastg.ssh.prod.acquia-sites.com` |

**Database Name:** `freida`

**Database Copy Command (Test → PROD):**
```bash
lando acli api:environments:database-copy \
  66391-ec74ae55-13e5-4b4b-81a1-3bf0d1738780 \
  freida \
  66392-ec74ae55-13e5-4b4b-81a1-3bf0d1738780 \
  --task-wait
```

---

### 12. Cache System - FREIDA Uses Acquia Purge (NOT Cloudflare)

**Key Finding:** FREIDA's CDN cache is managed by Acquia Purge, NOT Cloudflare.

**Clear All Caches:**
```bash
drush p:invalidate everything -y  # Acquia Purge/Varnish
drush cr                          # Drupal internal cache
```

**Cache Layers (in order):**
1. Drupal internal cache
2. Memcache
3. Acquia Purge / Varnish CDN
4. Browser cache

---

### 13. Entity Queues - Complete List and Login Fix

**All 8 Entity Queues:**
1. `announcement_banner` - Site-wide announcements
2. `landing_page_pre_footer_cards` - Footer content cards
3. `landing_page_promos` - Landing page promotions
4. `program_detail_promos` - Program detail page promos
5. `search_results_promos` - Search results promotions
6. `specialty_landing_featured_spec` - Featured specialties
7. `specialty_landing_promos` - Specialty page promos
8. `system_wide_message` - System messages

**Known Issue:** `announcement_banner` or `system_wide_message` can cause login/front-end issues after DB copy.

**Fix - Clear Queue Items:**
```php
// Via drush ev on PROD
$subqueue = \Drupal::entityTypeManager()->getStorage('entity_subqueue')->load('announcement_banner');
if ($subqueue) {
  $subqueue->set('items', []);
  $subqueue->save();
}
$subqueue2 = \Drupal::entityTypeManager()->getStorage('entity_subqueue')->load('system_wide_message');
if ($subqueue2) {
  $subqueue2->set('items', []);
  $subqueue2->save();
}
```

Then clear all caches.

---

### 14. Model Performance Note

**Observation:** Opus 4.5 correctly identified the SQL query bug that previous models generated.

**Key Takeaway:** When queries return unexpected results (especially "0 found"), verify:
1. Correct table being queried
2. Correct field being matched
3. Field tables vs base entity tables

---

### 15. Test Suite - Validate Before Running

**Date:** 2025-12-15

**Problem:** No way to verify script logic without running full 6-hour migration.

**Solution:** Created 86 automated tests across 4 test suites:
```bash
./scripts/migration/tests/run_all_tests.sh
```

**Test Coverage:**
- `test_new_program_detection.sh` - CSV/map parsing, 13953 bug fix
- `test_smoke.sh` - Script structure, all 8 phases present
- `test_import_monitor.sh` - PID/log-based monitoring (not pgrep mysql)
- `test_log_output.sh` - Log patterns for automated monitoring

**Best Practice:** Always run tests before a data load to catch issues early.

---

### 16. Maintenance Mode for ALL Environments

**Date:** 2025-12-15

**Previous Approach:** Only PROD got maintenance mode.

**Problem:** DEV/TEST could show partial/broken data during 30-60 min imports if someone was testing.

**Solution:** Now ALL environments (DEV, TEST, PROD) go into Drupal maintenance mode during DB import.

**Flow for ALL environments:**
```
Maintenance mode ON → Upload → Import → Post-config → Maintenance mode OFF
```

**Difference:** PROD additionally gets Acquia Production Mode disabled/enabled.

---

### 17. SHA256 Checksum Verification

**Date:** 2025-12-15

**Problem:** Large uploads (1GB+) could get corrupted. No way to verify integrity.

**Solution:** Script now:
1. Generates local SHA256 checksum before upload
2. After upload, generates remote checksum
3. Compares - aborts if mismatch

```bash
LOCAL_CHECKSUM=$(shasum -a 256 "$FILE" | cut -d' ' -f1)
# upload...
REMOTE_CHECKSUM=$(ssh "$SERVER" "shasum -a 256 ~/file | cut -d' ' -f1")
if [ "$LOCAL_CHECKSUM" != "$REMOTE_CHECKSUM" ]; then
  echo "CHECKSUM MISMATCH - file corrupted!"
fi
```

---

### 18. PROD Deployment Workflow

**Date:** 2025-12-15

**Full PROD workflow now automated:**

1. **Preflight:** Check Acquia CLI auth (`lando acli auth:whoami`)
2. **Backup:** Create rollback point before any changes
3. **Maintenance ON:** Drupal maintenance mode
4. **Production Mode OFF:** Acquia Production Mode
5. **Import:** Database upload and import
6. **Config Import:** `drush cim -y` (for SAML, etc.)
7. **Production Mode ON:** Re-enable
8. **Maintenance OFF:** Site back online
9. **Cache Clear:** `drush cr` + Varnish purge

**Graceful Failures:**
- Auth fails → Skip PROD with clear message
- Maintenance mode fails → ABORT (no DB changes without protection)
- Import fails → Leave maintenance ON, show recovery commands

---

### 19. drush sqlq Output Parsing (Pipe-Delimited Tables)

**Date:** 2025-12-15

**Problem:** Parser couldn't handle drush sqlq output with pipe-delimited table formatting:
```
+------------+
| sourceid1  |
+------------+
| 1100621001 |
| 1100621002 |
+------------+
```

**Root Cause:** Old parser only filtered empty lines, not table borders or pipes.

**Fixed Parser:**
```bash
grep -v -E '^\+' |           # Remove +---+ borders
grep -v -E '^-' |            # Remove --- borders
sed 's/^[[:space:]]*|[[:space:]]*//; s/[[:space:]]*|[[:space:]]*$//' | # Strip pipes
sed 's/^[[:space:]]*//;s/[[:space:]]*$//' |  # Trim whitespace
grep -v -E '^sourceid1$' |   # Remove header
grep -v '^$' |               # Remove empty lines
sort -u
```

**Prevention:** Test parsing with `test_new_program_detection.sh` which validates both clean and formatted output.

---

## Summary: December 2025 Data Load Project

**What We Built:**
- Single script for complete unattended data load (`local-migration-run.sh`)
- 86 automated tests to validate before running
- Maintenance mode protection for ALL environments
- SHA256 checksum verification for uploads
- Full PROD workflow with Acquia CLI integration
- Graceful failure handling with clear recovery instructions

**Time Investment:** ~2 weeks of development and testing

**Result:** Start before bed, wake up to completed data load with full logs.

---
