[Português](tutorial-requisito-ao-aceite.md) | **English**

# From specification to acceptance with Spec Kit and CemgSpec

Implement a customer registration rule, record a test run and developer sign-off, and inspect the evidence links in CemgSpec. The example uses a Python CLI and a temporary SQLite database with fictional data. The outputs below are expected results. Record what you actually observe and the human decision you receive.

## Track delivery with CemgSpec

The preset organizes requirements, tasks, and validation records. **CemgSpec** complements that workflow with a Windows dashboard. Open the same project in read-only mode to follow the links between requirements, tasks, test evidence, and sign-off decisions.

[Explore CemgSpec](https://github.com/cwgbittencourt/CemgSpec/blob/main/README.en.md) · [Download the Windows release](https://github.com/cwgbittencourt/CemgSpec/releases/tag/v1.0.0)

[![CemgSpec requirements screen showing traceability links](https://raw.githubusercontent.com/cwgbittencourt/CemgSpec/70f7ab7fd9baef6938abd8fb07797eced3b316e9/docs/assets/screen-requisitos.png)](https://github.com/cwgbittencourt/CemgSpec/blob/main/README.en.md)

_Example of the CemgSpec requirements screen. The interface shown is in Portuguese._

## 1. Set up a demo project

Use Git, Python 3.11 or later, Spec Kit 1.1.3 (the version listed in the preset's validation report), and CemgSpec 1.0.0 for Windows x64. Configure an agent integration if you want to generate the documents using Spec Kit commands. Open PowerShell in a working directory and run:

```powershell
git clone https://github.com/cwgbittencourt/cemg-speckit-preset.git
specify init demo-cadastro --integration codex --script ps
Set-Location demo-cadastro
specify preset add --dev ..\cemg-speckit-preset
specify preset list
specify preset resolve spec-template
specify preset resolve speckit.tasks
```

Use the constitution command for your integration to set the project's principles. Include traceability, reproducible execution, and human sign-off. Then use the specify, plan, and tasks commands with the content below. Check the directory created under `specs/`. This example uses `specs/001-cadastro`. Adjust the paths in the commands if your directory has a different name.

## 2. Write the requirement and criteria in `spec.md`

```markdown
# Customer registration

## User Story 1 — Register a customer (US1)

As an operator, I want to register a customer by email so I can identify their record without creating duplicates.

## Functional Requirements

- **RF-001** — Registration must persist a valid customer and reject a repeated email address.

## Acceptance Criteria

- **US1-AC01** (RF-001) — Given an empty database, when I register ana@example.test,
  the CLI exits with code 0 and the lookup finds one record.
- **US1-AC02** (RF-001) — Given the existing customer, when I submit ana@example.test again,
  the CLI exits with code 2 and the lookup still finds one record.

## Scope

Local CLI and SQLite. Email comparison uses the supplied value as-is.
Web UI, authentication, and email format validation are outside this exercise.
Runtime dependencies: Python 3 and write access to the temporary directory.
```

Adapt this content to the headings in the active preset template and keep the requirement, story, and criterion IDs. Those IDs connect the artifacts.

## 3. Link the requirement to the plan and tasks

In `plan.md`, explain that **RF-001** is enforced by a SQLite uniqueness constraint. The CLI exposes `add` and `count`. The integration test starts the CLI in separate processes, uses a temporary database, and checks exit codes and the persisted count. The developer repeats the operations on the candidate revision. Review the CLI, test, and reproduction steps together.

Use the preset's format in `tasks.md` and record these links:

```markdown
# Tasks — Customer registration

## US1 — Register a customer

- [ ] T001 [US1] Implement add and count in cadastro.py for RF-001.
- [ ] T002 [US1] Test US1-AC01 and US1-AC02 in test_cadastro.py after T001.
- [ ] T003 [US1] Run the CLI and tests on the candidate revision and record evidence after T002.
- [ ] T004 [US1] Review the diff, record findings, and prepare validation/US1-dev.md after T003.
- [ ] T005 [US1] Follow the procedure and record the developer decision in acceptance/US1.md after T004.
```

Run your integration's analyze command to check consistency across the specification, plan, tasks, and criteria. Complete the template fields and check off tasks as you finish them.

## 4. Implement and test

Create `cadastro.py` at the project root:

```python
import argparse
import sqlite3
from contextlib import closing


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("database")
    parser.add_argument("action", choices=["add", "count"])
    parser.add_argument("email")
    args = parser.parse_args()

    with closing(sqlite3.connect(args.database)) as db, db:
        db.execute("CREATE TABLE IF NOT EXISTS clients (email TEXT NOT NULL UNIQUE)")
        if args.action == "count":
            row = db.execute(
                "SELECT COUNT(*) FROM clients WHERE email = ?", (args.email,)
            ).fetchone()
            print(row[0])
            return 0
        try:
            db.execute("INSERT INTO clients (email) VALUES (?)", (args.email,))
        except sqlite3.IntegrityError:
            print("Email already registered")
            return 2
        print("Customer registered")
        return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Create `test_cadastro.py` in the same directory:

```python
import subprocess
import sys
import tempfile
import unittest
from pathlib import Path

CLI = Path(__file__).with_name("cadastro.py")
EMAIL = "ana@example.test"


class CadastroTest(unittest.TestCase):
    def test_cadastro_e_duplicidade(self):
        with tempfile.TemporaryDirectory() as folder:
            database = Path(folder) / "cadastro.sqlite"

            def invoke(action):
                return subprocess.run(
                    [sys.executable, str(CLI), str(database), action, EMAIL],
                    capture_output=True, text=True, check=False,
                )

            self.assertEqual(invoke("add").returncode, 0)  # US1-AC01
            first_count = invoke("count")
            self.assertEqual((first_count.returncode, first_count.stdout.strip()), (0, "1"))
            self.assertEqual(invoke("add").returncode, 2)  # US1-AC02
            final_count = invoke("count")
            self.assertEqual((final_count.returncode, final_count.stdout.strip()), (0, "1"))
```

Commit the implementation and tests. Confirm the files under test are part of the candidate revision and the code has no outstanding local changes. Review the diff and save your findings in `evidence/US1-review.md` under the feature directory.

```powershell
git add -- cadastro.py test_cadastro.py
git commit -m "Implementa cadastro sem duplicidade"
$rev = git rev-parse HEAD
$feature = 'specs/001-cadastro'
$preset = '.specify/presets/cemg-speckit-preset'
python "$preset/tools/record_test.py" --feature $feature --cwd . --revision $rev -- python -m unittest -v test_cadastro
```

Keep the test-run JSON path returned by the recorder. Check the results and logs before linking them to the gate record. The test exercises the actual CLI and checks persisted data.

## 5. Reproduce the story and collect sign-off

Create `validation/US1-dev.md` from the [developer validation template](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/templates/dev-validation-template.md). Include the candidate revision and the procedure below. The agent can run it and record its own observations. The developer repeats it with a separate empty database and records their own observations.

```powershell
$demoDir = Join-Path ([System.IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString())
New-Item -ItemType Directory -Path $demoDir | Out-Null
$db = Join-Path $demoDir 'cadastro.sqlite'

python cadastro.py $db add ana@example.test
"First registration exit code: $LASTEXITCODE"  # expected: 0
python cadastro.py $db count ana@example.test   # expected: 1

python cadastro.py $db add ana@example.test
"Second registration exit code: $LASTEXITCODE"    # expected: 2
python cadastro.py $db count ana@example.test  # expected: 1
```

Save the actual output under the feature directory as separate files, for example `evidence/US1-ai-cli.txt` and `evidence/US1-dev-cli.txt`. Use the [product execution template](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/templates/product-execution-template.json) for two JSON records, one for `AI` and one for `DEV`. Set `medium` to `CLI` and record the revision, commands, inputs, scenarios, observed outcomes, and final count. For each artifact, record its feature-relative path and SHA-256.

Create `acceptance/US1.md` from the [acceptance template](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/templates/acceptance-template.md). Leave the staging decision at `PENDENTE` (pending) until the developer has run the procedure and decided. Record their identity, date and time zone, revision, and evidence reference. If they approve, enter `Decisão: ACEITO` in the developer decision block. These literal labels match the preset's record format. Leave end-user and product-owner production decisions pending for this exercise.

## 6. Check the acceptance gate

Create `verification/acceptance.json` from the [stage template](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/templates/stage-status-template.json). Use the `acceptance` checks in [gate-requirements.json](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/policies/gate-requirements.json).

| Field | Value |
| --- | --- |
| `schema_version`, `stage`, `revision` | `1`, `acceptance`, and the actual tested SHA. |
| `state`, `blockers`, `checks` | Start with `BLOCKED`. List blockers and leave unverified checks false. |
| `evidence` | Entries with `path`, `sha256`, and `kind`. Include the recorder JSON (`test-run`), both execution JSON files (`product-execution`), and the decision source (`document`). |
| `human_decisions` | After sign-off, add `kind: story-acceptance`, `decision: APPROVED`, `actor`, `timestamp`, `revision`, and `source`. The source path must also be listed in `evidence`. |

Use paths relative to the feature directory inside the record, such as `acceptance/US1.md`. To get a file's hash in PowerShell and run the gate:

```powershell
(Get-FileHash "$feature/acceptance/US1.md" -Algorithm SHA256).Hash.ToLowerInvariant()
python "$preset/tools/check_gate.py" --feature $feature --record verification/acceptance.json --stage acceptance --revision $rev --project .
```

Run it with the decision still pending. The gate should fail. After the review, both observed executions, and an attributed sign-off, verify the checks, clear resolved blockers, set `READY`, and run it again. In a **copy** of the demo project, change a piece of evidence after recording its hash to see the gate fail again. Keep the original evidence and history.

## 7. Inspect the links in CemgSpec

1. Open **Projetos → Carregar projeto** (Projects → Load project) and select the root of `demo-cadastro`, which contains `.specify/` and `specs/`. Choose an external report directory.
2. In **Requisitos** (Requirements), open **RF-001**. Check the links to the specification, plan, and tasks. If a link is missing, verify the literal identifier and source path.
3. In **Visão Técnica** (Technical View), compare the available documents and readiness state with the gate result. In **Visão de Negócio** (Business View), locate **US1** and check developer validation and pending end-user and product-owner decisions. Use the badges to see the expected evidence paths.
4. Export a report. Ask a colleague to find the requirement, test, and sign-off using the paths shown. They should be able to explain what was tested, on which revision, and who accepted it for staging.

CemgSpec reads the project records and writes reports to your chosen destination. The gate checks record structure and file integrity. Use the observed results and attributed records to judge execution and test quality.

## References

- [Preset adoption and compatibility](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/docs/ADOCAO.md)
- [Project controls and setup](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/docs/CONTROLES.md)
- [Reproducible execution and acceptance](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/docs/EXECUCAO.md)
- [CemgSpec screen guide](https://github.com/cwgbittencourt/CemgSpec/blob/main/docs/GUIA_DE_USO_TELAS.md)
