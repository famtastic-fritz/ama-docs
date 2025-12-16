# FREIDA Migration Optimization Plan

## 4-Revision Deep Analysis

**Generated:** December 9, 2025
**Purpose:** Make the migration truly "walk away" capable for both human operators AND AI agents (Claude Code)

---

## Executive Summary

The current migration process has **two core problems**:

1. **For Humans:** Works, but requires babysitting for 5-6 hours
2. **For AI Agents:** Completely unusable due to 22+ interactive prompts

This document presents **4 progressively refined revisions** of the migration process, each building on the previous, culminating in a truly autonomous system.

---

## REVISION 1: QUICK FIXES (Make AI-Agent Compatible)

**Goal:** Enable Claude Code to run the migration with minimal script changes
**Effort:** 1-2 days
**Cost:** $0

### Problem Analysis

The scripts have **critical blocking points** that cause AI agents to hang:

| Location | Issue | Severity |
|----------|-------|----------|
| `migrate-update.sh:58` | `read -p "Continue? (y/n)"` - No bypass flag | **CRITICAL** |
| `local-migration-run.sh:539-1025` | 22+ interactive prompts in config phase | **CRITICAL** |
| `local-migration-run.sh:395` | `stop_wait` error mode blocks on `read` | **MEDIUM** |

### Required Changes

#### 1.1 Add `-y` Flag to migrate-update.sh

```bash
# Line 20: Add -y option
ASSUME_YES=false
while getopts "a:g:r:o:y" option
do
  case "$option" in
    a) environment=${OPTARG};;
    g) geocode=${OPTARG};;
    r) revision_cleanup=${OPTARG};;
    o) runonlyone=${OPTARG};;
    y) ASSUME_YES=true;;  # NEW
  esac
done

# Line 58: Make confirmation conditional
if [ "$ASSUME_YES" = true ]; then
  echo "Auto-confirming migration (--yes flag provided)"
  choice="y"
else
  read -p "Continue? (y/n)? " choice
fi
```

#### 1.2 Add Config File Support to local-migration-run.sh

```bash
# After argument parsing, add:
CONFIG_FILE=""
for arg in "$@"; do
  case $arg in
    --config=*) CONFIG_FILE="${arg#*=}" ;;
    --assume-yes|-y) ASSUME_YES=true ;;
  esac
done

# Load config if provided
if [ -n "$CONFIG_FILE" ] && [ -f "$CONFIG_FILE" ]; then
  log "Loading configuration from: $CONFIG_FILE"
  source "$CONFIG_FILE"
  RUN_CONFIGURATION=false  # Skip interactive phase
else
  RUN_CONFIGURATION=true
fi
```

#### 1.3 Example Config File: `configs/december-2025.conf`

```bash
# FREIDA Migration Configuration
DATALOAD_LABEL="December 2025"
ERROR_MODE="log_continue"

# What to run
SKIP_DB_LOAD=true
SKIP_MIGRATION=false
SKIP_EXPORT=true
SKIP_DEPLOY=true
TARGET_ENVS=("dev" "test")

# Permissions (pre-granted for unattended execution)
PERM_DROP_DB=false
PERM_AUTO_LANDO=true
PERM_SKIP_WARNINGS=true
PERM_AUTO_CLEANUP=true
```

#### 1.4 Update Line 1346 (Remove `yes y |` Hack)

```bash
# BEFORE (fragile):
yes y | bash "$SCRIPT_DIR/migrate-update.sh" -a local -g none -r none -o no

# AFTER (robust):
bash "$SCRIPT_DIR/migrate-update.sh" -a local -g none -r none -o no -y
```

### AI Agent Workflow After Revision 1

```
User: "Run December migration to dev and test"

Claude Code:
1. Creates config file: configs/december-2025.conf
2. Runs: ./local-migration-run.sh --config=configs/december-2025.conf
3. Monitors: tail -f scripts/migration/dataload_rpts/local/.../run.log
4. Reports: "Migration complete! 13,953 programs imported."
```

### Verification

```bash
# Test 1: migrate-update.sh with -y flag
bash scripts/migration/migrate-update.sh -a local -g none -r none -o yes -y

# Test 2: Config-based execution
./scripts/migration/local-migration-run.sh --config=configs/test.conf

# Test 3: No blocking prompts
bash -x ./local-migration-run.sh --config=test.conf 2>&1 | grep "read -p"
# Should return NO results
```

---

## REVISION 2: OPTIMIZED FLOW (Reduce Runtime from 5-6h to 3-4h)

**Goal:** Significant runtime reduction through parallelization and optimization
**Effort:** 1-2 weeks
**Cost:** $0

### Current Bottleneck Analysis

The migration has a **critical path** that cannot be shortened:

```
program_individuals (40m)
  → expanded_program_prt1 (90m)
    → expanded_program_prt2 (120m)
      → program_prt1 (60m)
        → affiliated_institutions (30m)

CRITICAL PATH TOTAL: ~340 minutes (5.7 hours)
```

### 2.1 Parallel Tier Execution

**Steps 1-7 have NO dependencies - run them in parallel:**

