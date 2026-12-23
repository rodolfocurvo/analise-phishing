# Caso 02 — Aviso de encomenda retida (falso Correios)

## Resumo
E-mail se passando pelos Correios, alegando encomenda retida na alfândega e cobrando taxa de importação via link encurtado.

## Indicadores encontrados
- **Remetente:** `aviso@correios-entregas-rastreio.com` — domínio com traços, não é o oficial (`correios.com.br`)
- **Conteúdo:** urgência artificial ("ação necessária em 24h", "será devolvido"), sensação de desespero para forçar clique sem pensar
- **Link:** encurtador (`bit.ly/...`) direto no corpo do e-mail, escondendo o destino real do pagamento
- **Saudação genérica:** "Prezado cliente", sem nome — disparo em massa
- **Cobrança inesperada:** taxa de importação cobrada por e-mail, fora do canal oficial de rastreio

## Veredito
**Phishing confirmado** — fraude financeira (pagamento de taxa falsa / coleta de dados de cartão).

## Ação recomendada
Não clicar nem pagar; verificar encomendas só pelo site/app oficial dos Correios digitando o endereço manualmente; reportar como phishing e bloquear o domínio remetente.
