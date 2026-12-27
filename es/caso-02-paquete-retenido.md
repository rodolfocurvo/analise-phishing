# Caso 02 — Aviso de paquete retenido (falso Correios)

## Resumen
Correo que se hace pasar por Correios, alegando un paquete retenido en aduana y cobrando una tasa de importación mediante un enlace acortado.

## Indicadores encontrados
- **Remitente:** `aviso@correios-entregas-rastreio.com` — dominio con guiones, no es el oficial (`correios.com.br`)
- **Contenido:** urgencia artificial ("acción necesaria en 24 h", "será devuelto"), sensación de desesperación para forzar el clic sin pensar
- **Enlace:** acortador (`bit.ly/...`) directo en el cuerpo del correo, ocultando el destino real del pago
- **Saludo genérico:** "Estimado cliente", sin nombre — envío masivo
- **Cobro inesperado:** tasa de importación cobrada por correo, fuera del canal oficial de seguimiento

## Veredicto
**Phishing confirmado** — fraude financiera (pago de tasa falsa / recolección de datos de tarjeta).

## Acción recomendada
No hacer clic ni pagar; verificar paquetes solo en el sitio/app oficial de Correios escribiendo la dirección manualmente; reportar como phishing y bloquear el dominio remitente.