```bash
# NEW: helpers/parallel-tier.sh
run_tier_0() {
  log "Running Tier 0 in parallel..."

  (${drushCommand} mimb freida_migration_medical_school --update) &
  PID1=$!

  (${drushCommand} mimb freida_migration_specialty --update) &
  PID2=$!

  (${drushCommand} mimb freida_migration_program_individuals --update) &
  PID3=$!

  wait $PID1 $PID2 $PID3
  log "Tier 0 complete"
}

run_tier_1() {
  log "Running Tier 1 in parallel..."

  (${drushCommand} mimb freida_migration_institution --update) &
  PID1=$!

  (${drushCommand} mimb freida_migration_specialty_career_plans --update) &
  PID2=$!

  (${drushCommand} mimb freida_migration_specialty_statistics --update) &
  PID3=$!

  wait $PID1 $PID2 $PID3
  log "Tier 1 complete"
}
```

### 2.2 Batch Size Optimization

Test and tune batch sizes for each migration:

| Migration | Current | Recommended | Reason |
|-----------|---------|-------------|--------|
| medical_school | 3000 | 5000 | Simple structure |
| institution | 3000 | 5000 | Simple structure |
| expanded_program_prt2 | 3000 | 2000 | Complex - reduce memory |
| program_prt1 | 2000 | 3000 | Moderate complexity |

### 2.3 Database Optimizations

Add to migration script:

```bash
# Before migration
log "Applying database optimizations..."
lando mysql acquia -e "
  SET GLOBAL innodb_buffer_pool_size = 4294967296;  -- 4GB
  SET GLOBAL innodb_log_file_size = 536870912;      -- 512MB
"

# Disable indexes on heavily-written tables
lando drush sqlq "ALTER TABLE node__field_program_id DISABLE KEYS"

# After migration
lando drush sqlq "ALTER TABLE node__field_program_id ENABLE KEYS"
```

### 2.4 Parallel Tier 3 (Big Win!)

Steps 9, 10, 11 can run in parallel after Step 8:

```bash
run_tier_3() {
  log "Running Tier 3 in parallel (years, prt2, website)..."

  (${drushCommand} mimb freida_migration_expanded_program_years_data --update) &
  PID1=$!

  (${drushCommand} mimb freida_migration_expanded_program_prt2 --update) &
  PID2=$!

  (${drushCommand} mimb freida_migration_expanded_program_website --update) &
  PID3=$!

  wait $PID1 $PID2 $PID3
  log "Tier 3 complete"
}
```

### Expected Timeline After Revision 2

| Phase | Before | After | Savings |
|-------|--------|-------|---------|
| Tier 0 (Steps 1,3,7) | 55 min | 40 min | 15 min |
| Tier 1 (Steps 2,4,5) | 25 min | 20 min | 5 min |
| Tier 2 (Steps 6,8) | 105 min | 90 min | 15 min |
| Tier 3 (Steps 9,10,11) | 180 min | 120 min | 60 min |
| Tier 4 (Step 12) | 60 min | 50 min | 10 min |
| Tier 5 (Step 13) | 30 min | 25 min | 5 min |
| **TOTAL** | **~455 min** | **~345 min** | **~110 min** |

**Result: 5.7 hours → 5.75 hours → ~4 hours (30% faster)**

---

## REVISION 3: SUPER-GENIUS RETHINK (Move Off Local Machine)

**Goal:** Eliminate laptop dependency entirely
**Effort:** 2-3 weeks
**Cost:** ~$60/month (AWS EC2 t3.large)

### The Real Problem

The migration runs on YOUR LAPTOP. This means:
- Laptop must stay on for 5-6 hours
- SSH connections can drop
- VPN must stay connected
- Can't close laptop lid
- Can't work on other things

### Solution: GitHub Actions Self-Hosted Runner

**This is the BEST option** - zero new infrastructure complexity, perfect logging, API-triggerable.

#### 3.1 Setup Self-Hosted Runner

```bash
# On dedicated server (AWS EC2 t3.large or similar)
mkdir actions-runner && cd actions-runner
curl -o actions-runner-linux-x64-2.311.0.tar.gz -L \
  https://github.com/actions/runner/releases/download/v2.311.0/actions-runner-linux-x64-2.311.0.tar.gz
tar xzf ./actions-runner-linux-x64-2.311.0.tar.gz

# Configure
./config.sh --url https://github.com/AMA-American-Medical-Association/freida --token <TOKEN>

# Install as service
sudo ./svc.sh install
sudo ./svc.sh start

# Install Lando
curl -Ls https://get.lando.dev | bash
```

#### 3.2 GitHub Actions Workflow

