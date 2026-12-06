**Português** | [English](tutorial-requisito-ao-aceite.en.md)

# Da especificação ao aceite com Spec Kit e CemgSpec

Neste tutorial, você implementa uma regra de cadastro, registra o teste e o aceite do DEV e acompanha os vínculos no CemgSpec. O exemplo usa uma CLI Python e um banco SQLite temporário. Os dados são fictícios. Os resultados abaixo são esperados. Registre os resultados observados e a decisão humana durante a sua execução.

## Acompanhe a entrega com o CemgSpec

O preset organiza os requisitos, as tarefas e os registros de validação. O **CemgSpec** complementa esse fluxo com uma visão de acompanhamento no Windows. Abra o mesmo projeto para consultar, em modo somente leitura, os vínculos entre requisitos, tarefas, evidências de teste e decisões de aceite.

[Conheça o CemgSpec](https://github.com/cwgbittencourt/CemgSpec) · [Baixe a versão para Windows](https://github.com/cwgbittencourt/CemgSpec/releases/tag/v1.0.0)

[![Tela de requisitos do CemgSpec, com os vínculos de rastreabilidade](https://raw.githubusercontent.com/cwgbittencourt/CemgSpec/70f7ab7fd9baef6938abd8fb07797eced3b316e9/docs/assets/screen-requisitos.png)](https://github.com/cwgbittencourt/CemgSpec)

_Exemplo da tela de requisitos do CemgSpec._

## 1. Prepare um projeto de demonstração

Use Git, Python 3, Spec Kit 1.1.3 (versão documentada nos testes do preset) e CemgSpec 1.1.0 para Windows x64. Tenha uma integração de agente ativa se quiser gerar os documentos com os comandos do Spec Kit. Abra o PowerShell em uma pasta de trabalho e execute:

```powershell
git clone https://github.com/cwgbittencourt/cemg-speckit-preset.git
specify init demo-cadastro --integration codex --script ps
Set-Location demo-cadastro
specify preset add --dev ..\cemg-speckit-preset
specify preset list
specify preset resolve spec-template
specify preset resolve speckit.tasks
```

No agente, use `/speckit.constitution` para definir a constituição do projeto. Inclua rastreabilidade, execução reproduzível e aceite humano. Em seguida, use `/speckit.specify`, `/speckit.plan` e `/speckit.tasks` com o conteúdo das seções seguintes. Confira a pasta criada sob `specs/`. Neste tutorial, ela é `specs/001-cadastro`. Se a sua pasta tiver outro nome, ajuste o caminho nos comandos.

## 2. Escreva o requisito e os critérios em `spec.md`

```markdown
# Cadastro de clientes

## História de Usuário 1 — Cadastrar um cliente (US1)

Como operador, quero cadastrar um cliente por e-mail para identificar seu registro sem criar duplicatas.

## Requisitos funcionais

- **RF-001** — O cadastro deve persistir um cliente válido e rejeitar a repetição do mesmo e-mail.

## Critérios de aceite

- **US1-AC01** (RF-001) — Dada uma base vazia, ao cadastrar ana@example.test,
  a CLI retorna código 0 e a consulta encontra um registro.
- **US1-AC02** (RF-001) — Dado o cadastro anterior, ao repetir ana@example.test,
  a CLI retorna código 2 e a consulta continua encontrando um registro.

## Escopo

CLI local e SQLite. A comparação usa o e-mail informado literalmente.
Interface web, autenticação e validação de formato estão fora deste exercício.
Dependências da execução: Python 3 e acesso de escrita à pasta temporária.
```

## 3. Ligue o requisito ao plano e às tarefas

Em `plan.md`, registre que **RF-001** será implementado com uma restrição de unicidade SQLite. A CLI terá duas operações, `add` e `count`. O teste de integração invocará a CLI em um processo separado, em uma pasta temporária, e verificará os códigos de saída e a contagem persistida. O DEV repetirá as operações na revisão candidata. A unidade de revisão é uma mudança com a CLI, o teste e o roteiro de reprodução.

Em `tasks.md`, use o formato do preset e registre estes vínculos:

```markdown
# Tarefas — Cadastro de clientes

## US1 — Cadastrar um cliente

- [ ] T001 [US1] Implementar add e count em cadastro.py para RF-001.
- [ ] T002 [US1] Testar US1-AC01 e US1-AC02 em test_cadastro.py após T001.
- [ ] T003 [US1] Executar a CLI e os testes na revisão candidata e registrar as evidências após T002.
- [ ] T004 [US1] Revisar o diff, registrar os achados e preparar validation/US1-dev.md após T003.
- [ ] T005 [US1] Reproduzir o roteiro e registrar a decisão do DEV em acceptance/US1.md após T004.
```

Use `/speckit.analyze` para revisar a coerência entre spec, plano, tarefas e critérios. Complete os campos exigidos pelos templates e marque cada tarefa conforme ela for concluída.

## 4. Implemente e teste

Crie `cadastro.py` na raiz do projeto:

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
            print("E-mail já cadastrado")
            return 2
        print("Cliente cadastrado")
        return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Crie `test_cadastro.py` na mesma pasta:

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

Registre a implementação e os testes em Git. Confira que os arquivos a testar estão na revisão candidata e que o código não tem alterações locais fora dela. Faça a revisão do diff e guarde o resultado em `evidence/US1-review.md` dentro da pasta da história.

```powershell
git add -- cadastro.py test_cadastro.py
git commit -m "Implementa cadastro sem duplicidade"
$rev = git rev-parse HEAD
$feature = 'specs/001-cadastro'
$preset = '.specify/presets/cemg-speckit-preset'
python "$preset/tools/record_test.py" --feature $feature --cwd . --revision $rev -- python -m unittest -v test_cadastro
```

Guarde o caminho do JSON de execução retornado pelo coletor. Confira os resultados e os logs antes de associá-los ao gate. O teste aciona o meio real de uso, a CLI, e consulta o estado persistido.

## 5. Reproduza a história e colha o aceite

Crie `validation/US1-dev.md` a partir do template de validação DEV. Inclua a revisão candidata e este roteiro. A IA pode executar o roteiro e registrar suas próprias observações. O DEV repete o roteiro com outro banco vazio e registra as observações dele.

```powershell
$demoDir = Join-Path ([System.IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString())
New-Item -ItemType Directory -Path $demoDir | Out-Null
$db = Join-Path $demoDir 'cadastro.sqlite'

python cadastro.py $db add ana@example.test
"Código do primeiro cadastro: $LASTEXITCODE"  # esperado: 0
python cadastro.py $db count ana@example.test   # esperado: 1

python cadastro.py $db add ana@example.test
"Código do segundo cadastro: $LASTEXITCODE"    # esperado: 2
python cadastro.py $db count ana@example.test  # esperado: 1
```

Preserve a saída real em arquivos separados dentro da história, por exemplo `evidence/US1-ai-cli.txt` e `evidence/US1-dev-cli.txt`. Use o [template de execução do produto](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/templates/product-execution-template.json) em dois JSONs, um para `AI` e outro para `DEV`. Preencha `medium: CLI`, revisão, comandos, entradas, cenários, resultado observado e contagem final. Em `artifacts`, aponte para a saída de cada executor por caminho relativo à feature e SHA-256.

Use o [template de aceite](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/templates/acceptance-template.md) em `acceptance/US1.md`. A decisão de homologação começa como `PENDENTE`. Após a execução, o DEV registra sua decisão, identidade, data e fuso, revisão e referência à evidência. Se o resultado foi satisfatório e o DEV aprovou, ele registra `Decisão: ACEITO` no bloco reservado ao DEV. O usuário final e o PO têm decisões próprias para produção, que ficam pendentes neste exercício.

## 6. Confira o gate de aceite

Crie `verification/acceptance.json` a partir do [template de estágio](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/templates/stage-status-template.json) e use os checks da chave `acceptance` de [gate-requirements.json](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/policies/gate-requirements.json). O exemplo abaixo mostra os campos a preencher com os registros reais:

| Campo | Valor |
| --- | --- |
| `schema_version`, `stage`, `revision` | `1`, `acceptance` e o SHA realmente testado |
| `state`, `blockers`, `checks` | Comece com `BLOCKED`. Liste as pendências e mantenha falsos os checks ainda sem comprovação. |
| `evidence` | Entradas com `path`, `sha256` e `kind`. Inclua o JSON do coletor (`test-run`), os dois JSONs de execução (`product-execution`) e a fonte da decisão (`document`). |
| `human_decisions` | Após o aceite real, inclua `kind: story-acceptance`, `decision: APPROVED`, `actor`, `timestamp`, `revision` e `source`. O caminho em `source` deve aparecer em `evidence`. |

Use caminhos relativos à pasta da feature dentro do JSON, por exemplo `acceptance/US1.md`. Para obter o hash de um arquivo no PowerShell:

```powershell
(Get-FileHash "$feature/acceptance/US1.md" -Algorithm SHA256).Hash.ToLowerInvariant()
python "$preset/tools/check_gate.py" --feature $feature --record verification/acceptance.json --stage acceptance --revision $rev --project .
```

Execute primeiro com a decisão pendente. O verificador deve retornar erro. Depois da revisão, das duas execuções observadas e do aceite atribuível, confira todos os checks, limpe os bloqueios resolvidos, registre `READY` e execute novamente. Para demonstrar a detecção de evidência alterada, use uma **cópia** do projeto de laboratório e modifique uma evidência depois de registrar seu hash. O gate deve voltar a falhar. Preserve o original e o histórico real.

## 7. Confira os vínculos no CemgSpec

1. Abra **Projetos → Carregar projeto** e selecione a raiz de `demo-cadastro`, onde estão `.specify/` e `specs/`. Escolha uma pasta externa para os relatórios.
2. Em **Requisitos**, abra **RF-001**. Confira os vínculos que aparecem para spec, plano e tarefas. Se faltar um artefato ou vínculo, confira o identificador literal e o caminho no arquivo de origem.
3. Na **Visão Técnica**, compare os documentos e o estado formal disponível com o resultado do verificador. Na **Visão de Negócio**, localize a história **US1** e confira o registro de validação DEV e as pendências de Usuário Final e PO. Use os selos do painel para conferir o caminho esperado de cada evidência.
4. Exporte um relatório e peça a um colega que encontre o requisito, o teste e o aceite a partir dos caminhos apresentados. O exercício termina quando ele consegue explicar o que foi testado, em qual revisão e quem aceitou a homologação.

O CemgSpec consulta os registros do projeto e grava os relatórios no destino escolhido. O gate verifica a estrutura e a integridade dos arquivos. A execução humana e a qualidade do teste são demonstradas pelos resultados e pelas fontes registrados.

## Referências

- [Adoção e compatibilidade do preset](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/docs/ADOCAO.md)
- [Controles e ativação por projeto](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/docs/CONTROLES.md)
- [Execução reproduzível e aceite](https://github.com/cwgbittencourt/cemg-speckit-preset/blob/main/docs/EXECUCAO.md)
- [Guia das telas do CemgSpec](https://github.com/cwgbittencourt/CemgSpec/blob/main/docs/GUIA_DE_USO_TELAS.md)

