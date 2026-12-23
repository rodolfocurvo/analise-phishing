# Caso 03 — E-mail legítimo de fatura (banco digital)

## Resumo
Aviso de fechamento de fatura direcionando o cliente ao aplicativo oficial, sem links de pagamento.

## Sinais de legitimidade
- **Remetente:** domínio oficial do banco, sem traços nem letras trocadas
- **Personalização:** chama o cliente pelo nome corretamente e informa vencimento
- **Sem link de ação:** manda resolver tudo dentro do aplicativo oficial
- **Alerta antifraude:** avisa que nunca pede senha, código ou pagamento por e-mail
- **Canal oficial:** orienta ligar para o número atrás do cartão em caso de dúvida
- **Sem urgência artificial:** nenhuma ameaça ou prazo de horas

## Veredito
**Legítimo** — nenhum indicador de phishing. Em ambiente corporativo, confirmar também SPF/DKIM/DMARC nos cabeçalhos antes de liberar.

## Lição
Analista SOC não bloqueia tudo: reconhecer o legítimo evita falso positivo e mantém a operação funcionando.