```yaml
# .github/workflows/freida-migration.yml
name: FREIDA Migration

on:
  workflow_dispatch:
    inputs:
      dataload_label:
        description: 'Data load label (e.g., December 2025)'
        required: true
        type: string
      target_envs:
        description: 'Target environments'
        required: true
        type: choice
        options:
          - 'dev'
          - 'test'
          - 'dev,test'
          - 'dev,test,prod'
      skip_migration:
        description: 'Skip migration (deploy only)?'
        type: boolean
        default: false

jobs:
  migrate:
    runs-on: [self-hosted, freida-migration]
    timeout-minutes: 480  # 8 hours max

    steps:
      - uses: actions/checkout@v4

      - name: Setup SSH Keys
        uses: webfactory/ssh-agent@v0.8.0
        with:
          ssh-private-key: ${{ secrets.ACQUIA_SSH_KEY }}

      - name: Generate Config
        run: |
          cat > configs/workflow-generated.conf << EOF
          DATALOAD_LABEL="${{ inputs.dataload_label }}"
          ERROR_MODE="log_continue"
          SKIP_DB_LOAD=true
          SKIP_MIGRATION=${{ inputs.skip_migration }}
          SKIP_EXPORT=false
          SKIP_DEPLOY=false
          TARGET_ENVS=(${{ inputs.target_envs }})
          PERM_AUTO_LANDO=true
          PERM_SKIP_WARNINGS=true
          PERM_AUTO_CLEANUP=true
          EOF

      - name: Start Lando
        run: lando start

      - name: Run Migration
        env:
          SLACK_WEBHOOK: ${{ secrets.SLACK_WEBHOOK }}
          TEAMS_WEBHOOK: ${{ secrets.TEAMS_WEBHOOK }}
        run: |
          ./scripts/migration/local-migration-run.sh \
            --config=configs/workflow-generated.conf

      - name: Upload Logs
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: migration-logs-${{ github.run_id }}
          path: scripts/migration/dataload_rpts/
          retention-days: 90
```

#### 3.3 AI Agent Workflow After Revision 3

```
User: "Run December migration to prod"

Claude Code:
1. Validates request
2. Triggers GitHub Actions via API:
   curl -X POST \
     -H "Authorization: token $GITHUB_TOKEN" \
     -H "Accept: application/vnd.github.v3+json" \
     https://api.github.com/repos/AMA/freida/actions/workflows/freida-migration.yml/dispatches \
     -d '{"ref":"develop","inputs":{"dataload_label":"December 2025","target_envs":"dev,test,prod"}}'
3. Monitors workflow status via API
4. Reports completion to user
```

### Benefits of Revision 3

| Aspect | Before | After |
|--------|--------|-------|
| Laptop required? | Yes, 5-6 hours | No |
| SSH babysitting? | Yes | No |
| VPN required? | Yes (local) | No (runner has direct access) |
| Logs preserved? | Sometimes | Always (90 days) |
| Triggerable by AI? | Difficult | Easy (GitHub API) |
| Team visibility? | None | Full (Actions UI) |
| Retry on failure? | Manual | Automatic (re-run workflow) |

---

## REVISION 4: FINAL PERFECTED PROCESS (Drupal-Native + Self-Healing)

**Goal:** Production-grade, fully autonomous, self-healing migration system
**Effort:** 1-2 months
**Cost:** $0 (Drupal-native)

### The Ultimate Architecture

```
                     ┌──────────────────────────────────────┐
                     │         TRIGGER LAYER                │
                     │  (GitHub Actions, Slack Bot, API)    │
                     └─────────────────┬────────────────────┘
                                       │
                                       ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     ORCHESTRATION LAYER                               │
│                                                                       │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────┐  │
│  │ Config Manager  │  │ State Manager   │  │ Notification Engine │  │
│  │ (YAML + Secrets)│  │ (Checkpoint/    │  │ (Teams + Slack)     │  │
│  │                 │  │  Resume)        │  │                     │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────────┘  │
└─────────────────────────────────┬────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     EXECUTION LAYER                                   │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │               Drupal Queue API (Self-Healing)                 │   │
│  │                                                               │   │
│  │  Queue: freida_migration_orchestrator                        │   │
│  │  ├── MigrationStepWorker (processes individual migrations)  │   │
│  │  ├── HealthCheckWorker (validates data integrity)           │   │
│  │  └── NotificationWorker (sends status updates)              │   │
│  │                                                               │   │
│  │  Features:                                                    │   │
│  │  • Automatic retry on failure (3 attempts)                   │   │
│  │  • Checkpoint after each step                                │   │
│  │  • Resume from any point                                     │   │
│  │  • Parallel execution of independent steps                   │   │
│  │  • Health checks between critical steps                      │   │
│  └──────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     DEPLOYMENT LAYER                                  │
│                                                                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                  │
│  │    DEV      │  │    TEST     │  │    PROD     │                  │
│  │  (Acquia)   │  │  (Acquia)   │  │  (Acquia)   │                  │
│  │             │  │             │  │  + Backup   │                  │
│  │  SAML Fix   │  │  SAML Fix   │  │  + Rollback │                  │
│  └─────────────┘  └─────────────┘  └─────────────┘                  │
└──────────────────────────────────────────────────────────────────────┘
```

### 4.1 Drupal Queue Workers

