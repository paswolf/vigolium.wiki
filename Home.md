# Shopware security review checklist

Use this checklist to prepare a local Vigolium project and review Shopware findings. The commands do not send test requests to Shopware.

## 1. Set the paths

- [ ] Open Bash in the Shopware test directory.
- [ ] Make sure that `vigolium` on `PATH` is the build from the fork.

  ```bash
  command -v vigolium
  ```

- [ ] Set the paths and the project name. Change the paths if necessary.

  ```bash
  VIGOLIUM_DIR="$HOME/Projects/vigolium"
  SPEC_FILE="$HOME/Projects/sandbox/shopware/api-docs/openapi.json"
  PROJECT=shopware-qwen-local
  ```

## 2. Apply the Vigolium settings

The script changes the Vigolium settings for your user account. These settings can also affect other projects.

- [ ] Examine the changes before you apply them.

  ```bash
  bash "$VIGOLIUM_DIR/scripts/apply-settings.sh" --dry-run
  ```

- [ ] Apply the settings.

  ```bash
  bash "$VIGOLIUM_DIR/scripts/apply-settings.sh"
  ```

- [ ] Make sure that `--verify` gives exit code `0` before you continue.

  ```bash
  bash "$VIGOLIUM_DIR/scripts/apply-settings.sh" --verify
  ```

## 3. Create the project and import the OpenAPI file

- [ ] Create the project if it does not exist.

  ```bash
  vigolium project create "$PROJECT"
  ```

- [ ] Make sure that the OpenAPI file uses only local references.
- [ ] Make sure that its `servers` entries match the local Shopware instance.
- [ ] Import the file without fetching HTTP responses.

  ```bash
  vigolium ingest -i "$SPEC_FILE" --spec-url --disable-fetch-response \
    --project-name "$PROJECT"
  ```

  This command uses the `servers` entries to make request records. Do not add an `Authorization` header. Vigolium stores the generated requests, and this import does not need credentials.

- [ ] Examine the stored endpoints in the project.

  ```bash
  vigolium endpoints --project-name "$PROJECT"
  ```

## 4. Examine known issues and code changes

- [ ] Record the installed Shopware version and the versions of active extensions.
- [ ] Compare these versions with the affected versions in the vendor security advisories.
- [ ] Examine access and input checks in the changed source code.
- [ ] Record the advisory ID or the source file and line number for each issue.

## 5. Review stored findings

- [ ] List the high and critical findings that have the `confirmed` or `triaged` status.

  ```bash
  vigolium finding --project-name "$PROJECT" --min-severity high \
    --verdict confirmed,triaged
  ```

- [ ] If the list is empty, stop here.
- [ ] Get the project UUID.

  ```bash
  PROJECT_UUID=$(vigolium project current --project-name "$PROJECT" -j --fields uuid \
    | jq -er '.items[0].uuid')
  ```

- [ ] Make sure that the model provider has approval to receive the stored evidence.
- [ ] Enter the IDs of the approved models. Use commas between IDs.

  ```bash
  read -r -p 'Review model IDs: ' REVIEW_MODELS
  ```

- [ ] Run the findings check. Keep the default settings that prevent live requests and status changes.

  ```bash
  REVIEW_DIR=$(mktemp -d "$PWD/finding-checks.XXXXXX")
  fish "$VIGOLIUM_DIR/scripts/check-findings.fish" --run \
    --project "$PROJECT_UUID" --models "$REVIEW_MODELS" --outdir "$REVIEW_DIR"
  ```

  The script sends stored evidence to the model provider. It saves the verdicts in `REVIEW_DIR`. It does not change the findings in the project.

- [ ] Examine each verdict against the stored evidence.
- [ ] Keep a finding open if the evidence is not sufficient.
- [ ] Keep the evidence and verdict files out of the public wiki.
