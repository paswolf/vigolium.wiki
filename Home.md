# Vigolium security review checklist

Use this checklist to prepare a Vigolium project and review stored findings. The commands do not send test requests to the application.

## 1. Set the scope and paths

- Record the systems that you have approval to review.
- Open Bash.
- Make sure that `vigolium` on `PATH` is the build from the fork.

  ```bash
  command -v vigolium
  ```

- Enter the full path to the Vigolium fork and the project name.

  ```fish
  read -L -P 'Vigolium fork directory: ' VIGOLIUM_DIR
  read -P 'Project name: ' PROJECT
  ```

## 2. Apply the Vigolium settings

The script changes the Vigolium settings for your user account. These settings can also affect other projects.

- Examine the changes before you apply them.

  ```bash
  bash "$VIGOLIUM_DIR/scripts/apply-settings.sh" --dry-run
  ```

- If the settings do not have approval for your environment, go to step 3.
- Apply the settings.

  ```bash
  bash "$VIGOLIUM_DIR/scripts/apply-settings.sh"
  ```

- Make sure that `--verify` gives exit code `0` before you continue.

  ```bash
  bash "$VIGOLIUM_DIR/scripts/apply-settings.sh" --verify
  ```

## 3. Create the project and import the OpenAPI file

- Create the project if it does not exist.

  ```bash
  vigolium project create "$PROJECT"
  ```

- If the project has no OpenAPI file, go to step 4.
- Enter the full path to the OpenAPI file.

  ```bash
  read -r -p 'OpenAPI file: ' SPEC_FILE
  ```

- Make sure that the OpenAPI file uses only local references.
- Make sure that each URL in `servers` is in the approved scope.
- Import the file without fetching HTTP responses.

  ```bash
  vigolium ingest -i "$SPEC_FILE" --spec-url --disable-fetch-response \
    --project-name "$PROJECT"
  ```

  Vigolium uses the `servers` entries to make request records. Do not add an `Authorization` header. This import does not need credentials.

- Examine the stored endpoints in the project.

  ```bash
  vigolium endpoints --project-name "$PROJECT"
  ```

## 4. Examine known issues and code changes

- Record the versions of the application, its dependencies, and its active extensions.
- Compare these versions with the affected versions in the vendor security advisories.
- If the source code is available, examine access and input checks in the changed code.
- Record the advisory ID or the source file and line number for each issue.

## 5. Review stored findings

- List the high and critical findings with the `confirmed` or `triaged` status.

  ```bash
  vigolium finding --project-name "$PROJECT" --min-severity high \
    --verdict confirmed,triaged
  ```

- If the list is empty, stop here.
- Examine the stored evidence for each finding.
- Keep a finding open if the evidence is not sufficient.

### Optional: check findings with a model

Use this procedure only if the model provider has approval to receive the evidence.

- Make sure the evidence contains no credentials or other data that the provider cannot receive.
- Get the project UUID for the model check.

  ```bash
  PROJECT_UUID=$(vigolium project current --project-name "$PROJECT" -j --fields uuid \
    | jq -er '.items[0].uuid')
  ```

- Enter the IDs of the approved models. Use commas between IDs.

  ```bash
  read -r -p 'Review model IDs: ' REVIEW_MODELS
  ```

- Enter the path to an existing private report directory outside the source repository.

  ```bash
  read -r -p 'Private report directory: ' REPORT_DIR
  ```

- Run the findings check with the default options. These options prevent requests to the application and changes to finding status.

  ```bash
  REVIEW_DIR=$(mktemp -d "$REPORT_DIR/vigolium-findings.XXXXXX") &&
  bash "$VIGOLIUM_DIR/scripts/check-findings.sh" --run \
    --project "$PROJECT_UUID" --models "$REVIEW_MODELS" --outdir "$REVIEW_DIR"
  ```

  The script sends stored evidence to the model provider. It saves the verdicts in `REVIEW_DIR` and prints the `vigolium export --only findings --verdict confirmed,triaged ...` command for the findings that survived the re-check.

- Examine each verdict against the stored evidence.
- If the reviewed verdicts should change the stored finding status, add `--apply-consensus` to the same command to apply the unanimous verdicts.
- Do not put project data, evidence, or verdict files in the public wiki.