```php
// src/Plugin/QueueWorker/MigrationStepQueue.php
namespace Drupal\freida_migration\Plugin\QueueWorker;

/**
 * @QueueWorker(
 *   id = "freida_migration_step",
 *   title = @Translation("FREIDA Migration Step Worker"),
 *   cron = {"time" = 300}
 * )
 */
class MigrationStepQueue extends QueueWorkerBase {

  public function processItem($data) {
    $migration_id = $data['migration'];
    $dataload_label = $data['dataload_label'];

    // Check if already completed (resume capability)
    $state = \Drupal::state()->get('freida_migration.progress', []);
    if (isset($state['completed'][$migration_id])) {
      \Drupal::logger('freida_migration')->notice('Skipping completed: @m', ['@m' => $migration_id]);
      return;
    }

    // Run migration
    $migration = \Drupal::service('plugin.manager.migration')->createInstance($migration_id);
    $executable = new MigrateExecutable($migration, new MigrateMessage());

    try {
      $result = $executable->import();

      // Mark complete
      $state['completed'][$migration_id] = time();
      \Drupal::state()->set('freida_migration.progress', $state);

      // Run health check
      $this->runHealthCheck($migration_id);

      // Queue next step
      $this->queueNextStep($migration_id, $dataload_label);

      // Send notification
      $this->notify("Completed: $migration_id");

    } catch (\Exception $e) {
      \Drupal::logger('freida_migration')->error($e->getMessage());
      throw $e;  // Drupal will retry automatically
    }
  }
}
```

### 4.2 Self-Healing Features

#### Automatic Retry with Backoff

```php
// In freida_migration.module
function freida_migration_queue_info_alter(&$queues) {
  $queues['freida_migration_step']['retry_delay'] = [
    1 => 60,    // 1st retry: wait 1 minute
    2 => 300,   // 2nd retry: wait 5 minutes
    3 => 900,   // 3rd retry: wait 15 minutes
  ];
  $queues['freida_migration_step']['max_attempts'] = 3;
}
```

#### Checkpoint/Resume System

```php
// Resume command
#[CLI\Command(name: 'freida:resume-migration')]
public function resumeMigration() {
  $state = \Drupal::state()->get('freida_migration.progress', []);

  if (empty($state)) {
    $this->output()->writeln('No migration to resume.');
    return;
  }

  $completed = count($state['completed'] ?? []);
  $total = 14;

  $this->output()->writeln("Resuming from step $completed of $total");

  // Re-queue the next uncompleted step
  $queue = \Drupal::queue('freida_migration_step');
  $next = $this->getNextMigration($state);
  $queue->createItem(['migration' => $next, 'dataload_label' => $state['label']]);
}
```

#### Health Checks Between Steps

```php
private function runHealthCheck($migration_id) {
  $errors = [];

  switch ($migration_id) {
    case 'freida_migration_program_prt1':
      // Verify all programs have sponsor institutions
      $missing = \Drupal::database()->query("
        SELECT COUNT(*) FROM node__field_program_id p
        LEFT JOIN node__field_sponsor_institution s ON s.entity_id = p.entity_id
        WHERE p.bundle='program' AND s.entity_id IS NULL
      ")->fetchField();

      if ($missing > 0) {
        $errors[] = "$missing programs missing sponsor institution";
      }
      break;
  }

  if (!empty($errors)) {
    throw new MigrationHealthCheckException(implode('; ', $errors));
  }
}
```

### 4.3 Teams Integration (Ready to Use)

Add to script after configuration:

```bash
TEAMS_WEBHOOK="${TEAMS_WEBHOOK:-}"

send_teams_notification() {
  local title="$1"
  local message="$2"
  local style="${3:-default}"
  local emoji="${4:-ℹ️}"

  [ -z "$TEAMS_WEBHOOK" ] && return 0

  curl -s -X POST "$TEAMS_WEBHOOK" \
    -H 'Content-Type: application/json' \
    -d "{
      \"type\": \"message\",
      \"attachments\": [{
        \"contentType\": \"application/vnd.microsoft.card.adaptive\",
        \"content\": {
          \"type\": \"AdaptiveCard\",
          \"version\": \"1.4\",
          \"body\": [{
            \"type\": \"TextBlock\",
            \"text\": \"$emoji $title\",
            \"weight\": \"bolder\",
            \"size\": \"medium\"
          }, {
            \"type\": \"TextBlock\",
            \"text\": \"$message\",
            \"wrap\": true
          }]
        }
      }]
    }" >/dev/null 2>&1
}
```

### 4.4 Complete AI Agent Integration

After Revision 4, Claude Code can:

```
User: "Run the December 2025 dataload to all environments"

Claude Code:
1. Checks for existing config OR asks questions:
   - "I see configs/december-2025.yml exists. Use it?"
   - "Target environments: dev, test, prod - correct?"

2. Validates prerequisites:
   - CSVs present and unchanged (checksum match)
   - SSH connections working
   - Disk space adequate

3. Triggers migration via:
   - GitHub Actions workflow dispatch (preferred)
   - OR direct script execution with config

4. Monitors progress:
   - Polls status.json every 5 minutes
   - Receives Teams notifications
   - Alerts on errors

5. Reports completion:
   "Migration complete!
    - Runtime: 4h 23m
    - Programs: 13,974
    - Deployed to: DEV, TEST, PROD
    - Errors: 0
    - View logs: [link]"
```

