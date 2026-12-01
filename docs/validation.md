# Validação e referências

Consulta e execução: **2026-12-01**. Alvo de integração: **Hermes v0.22.7** (tag consultada via API GitHub, commit `b200f5bc60e31588ba2cb60e288029c4a54ba5fa`).

## Evidência local

- Windows 11, Python **3.12.15** e **3.13.6**, Node **v22.23.5**.
- Ambientes virtuais e dados temporários fora dos repositórios, em scratch isolado; nenhuma configuração ou instalação Hermes real foi alterada.
- Instalação de `requirements-dev.txt` em venvs isolados com `uv pip install --python <python-do-venv> -r requirements-dev.txt`.
- `python -m unittest discover -s tests -v`: **Ran 8 tests — OK**, em cada versão Python.
- `node tests/check_desktop.mjs`: **PASS: Desktop ESM parser, registry and six audit views**.
- `uv pip check --python <python-do-venv>`: **All installed packages are compatible**.
- Workflows: **actionlint 1.7.12**, sem diagnósticos (`-shellcheck=`, sem lint de scripts shell); `git diff --check`, sem erros.

Baseline de dependências diretas em `constraints.txt`: FastAPI **0.165.0**, Pydantic **2.14.4** e Starlette **1.10.0**. Não há lock transitivo: os pins são baseline de desenvolvimento, não garantia de reprodução byte a byte. `plugin.yaml` declara requisitos de runtime com limites superiores, admitidos pelo PM nativo mediante consentimento; `requirements.txt` espelha esses requisitos para testes isolados. O baseline não valida todas as versões permitidas pelos intervalos nem foi aplicado ao ambiente compartilhado do Hermes.

## Integração contínua

A [CI do repositório](https://github.com/inayan60/hermes-kanban-inspector/actions/workflows/test.yml) executa quatro jobs Ubuntu/Windows × Python 3.12/3.13. O check agregador **CI** falha se a matriz falhar ou for cancelada. Confira a execução vinculada ao commit que pretende usar; um resultado verde não comprova integração com o aplicativo real.

## O que falta validar na integração

- Instalação/atualização com consentimento de dependências, habilitação Agent por perfil e Desktop no Hermes 0.22.7 real.
- Renderização Electron, comunicação REST pelo host e comportamento de atualização da cópia Desktop. Os testes Node usam mocks, não o aplicativo.
- Integrações e operações mutáveis em ambiente descartável, com backup e confirmação explícita. Nenhum teste local autoriza operações em produção.

## Fontes oficiais

- [Hermes: documentação atual](https://hermes-agent.nousresearch.com/docs/) — referência viva; para o contrato da versão-alvo foram consultados os arquivos fixados abaixo.
- [CLI e seleção antecipada de `-p`/`--profile`, v0.22.7](https://github.com/NousResearch/hermes-agent/blob/v0.22.7/hermes_cli/main.py).
- [Instalação, habilitação e consentimento de dependências](https://github.com/NousResearch/hermes-agent/blob/v0.22.7/website/docs/user-guide/features/plugins.md).
- [Manifesto `python_dependencies` e preparação via PM](https://github.com/NousResearch/hermes-agent/blob/v0.22.7/website/docs/developer-guide/plugins/index.md#python-dependencies).
- [Desktop Plugin SDK, v0.22.7](https://github.com/NousResearch/hermes-agent/blob/v0.22.7/website/docs/developer-guide/desktop-plugin-sdk.md) — pacote unificado, cópia app-level, Rescan e switches independentes.
- [Dependências do host, v0.22.7](https://github.com/NousResearch/hermes-agent/blob/v0.22.7/pyproject.toml) — contexto do host, não um lock usado por esta suíte.
- [Relatos privados de vulnerabilidades no GitHub](https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/configuring-private-vulnerability-reporting-for-a-repository).

Actions estáveis consultadas por `releases/latest` e resolvidas em `git/ref/tags/<versão>` na API GitHub; workflows usam o SHA completo:

| Action | Versão | SHA |
| --- | --- | --- |
| [checkout](https://github.com/actions/checkout/releases/tag/v7.0.1) | v7.0.1 | `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| [setup-python](https://github.com/actions/setup-python/releases/tag/v7.1.0) | v7.1.0 | `6d4fd22b20465ccc0f7354476588e8df7c9ca0e0` |
| [setup-node](https://github.com/actions/setup-node/releases/tag/v7.1.0) | v7.1.0 | `949feb2413d6458794dcd2491c4babbbce0c15c1` |

Dependabot verifica semanalmente Actions (máximo 2 PRs) e pip (máximo 3 PRs). Atualizações ainda precisam passar pelos testes; não há merge automático configurado aqui.
