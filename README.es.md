[Português](README.md) · [English](README.en.md) · **Español**

# Laboratorio de Análisis de Phishing

Proyecto de portafolio en ciberseguridad: análisis estructurado de correos sospechosos, identificando indicadores de phishing y documentando la investigación como lo haría un analista SOC N1.

## Objetivo
Desarrollar y demostrar la habilidad de triaje de correos sospechosos: remitente, dominio, enlaces, adjuntos, encabezados y técnicas de ingeniería social.

## Metodología de análisis
1. **Remitente:** ¿el dominio coincide con la empresa que dice ser? ¿Hay letras cambiadas (ej.: `banc0-seguro.com`)?
2. **Autenticación:** ¿SPF, DKIM y DMARC pasaron o fallaron en los encabezados?
3. **Enlaces:** ¿la dirección real (hover) es la misma del texto mostrado? ¿Usa acortador o dominio recién creado?
4. **Contenido:** ¿urgencia, amenaza, pedido de contraseña/código, errores de ortografía?
5. **Adjuntos:** ¿extensión peligrosa (.exe, .scr, .zip con ejecutable, macro en Office)?
6. **Veredicto y acción:** legítimo, sospechoso o phishing confirmado — y qué hacer (bloquear remitente, reportar, alertar a los usuarios).

## Casos analizados
| Caso | Tipo | Veredicto | Indicadores principales |
|------|------|-----------|-------------------------|
| [01](es/caso-01-banco-falso.md) | Correo de "banco" pidiendo actualización de datos | Phishing | Dominio parecido, urgencia, enlace divergente |
| [02](es/caso-02-paquete-retenido.md) | Aviso de entrega de paquete | Phishing | Acortador, pedido de pago de tasa |
| [03](es/caso-03-correo-legitimo.md) | Newsletter legítima | Legítimo | SPF/DKIM/DMARC aprobados, dominio oficial |

> Los casos usan ejemplos sintéticos/anonimizados, sin datos personales reales.

## Herramientas de apoyo
VirusTotal · urlscan.io · MXToolbox (SPF/DKIM/DMARC) · WHOIS

## Autor
Rodolfo Curvo — transición a Ciberseguridad / SOC N1 · Ciberseguridad (Unicesumar, en curso)