---

## Implementation Roadmap

### Phase 1: Quick Fixes (Week 1)
- [ ] Add `-y` flag to migrate-update.sh
- [ ] Add `--config` support to local-migration-run.sh
- [ ] Create config file template
- [ ] Test AI agent execution
- [ ] Add Teams notification support

### Phase 2: Optimization (Weeks 2-3)
- [ ] Implement parallel tier execution
- [ ] Tune batch sizes
- [ ] Add database optimizations
- [ ] Test and measure improvements

### Phase 3: Off-Machine Execution (Weeks 4-6)
- [ ] Set up GitHub Actions self-hosted runner
- [ ] Create workflow file
- [ ] Configure secrets
- [ ] Test full workflow
- [ ] Document for team

### Phase 4: Drupal-Native (Months 2-3)
- [ ] Design queue worker architecture
- [ ] Implement MigrationStepQueue
- [ ] Add health checks
- [ ] Implement checkpoint/resume
- [ ] Full production rollout

---

## Quick Reference: What to Implement First

### If You Have 2 Hours
1. Add `-y` flag to migrate-update.sh (lines 20, 58)
2. Update line 1346 to use `-y` instead of `yes y |`

### If You Have 1 Day
1. All of above
2. Add `--config` support
3. Create config template
4. Add Teams notifications

### If You Have 1 Week
1. All of above
2. Implement parallel tiers
3. Database optimizations
4. Full AI agent testing

### If You Have 1 Month
1. All of above
2. GitHub Actions runner
3. Drupal Queue Workers
4. Self-healing features

---

## Files to Modify/Create

| File | Action | Priority |
|------|--------|----------|
| `scripts/migration/migrate-update.sh` | Add `-y` flag | **CRITICAL** |
| `scripts/migration/local-migration-run.sh` | Add `--config`, Teams | **HIGH** |
| `scripts/migration/configs/` | Create directory + templates | **HIGH** |
| `.github/workflows/freida-migration.yml` | Create workflow | **MEDIUM** |
| `src/Plugin/QueueWorker/MigrationStepQueue.php` | Create worker | **FUTURE** |

---

## Summary

| Revision | Effort | Cost | Runtime | AI-Compatible? |
|----------|--------|------|---------|----------------|
| Current | - | $0 | 5-6h | NO |
| **R1: Quick Fixes** | 1-2 days | $0 | 5-6h | YES |
| **R2: Optimized** | 1-2 weeks | $0 | 3-4h | YES |
| **R3: Off-Machine** | 2-3 weeks | $60/mo | 3-4h | YES + API |
| **R4: Self-Healing** | 1-2 months | $0 | 3-4h | YES + Full Auto |

**Recommendation:** Start with Revision 1 (TODAY), then progressively implement R2-R4.

---

## ADDENDUM: Monitoring Architecture (Grounded in Existing Infrastructure)

### Existing Status Infrastructure

The migration already emits these artifacts - **use them, don't reinvent**:

| Artifact | Location | Purpose |
|----------|----------|---------|
| `stepcounter.txt` | `$HOME/logs/stepcounter.txt` | Current step (0-14) |
| `status.txt` | `dataload_rpts/<env>/<date>/run_<time>/status.txt` | Phase, elapsed, progress |
| `run.log` | `dataload_rpts/<env>/<date>/run_<time>/run.log` | Full log with timestamps |
| `check-status.sh` | `scripts/migration/helpers/check-status.sh` | Manual status check |
| `LESSONS_LEARNED.md` | `scripts/migration/LESSONS_LEARNED.md` | Auto-appended errors/warnings |

### Event Semantics for Notifications

Define clear events that trigger notifications:

| Event | Detection Method | Notification |
|-------|-----------------|--------------|
| **START** | `status.txt` created | Config summary, estimated time |
| **PHASE_TRANSITION** | `status.txt` "Current Phase:" changes | Phase name, duration, progress % |
| **STALL** | `run.log` no growth for 10 minutes | Warning: "No activity for 10m" |
| **ERROR** | `run.log` contains "ERROR:" | Alert with error message |
| **WARNING** | `run.log` contains "WARNING:" | Info with warning count |
| **HEARTBEAT** | Every 15 minutes during long phases | "Still running, Phase 4, 2h 15m elapsed" |
| **COMPLETE** | `status.txt` deleted OR Phase 8 logged | Summary with stats, errors, warnings |

### Debounce Rules (Prevent Notification Spam)

```bash
# Debounce settings
PHASE_DEBOUNCE_SECONDS=30        # Don't re-notify same phase within 30s
HEARTBEAT_INTERVAL_SECONDS=900   # 15 minutes between heartbeats
STALL_THRESHOLD_SECONDS=600      # 10 minutes without log growth = stall
ERROR_COOLDOWN_SECONDS=60        # Don't spam same error repeatedly
```

### CLI Monitor Agent: `helpers/monitor-migration.sh`

**Reuses existing infrastructure** - wraps `check-status.sh` with event detection:

