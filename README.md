# Dashboard · Devoluciones CDI

Panel visual del estado de las solicitudes de devolución de Círculo de Importadores.

- **Estados:** ✎ Pendiente de firma → $ Por pagar (firmada) → ✓ Pagada, más ⚠ Atrasadas.
- **Tarjetas:** cantidad y valor por estado; se puede hacer clic en ellas para filtrar.
- **Gráficos:** solicitudes por mes y solicitudes abiertas por solicitante.
- **Tabla:** cada solicitud con los días que lleva en su estado, quién aprobó, observaciones y los enlaces a los soportes en Drive.
- **Filtros:** por proyecto, solicitante, mes y búsqueda libre.
- Se actualiza sola cada 5 minutos.

## Cómo funciona

Este repositorio **no tiene datos**: es solo la página (`index.html`).
Al abrirse, la página pide los datos a un Apps Script de solo lectura,
"Devoluciones CDI · API Dashboard", que pertenece a la cuenta de contabilidad.
Ese script lee el Sheet de devoluciones y **solo responde si recibe la clave de acceso**.

No se envían cédulas, cuentas bancarias, correos ni teléfonos: solo los datos que muestra el panel.

## Acceso

- El enlace de acceso llega al correo de contabilidad cuando se ejecuta `crearClave()` en el Apps Script de la API.
- Ese enlace se abre una vez en cada computador o celular, y el navegador guarda el acceso.
- **Quitar el acceso a todos:** ejecutar de nuevo `crearClave()`. El enlace anterior deja de funcionar y llega uno nuevo.
- **Ver la página con datos de ejemplo:** agregar `?demo` al final de la URL.

## Configuración

Está en el bloque `CONFIG` al inicio del `<script>` de `index.html`:

| Clave | Qué es |
|---|---|
| `API_URL` | URL `/exec` del Apps Script de la API |
| `DIAS_ALERTA_FIRMA` | días sin firma para marcarla como atrasada (2) |
| `DIAS_ALERTA_PAGO` | días firmada sin pagar para marcarla como atrasada (3) |
| `REFRESCO_MIN` | cada cuántos minutos se actualiza (5) |
