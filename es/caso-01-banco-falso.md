# Caso 01 — Correo de "banco" pidiendo actualización de datos

## Resumen
Correo que se hace pasar por un banco, con amenaza de bloqueo de cuenta y botón para "actualizar datos".

## Indicadores encontrados
- **Remitente:** dominio parecido al oficial, con letra cambiada (typosquatting)
- **Autenticación:** SPF falló; DMARC sin alineación
- **Enlace del botón:** apunta a un dominio distinto del texto mostrado
- **Contenido:** urgencia ("bloqueo en 24 h"), pedido de datos sensibles
- **Adjunto:** ninguno

## Veredicto
**Phishing confirmado** — recolección de credenciales (credential harvesting).

## Acción recomendada
No hacer clic, reportar como phishing, bloquear remitente/dominio en el gateway de correo y alertar a los usuarios sobre la campaña.