```bash
#!/bin/bash
# =============================================================================
# FREIDA Migration Monitor Agent
# =============================================================================
# Watches migration progress and emits events for notifications.
# Reuses existing: stepcounter.txt, status.txt, run.log, check-status.sh
#
# Usage: ./monitor-migration.sh [--teams] [--quiet] [--run-id=<id>]
# =============================================================================

set -e

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
MIGRATION_DIR="$(cd "$SCRIPT_DIR/.." && pwd)"

# Configuration
POLL_INTERVAL=30                  # Check every 30 seconds
HEARTBEAT_INTERVAL=900            # 15 minutes
STALL_THRESHOLD=600               # 10 minutes without log growth
PHASE_DEBOUNCE=30                 # Don't re-notify same phase within 30s

# State tracking
LAST_PHASE=""
LAST_PHASE_TIME=0
LAST_HEARTBEAT_TIME=$(date +%s)
LAST_LOG_SIZE=0
LAST_LOG_CHECK=$(date +%s)
LAST_ERROR_HASH=""
PID_FILE="/tmp/freida-monitor-$$.pid"

# Options
TEAMS_ENABLED=false
QUIET_MODE=false
RUN_ID=""

# Parse arguments
for arg in "$@"; do
  case $arg in
    --teams) TEAMS_ENABLED=true ;;
    --quiet) QUIET_MODE=true ;;
    --run-id=*) RUN_ID="${arg#*=}" ;;
  esac
done

# Cleanup on exit
cleanup() {
  rm -f "$PID_FILE"
  log_monitor "Monitor stopped"
}
trap cleanup EXIT INT TERM

# Write PID file for management
echo $$ > "$PID_FILE"

log_monitor() {
  [ "$QUIET_MODE" = true ] && return
  echo "[$(date '+%H:%M:%S')] MONITOR: $1"
}

# Find active migration (reuse check-status.sh logic)
find_active_run() {
  local status_file
  if [ -n "$RUN_ID" ]; then
    status_file=$(find "$MIGRATION_DIR/dataload_rpts" -path "*$RUN_ID*" -name "status.txt" 2>/dev/null | head -1)
  else
    status_file=$(find "$MIGRATION_DIR/dataload_rpts" -name "status.txt" -type f 2>/dev/null | xargs ls -t 2>/dev/null | head -1)
  fi
  echo "$status_file"
}

# Extract current phase from status.txt
get_current_phase() {
  local status_file="$1"
  grep "Current Phase:" "$status_file" 2>/dev/null | sed 's/Current Phase: //'
}

# Get run.log path from status.txt
get_log_file() {
  local status_file="$1"
  local log_file=$(grep "Report File:" "$status_file" 2>/dev/null | awk '{print $NF}')
  [ -z "$log_file" ] && log_file="$(dirname "$status_file")/run.log"
  echo "$log_file"
}

# Check for new errors in log (since last check)
check_for_errors() {
  local log_file="$1"
  local new_errors=$(tail -100 "$log_file" 2>/dev/null | grep -E "^\[.*\] ERROR:" | tail -5)

  if [ -n "$new_errors" ]; then
    local error_hash=$(echo "$new_errors" | md5sum | cut -d' ' -f1)
    if [ "$error_hash" != "$LAST_ERROR_HASH" ]; then
      LAST_ERROR_HASH="$error_hash"
      echo "$new_errors"
    fi
  fi
}

# Check for warnings
check_for_warnings() {
  local log_file="$1"
  tail -50 "$log_file" 2>/dev/null | grep -c "WARNING:" || echo "0"
}

# Detect stall (no log growth)
check_for_stall() {
  local log_file="$1"
  local current_size=$(stat -f%z "$log_file" 2>/dev/null || stat -c%s "$log_file" 2>/dev/null || echo "0")
  local now=$(date +%s)

  if [ "$current_size" = "$LAST_LOG_SIZE" ]; then
    local stall_duration=$((now - LAST_LOG_CHECK))
    if [ $stall_duration -ge $STALL_THRESHOLD ]; then
      echo "stall:$stall_duration"
    fi
  else
    LAST_LOG_SIZE=$current_size
    LAST_LOG_CHECK=$now
  fi
}

# Send Teams notification (if enabled)
send_teams() {
  local title="$1"
  local message="$2"
  local style="${3:-default}"

  [ "$TEAMS_ENABLED" != true ] && return
  [ -z "$TEAMS_WEBHOOK" ] && return

  # Use existing send_teams_notification function pattern
  curl -s -X POST "$TEAMS_WEBHOOK" \
    -H 'Content-Type: application/json' \
    -d "{
      \"type\": \"message\",
      \"attachments\": [{
        \"contentType\": \"application/vnd.microsoft.card.adaptive\",
        \"content\": {
          \"type\": \"AdaptiveCard\",
          \"version\": \"1.4\",
          \"body\": [{
            \"type\": \"TextBlock\",
            \"text\": \"$title\",
            \"weight\": \"bolder\",
            \"size\": \"medium\"
          }, {
            \"type\": \"TextBlock\",
            \"text\": \"$message\",
            \"wrap\": true
          }]
        }
      }]
    }" >/dev/null 2>&1
}

# Emit event (to stdout and optionally Teams)
emit_event() {
  local event_type="$1"
  local message="$2"
  local style="${3:-default}"

  log_monitor "[$event_type] $message"

  case $event_type in
    START)      send_teams "🚀 Migration Started" "$message" "accent" ;;
    PHASE)      send_teams "📊 Phase Update" "$message" "good" ;;
    HEARTBEAT)  send_teams "💓 Still Running" "$message" "default" ;;
    STALL)      send_teams "⚠️ Possible Stall" "$message" "warning" ;;
    ERROR)      send_teams "🚨 Error Detected" "$message" "attention" ;;
    COMPLETE)   send_teams "✅ Migration Complete" "$message" "good" ;;
  esac
}

# Main monitoring loop
log_monitor "Starting monitor (poll: ${POLL_INTERVAL}s, heartbeat: ${HEARTBEAT_INTERVAL}s)"
log_monitor "Teams notifications: $TEAMS_ENABLED"

STARTED=false

while true; do
  STATUS_FILE=$(find_active_run)

  if [ -z "$STATUS_FILE" ]; then
    if [ "$STARTED" = true ]; then
      # Migration ended (status.txt removed on completion)
      emit_event "COMPLETE" "Migration finished. Check logs for summary."
      exit 0
    fi
    sleep $POLL_INTERVAL
    continue
  fi

  LOG_FILE=$(get_log_file "$STATUS_FILE")
  CURRENT_PHASE=$(get_current_phase "$STATUS_FILE")
  NOW=$(date +%s)

  # Detect start
  if [ "$STARTED" = false ]; then
    STARTED=true
    RUN_ID=$(basename "$(dirname "$STATUS_FILE")")
    emit_event "START" "Run ID: $RUN_ID"
  fi

  # Detect phase transition (with debounce)
  if [ "$CURRENT_PHASE" != "$LAST_PHASE" ]; then
    if [ $((NOW - LAST_PHASE_TIME)) -ge $PHASE_DEBOUNCE ]; then
      emit_event "PHASE" "$CURRENT_PHASE"
      LAST_PHASE="$CURRENT_PHASE"
      LAST_PHASE_TIME=$NOW
      LAST_HEARTBEAT_TIME=$NOW  # Reset heartbeat on phase change
    fi
  fi

  # Heartbeat during long phases
  if [ $((NOW - LAST_HEARTBEAT_TIME)) -ge $HEARTBEAT_INTERVAL ]; then
    ELAPSED=$(grep "Elapsed:" "$STATUS_FILE" 2>/dev/null | head -1)
    emit_event "HEARTBEAT" "$CURRENT_PHASE - $ELAPSED"
    LAST_HEARTBEAT_TIME=$NOW
  fi

  # Check for errors
  ERRORS=$(check_for_errors "$LOG_FILE")
  if [ -n "$ERRORS" ]; then
    emit_event "ERROR" "$ERRORS"
  fi

  # Check for stall
  STALL=$(check_for_stall "$LOG_FILE")
  if [ -n "$STALL" ]; then
    STALL_MINS=$((${STALL#stall:} / 60))
    emit_event "STALL" "No log activity for ${STALL_MINS} minutes. Check if migration is stuck."
  fi

  sleep $POLL_INTERVAL
done
```

