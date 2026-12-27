[🇧🇷 Português](README.md) · [🇺🇸 English](README.en.md) · [🇪🇸 Español](README.es.md)

# Laboratório de Análise de Phishing

Projeto de portfólio em cibersegurança: análise estruturada de e-mails suspeitos, identificando indicadores de phishing e documentando a investigação como um analista SOC N1 faria.

## Objetivo
Desenvolver e demonstrar a habilidade de triagem de e-mails suspeitos: remetente, domínio, links, anexos, cabeçalhos e técnicas de engenharia social.

## Metodologia de análise
1. **Remetente:** o domínio confere com a empresa que diz ser? Há troca de letras (ex.: `banc0-seguro.com`)?
2. **Autenticação:** SPF, DKIM e DMARC passaram ou falharam nos cabeçalhos?
3. **Links:** o endereço real (hover) é o mesmo do texto exibido? Usa encurtador ou domínio recém-criado?
4. **Conteúdo:** urgência, ameaça, pedido de senha/código, erros de português?
5. **Anexos:** extensão perigosa (.exe, .scr, .zip com executável, macro em Office)?
6. **Veredito e ação:** legítimo, suspeito ou phishing confirmado — e o que fazer (bloquear remetente, reportar, alertar usuários).

## Casos analisados
| Caso | Tipo | Veredito | Indicadores principais |
|------|------|----------|------------------------|
| 01 | E-mail de "banco" pedindo atualização cadastral | Phishing | Domínio parecido, urgência, link divergente |
| 02 | Aviso de entrega de encomenda | Phishing | Encurtador, pedido de pagamento de taxa |
| 03 | Newsletter legítima | Legítimo | SPF/DKIM/DMARC aprovados, domínio oficial |

> Os casos usam exemplos sintéticos/anonimizados, sem dados pessoais reais.

## Ferramentas de apoio
VirusTotal · urlscan.io · MXToolbox (SPF/DKIM/DMARC) · WHOIS

## Autor
Rodolfo Curvo — transição para Cibersegurança / SOC N1 · Segurança Cibernética (Unicesumar, em andamento)
