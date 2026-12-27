# Caso 03 — Correo legítimo de factura (banco digital)

## Resumen
Aviso de cierre de factura que dirige al cliente a la aplicación oficial, sin enlaces de pago.

## Señales de legitimidad
- **Remitente:** dominio oficial del banco, sin guiones ni letras cambiadas
- **Personalización:** llama al cliente por su nombre correctamente e informa el vencimiento
- **Sin enlace de acción:** indica resolver todo dentro de la aplicación oficial
- **Alerta antifraude:** avisa que nunca pide contraseña, código o pago por correo
- **Canal oficial:** orienta a llamar al número al dorso de la tarjeta en caso de duda
- **Sin urgencia artificial:** ninguna amenaza ni plazo de horas

## Veredicto
**Legítimo** — ningún indicador de phishing. En un entorno corporativo, confirmar también SPF/DKIM/DMARC en los encabezados antes de liberarlo.

## Lección
Un analista SOC no bloquea todo: reconocer lo legítimo evita falsos positivos y mantiene la operación funcionando.