### Opt-In Per Run

Add flag to local-migration-run.sh:

```bash
# In argument parsing
START_MONITOR=false
for arg in "$@"; do
  case $arg in
    --monitor) START_MONITOR=true ;;
  esac
done

# After configuration phase, before execution
if [ "$START_MONITOR" = true ]; then
  log "Starting background monitor agent..."
  "$HELPERS_DIR/monitor-migration.sh" --teams --run-id="$RUN_ID" &
  MONITOR_PID=$!
  echo $MONITOR_PID > "$LOCAL_RUN_DIR/monitor.pid"
  log "Monitor PID: $MONITOR_PID"
fi

# At end of script (cleanup)
if [ -f "$LOCAL_RUN_DIR/monitor.pid" ]; then
  kill $(cat "$LOCAL_RUN_DIR/monitor.pid") 2>/dev/null || true
  rm -f "$LOCAL_RUN_DIR/monitor.pid"
fi
```

### Teams Webhook Secret Handling

**Never store in git.** Options:

```bash
# Option 1: Environment variable (recommended)
export TEAMS_WEBHOOK="https://xxx.webhook.office.com/..."

# Option 2: Webhook file (gitignored)
echo "https://xxx.webhook.office.com/..." > ~/.freida-teams-webhook
chmod 600 ~/.freida-teams-webhook

# In script:
TEAMS_WEBHOOK="${TEAMS_WEBHOOK:-$(cat ~/.freida-teams-webhook 2>/dev/null)}"
```

Add to `.gitignore`:
```
.freida-teams-webhook
*-webhook*
*.secrets
```

### Teams Card Schema

