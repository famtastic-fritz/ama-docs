# December 2025 Dataload Project - Complete Summary

## Executive Summary

The December 2025 dataload was a major infrastructure project that transformed FREIDA's data migration process from a manual, error-prone procedure into an **autonomous, unattended system** that can run overnight while you sleep.

**Key achievement:** "Start before bed, wake up to it done!"

What started as a routine monthly data load became a complete overhaul of the migration infrastructure after encountering multiple cascading failures that exposed gaps in the existing process.

---

## What Was Built

### 1. Autonomous Migration System (`local-migration-run.sh`)

A fully unattended execution system with:

- **Two-phase design:**
  - Configuration Phase (~2-3 min) - Answer all questions upfront
  - Execution Phase (~5-6 hours) - Runs completely hands-off

- **8 execution phases:**
  1. Load Database - Import PROD DB to local
  2. Preflight Checks - Verify Lando, CSVs, detect new programs
  3. Auto-Import New Programs - Import new programs FIRST (fixes --update bug)
  4. Main Migration - Run migrate-update.sh
  5. Export Database - Create gzipped dump
  6. Server Preflight - Test SSH, disk space
  7. Deploy - Upload, import, fix SAML, verify
  8. Summary - Final report

- **Error handling modes:** stop/continue/abort
- **Progress monitoring:** `helpers/check-status.sh`
- **Auto-logging:** `dataload_rpts/<env>/<date>/`

### 2. New Program Detection & Auto-Import

**The problem:** Drupal's `--update` flag only processes records IN the migration map. New programs get silently skipped.

**The solution:**
- `helpers/pre-migration-check.sh` - Detects new programs by comparing CSV vs migration map
- Auto-imports new programs BEFORE running `--update` migration
- Verifies sponsor/participant institutions after import

### 3. Resumable Uploads (`helpers/auto_rsync.sh`)

- Uses rsync `--partial` for resume capability (not scp!)
- Uploads to `~/` not `/tmp/` (Acquia cleans /tmp/)
- Auto-retries on connection drops (up to 100 times)
- Handles SSH host key changes

### 4. Optimized Local Imports (`helpers/import_db.sh`)

- 50-70% faster imports (10 min vs 30+ min for 9GB)
- Disables FK checks, unique checks, autocommit during import

### 5. SAML Auto-Configuration

After DB import overwrites SAML config:
- 6 settings auto-fixed for DEV/TEST
- PROD skipped (handled separately)

### 6. Moderated Content Sync System

**Final step:** Restore 23 pending draft revisions lost during TEST→PROD DB sync.

Scripts created:
- `export_drafts.php` - Export draft field values as JSON using Entity API
- `import_drafts.php` - Create new draft revisions from JSON
- `MODERATED_CONTENT_SYNC.md` - Full documentation

**Key insight:** Export VALUES, not database rows. Let Drupal handle entity/revision complexity.

---

## 14 Critical Lessons Learned

### Migration System

1. **Migration order matters (21-program bug)** - Import new programs FIRST, then run `--update`

2. **--update flag after DELETE does nothing** - Records must be in map; after DELETE, run without --update

3. **Composite key migrations don't support --idlist** - Use direct SQL for targeted fixes

4. **field_institution vs field_sponsor_institution** - Different fields, different sources

5. **Director names NULL is expected** - Source data limitation, not migration bug

6. **Wrong SQL query pattern** - Use `node__field_*` tables, not `node_field_data.title`

7. **drush sqlq output parsing** - Filter headers, formatting chars, empty lines

### Infrastructure

8. **SSH known_hosts issues** - Use `ssh-keyscan` after Acquia server changes

9. **Acquia Production Mode vs Drupal Maintenance Mode** - Two different systems

10. **SAML config - use config import** - `drush cim -y` not manual `drush cset`

11. **Acquia environment IDs** - Documented for API calls

12. **Cache system uses Acquia Purge** - Not Cloudflare; use `drush p:invalidate`

13. **Entity queues cause login issues** - Clear `announcement_banner`, `system_wide_message` after DB copy

### Content Moderation

14. **Paragraph entities have deep dependencies** - Revision IDs are environment-specific; export VALUES, create new entities on import

---

## Problems Encountered & Fixed

| Problem | Root Cause | Fix |
|---------|-----------|-----|
| 21 programs missing affiliations | --update skips new programs | Auto-detect and import new programs first |
| 13,953 "new" programs detected | drush sqlq output parsing | Filter header rows and formatting |
| SAML login broken after import | DB overwrites config | Auto-fix 6 SAML settings |
| Uploads lost to /tmp/ cleanup | Acquia cleans /tmp/ | Upload to ~/ instead |
| SSH host key failures | Server changes | ssh-keyscan to rebuild known_hosts |
| Programs reported as "0 found" | Wrong SQL query | Use field tables, not title |
| Draft restoration failed | Paragraph revision ID mismatch | Entity API approach |
| "Program Director required" | Paragraph entities missing | Export/import using Entity API |

---

## Files Created/Modified

### Scripts
```
scripts/migration/
├── local-migration-run.sh        # Main autonomous script
├── migrate-update.sh             # Core migration (updated)
├── helpers/
│   ├── check-status.sh           # Monitor progress
│   ├── pre-migration-check.sh    # Detect new programs
│   ├── auto_rsync.sh             # Resumable uploads
│   ├── import_db.sh              # Optimized local import
│   └── watch-status.sh           # Alternative monitor
├── export_drafts.php             # Export draft revisions
├── import_drafts.php             # Import draft revisions
├── LESSONS_LEARNED.md            # 14 critical lessons
├── MODERATED_CONTENT_SYNC.md     # Draft sync documentation
├── README.md                     # Full documentation
└── dataload_rpts/                # Run logs by env/date
```

### Documentation
- `LESSONS_LEARNED.md` - Auto-updated after each run
- `MODERATED_CONTENT_SYNC.md` - How to sync moderated content
- `README.md` - Complete migration system docs
- `DECEMBER_2025_PROJECT_SUMMARY.md` - This document

---

## Before & After

### Before December 2025
- Manual process requiring constant attention
- No detection of new programs
- Uploads lost when connections dropped
- SAML broken after every DB import
- No central documentation
- Errors discovered days later

### After December 2025
- **Unattended overnight execution**
- **Auto-detect and import new programs**
- **Resumable uploads with auto-retry**
- **SAML auto-configuration**
- **Comprehensive documentation**
- **Real-time progress monitoring**
- **Auto-logging with lessons learned**

---

## Final Results

### Migration
- 13,953 programs processed
- 21 new programs auto-detected and imported
- All sponsor/participant institutions populated
- ~5-6 hour unattended execution

### Draft Restoration
- 23 pending draft revisions restored
- Successfully deployed to DEV, TEST, PROD
- 100% success rate (23/23 nodes)
- 8 of 10 user-reported programs confirmed

---

## How to Use Going Forward

### Monthly Data Load
```bash
# Answer questions, then walk away
./scripts/migration/local-migration-run.sh

# Monitor from another terminal
./scripts/migration/helpers/check-status.sh
```

### If Drafts Get Lost After DB Sync
```bash
# On SOURCE (has the drafts)
lando drush php:script /tmp/export_drafts.php

# Upload JSON to TARGET
rsync /tmp/draft_export.json user@target:~/

# On TARGET
drush php:script /tmp/import_drafts.php
drush cr
```

---

## Contact

Development team for questions about:
- Migration failures
- New program detection
- Draft restoration
- SAML configuration
