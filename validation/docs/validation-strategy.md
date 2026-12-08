# Migration Validation Strategy

## Overview

When migrating pipelines from ADO to GitHub Actions, each service must pass
validation checks that confirm the migrated workflow produces equivalent results.

## Validation Layers

### 1. Artifact Comparison

Compare build output artifacts:
- File count within 20% tolerance
- Expected file types present
- Artifact size within expected range

Tool: `validation/scripts/compare_artifacts.py`

### 2. Test Count Comparison

Compare test execution results:
- Total test count within 5% tolerance
- Pass rate meets minimum threshold
- No new test failures introduced

Tool: `validation/scripts/compare_test_counts.py`

### 3. Deployment Verification

After migration, verify:
- Deployment targets are identical
- Environment variables match
- Release-orchestrator receives notifications
- Compliance attestations are generated

### 4. Non-Build Workload Review

Pipelines classified as non-build workloads require separate review:
- Determine if they should migrate at all
- Consider alternative compute platforms
- Validate schedule equivalence if migrated

## Baseline Management

Baselines are stored in `validation/baselines/<service>/`.

Each service should have:
- `expected-artifacts.json` — artifact expectations
- `test-counts.json` — test execution expectations

## Running Validation

The scripts need Python 3.9 or newer (`python3` on Ubuntu); `validate_migration.py` needs 3.10 or newer and exits on 3.9.
`validate_migration.py` also needs PyYAML: `sudo apt-get install python3-yaml`, or `pip install pyyaml`
inside a virtual environment (Ubuntu 24.04 refuses a system-wide `pip install`; `python3 -m venv` needs
`sudo apt-get install python3-venv`). The other scripts use only the standard library.

Pipelines that pin templates on other branches (such as risk-batch on `staging/preprod`) need those
branches fetched first, as the validate-migration workflow does:
`git fetch --no-tags origin '+refs/heads/*:refs/remotes/origin/*'`. Without them the validator reads the
checkout's copy of the template.

```bash
# Full migration scorecard for one service (what the validate-migration workflow runs;
# needs a migrated workflow, which main does not have yet). Replace <service> with the
# service the branch migrates, such as pricing-engine or market-sim. For risk-batch-legacy.yml use
# --ado-pipeline services/risk-batch/azure-pipelines-legacy.yml. On older migration branches whose
# validator has no --repo-root option, drop that flag.
python3 validation/scripts/validate_migration.py \
  --service <service> \
  --ado-pipeline services/<service>/azure-pipelines.yml \
  --gha-workflow .github/workflows/<service>-ci.yml \
  --baselines validation/baselines --repo-root .

# Compare artifacts for a single service (set WORK and DROP first; see "Inputs for the comparison scripts" below)
python3 validation/scripts/compare_artifacts.py \
  --baseline validation/baselines/pricing-engine/expected-artifacts.json \
  --artifacts "$DROP"

# Compare test counts
python3 validation/scripts/compare_test_counts.py \
  --baseline validation/baselines/pricing-engine/test-counts.json \
  --actual "$WORK/test-results.json"

# Generate summary report
python3 validation/scripts/summarize_build_results.py \
  --baselines validation/baselines/
```

### Inputs for the comparison scripts

`compare_artifacts.py` and `compare_test_counts.py` don't build or test anything. They read outputs
you produce first, and both exit 1 when any check fails. Both count every file in the directory they
read, so start from a new private directory each run:

```bash
WORK=$(mktemp -d) && DROP="$WORK/drop" && mkdir "$DROP"
```

- `--artifacts` is a directory of loose build output. Use the migrated workflow's uploaded artifact
  (`gh run download <run-id> -n <artifact-name> -D "$DROP"`), or publish locally:
  `dotnet publish services/pricing-engine/src/PricingEngine/PricingEngine.csproj -c Release -o "$DROP"`.
  Don't use the ADO pipeline's artifact: the baselines describe that build, so it can pass without the
  migrated workflow producing anything (its `DotNetCoreCLI@2` publish step also zips the output by default).
- `--actual` is the JSON that `build-tools/scripts/normalize_test_results.py` writes from JUnit XML
  results (it reads only `*.xml` files in JUnit format). Produce the XML first. For pricing-engine,
  `dotnet test` produces no JUnit XML as checked in: its built-in `trx` logger output is skipped (0 tests),
  and the test project doesn't reference a JUnit logger such as `JunitXml.TestLogger`. With that package
  added, run the tests, then normalize:
  `dotnet test services/pricing-engine/PricingEngine.sln -c Release --logger "junit;LogFilePath=$WORK/junit/results.xml"`,
  then `python3 build-tools/scripts/normalize_test_results.py --input-dir "$WORK/junit" --output "$WORK/test-results.json"`.

The pricing-engine baselines describe the legacy ADO build, not the scaffold under `services/pricing-engine/`,
so the scaffold fails them. A local run fails 3 of 3 artifact checks: 7 files instead of 12, no `.xml`, and
0.11 MB, outside 5–50 MB. The test-count check fails with 36 tests instead of 187; the pass-rate check passes.
`summarize_build_results.py` only reports which services have an `expected-artifacts.json`; it doesn't read
results yet.