```json
{
  "type": "AdaptiveCard",
  "version": "1.4",
  "body": [
    {
      "type": "TextBlock",
      "text": "${EMOJI} ${TITLE}",
      "weight": "bolder",
      "size": "medium"
    },
    {
      "type": "FactSet",
      "facts": [
        {"title": "Phase:", "value": "${CURRENT_PHASE}"},
        {"title": "Elapsed:", "value": "${ELAPSED_TIME}"},
        {"title": "Progress:", "value": "${PROGRESS_PERCENT}%"},
        {"title": "Errors:", "value": "${ERROR_COUNT}"},
        {"title": "Warnings:", "value": "${WARNING_COUNT}"}
      ]
    },
    {
      "type": "TextBlock",
      "text": "${MESSAGE}",
      "wrap": true
    }
  ],
  "actions": [
    {
      "type": "Action.OpenUrl",
      "title": "View Full Log",
      "url": "${LOG_URL}"
    }
  ]
}
```

### Dedupe Rules

Track sent notifications to avoid spam:

```bash
# In monitor-migration.sh
SENT_PHASES_FILE="/tmp/freida-monitor-$RUN_ID-sent"

phase_already_sent() {
  local phase="$1"
  grep -q "^${phase}$" "$SENT_PHASES_FILE" 2>/dev/null
}

mark_phase_sent() {
  local phase="$1"
  echo "$phase" >> "$SENT_PHASES_FILE"
}

# Before sending phase notification
if ! phase_already_sent "$CURRENT_PHASE"; then
  emit_event "PHASE" "$CURRENT_PHASE"
  mark_phase_sent "$CURRENT_PHASE"
fi
```

### Mute Toggle

```bash
# Usage: ./monitor-migration.sh --mute
# Creates mute file that suppresses Teams notifications

MUTE_FILE="/tmp/freida-monitor-mute"

if [ -f "$MUTE_FILE" ]; then
  TEAMS_ENABLED=false
  log_monitor "Notifications muted (remove $MUTE_FILE to unmute)"
fi

# To mute: touch /tmp/freida-monitor-mute
# To unmute: rm /tmp/freida-monitor-mute
```

### Log Rotation Handling

Use `tail -F` (capital F) which follows by name, handles rotation:

```bash
# Instead of tracking byte offsets, use tail -F with timeout
monitor_log_stream() {
  local log_file="$1"

  # tail -F follows file by name, handles rotation
  # timeout prevents hanging if file disappears
  timeout --foreground 30 tail -F -n 0 "$log_file" 2>/dev/null | while read -t 35 line; do
    # Check for errors/warnings in real-time
    if echo "$line" | grep -q "ERROR:"; then
      emit_event "ERROR" "$line"
    fi
  done
}
```

### MCP Server (Future Work - Contract Definition Only)

If we build an MCP server later, here's the contract:

```typescript
// freida-migration-mcp/types.ts

interface MigrationEvent {
  type: 'START' | 'PHASE' | 'HEARTBEAT' | 'ERROR' | 'WARNING' | 'STALL' | 'COMPLETE';
  timestamp: string;       // ISO 8601
  run_id: string;
  phase?: string;          // Current phase name
  step?: number;           // 0-14 from stepcounter.txt
  elapsed_seconds?: number;
  message: string;
  metadata?: {
    errors_count?: number;
    warnings_count?: number;
    node_count?: number;
    program_count?: number;
  };
}

interface MigrationStatus {
  run_id: string;
  dataload_label: string;
  started_at: string;
  current_phase: string;
  current_step: number;
  elapsed_seconds: number;
  status: 'running' | 'complete' | 'failed' | 'stalled';
  errors: string[];
  warnings: string[];
}

// MCP Tools
interface FreidaMigrationMCP {
  // Read current status (pulls from existing status.txt)
  get_migration_status(): MigrationStatus;

  // Subscribe to events (Claude receives callbacks)
  subscribe_to_events(callback: (event: MigrationEvent) => void): void;

  // Start migration with config
  start_migration(config: MigrationConfig): { run_id: string };

  // Cancel running migration
  cancel_migration(run_id: string): boolean;
}

// Auth: Use Claude Code's existing authentication
// No separate auth needed - MCP runs locally
```

**Implementation deferred** - the bash monitor agent covers 90% of use cases.

---

## Summary: Monitoring Approach

| Component | Status | Source of Truth |
|-----------|--------|-----------------|
| Status polling | Use existing `check-status.sh` | `status.txt` |
| Phase detection | Parse `status.txt` "Current Phase:" | Existing |
| Step tracking | Read `$HOME/logs/stepcounter.txt` | Existing |
| Error detection | Grep `run.log` for "ERROR:" | Existing |
| Stall detection | Monitor `run.log` file size | NEW (simple) |
| Heartbeat | Timer-based, report current phase | NEW (simple) |
| Teams notifications | Curl to webhook | NEW |
| Debounce/dedupe | In-memory tracking | NEW |
| MCP server | Future work, contract defined | DEFERRED |

**Key Principle:** Don't create new status files. Tap into what's already there.

---

*Document generated by Claude Code analysis agents*
