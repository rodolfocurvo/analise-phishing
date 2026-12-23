# Caso 01 — E-mail de "banco" pedindo atualização cadastral

## Resumo
E-mail se passando por banco, com ameaça de bloqueio de conta e botão para "atualizar cadastro".

## Indicadores encontrados
- **Remetente:** domínio parecido com o oficial, com troca de letra (typosquatting)
- **Autenticação:** SPF falhou; DMARC sem alinhamento
- **Link do botão:** aponta para domínio diferente do texto exibido
- **Conteúdo:** urgência ("bloqueio em 24h"), pedido de dados sensíveis
- **Anexo:** nenhum

## Veredito
**Phishing confirmado** — coleta de credenciais (credential harvesting).

## Ação recomendada
Não clicar, reportar como phishing, bloquear remetente/domínio no gateway de e-mail e alertar usuários sobre a campanha.
