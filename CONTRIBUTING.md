# Contribuir

1. Abra uma issue com objetivo e reprodução mínima; para vulnerabilidades use [SECURITY.md](SECURITY.md).
2. Trabalhe em branch própria e use um ambiente virtual isolado conforme o README.
3. Preserve os IDs do plugin, o escopo de perfis e as confirmações de operações mutáveis. Adicione teste de regressão para correções.
4. Rode os comandos Python e Node do README antes de abrir o PR. Informe sistema, versões, resultados e o que **não** foi testado no Hermes Desktop.

Use dados fictícios e diretórios temporários; nunca inclua `.env`, credenciais, bancos, logs ou caminhos pessoais de produção. Não aplique `constraints.txt` ao ambiente Hermes instalado: é apenas a referência de desenvolvimento/CI. Alterações de dependências precisam repetir os testes em Python 3.12/3.13 e Node 22; a matriz de CI cobre Ubuntu e Windows. JavaScript é ESM sem build e usa React/SDK fornecidos pelo host, portanto não exige `npm install`.
