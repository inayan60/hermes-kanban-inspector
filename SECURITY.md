# Segurança

## Relatar uma vulnerabilidade

Use o [relato privado de vulnerabilidade do GitHub](https://github.com/inayan60/hermes-kanban-inspector/security/advisories/new), em **Security → Advisories → Report a vulnerability**. A disponibilidade do formulário depende da habilitação pelo mantenedor. Se não estiver disponível, abra uma issue **somente solicitando um canal privado**, sem descrever a falha publicamente.

Inclua versão do plugin e do Hermes, sistema operacional, impacto e reprodução mínima com dados fictícios. Não envie credenciais, bancos de sessões, logs integrais ou exportações de produção. Não há prazo de resposta ou SLA garantido; correções são priorizadas na versão mais recente.

## Limites de confiança

O plugin roda com as permissões do backend Hermes: habilite apenas código confiável e não exponha a API fora dos controles de autenticação do host. Os testes offline não equivalem a auditoria de segurança nem a validação de integração Desktop.

A sanitização de logs e artefatos é heurística e pode deixar dados sensíveis. A recuperação opcional pode encerrar um subprocesso Git e fazer a run falhar; exige prévia e confirmação explícita.
