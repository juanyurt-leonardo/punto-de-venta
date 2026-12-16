# Punto de Venta Web

Caja simple para el navegador: carga de productos desde CSV o Excel, lectura de código de barras (USB o cámara), cobro en efectivo, tarjeta o transferencia, y cálculo de vuelto.

## Archivos
- `index.html`: la aplicación completa (un solo archivo).
- `productos_ejemplo.csv`: lista de productos de prueba para cargar desde la app.

## Publicar en GitHub Pages
1. Cree un repositorio nuevo en GitHub (por ejemplo `punto-de-venta`).
2. Suba `index.html`, `productos_ejemplo.csv` y `README.md`.
3. Vaya a **Settings → Pages**, en *Source* elija **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarde.
4. En uno o dos minutos la app queda en `https://SU-USUARIO.github.io/punto-de-venta/`.

## Uso de prueba
- Abra la app y toque **Cargar Excel / CSV**, luego elija `productos_ejemplo.csv`.
- Escriba un código (por ejemplo `7790001`) en el campo de escaneo y presione Enter.
- Pruebe cada método de pago. En efectivo, pruebe con montos mayores al total para ver el vuelto.

## Dónde se guardan los datos
Todo se guarda en el **localStorage del navegador**, dentro de la computadora o celular donde se usa la app. No se envía a GitHub ni a ningún servidor.
- `pdv_products`: lista de productos cargados.
- `pdv_sales`: historial de ventas (fecha, productos, total, método de pago, monto recibido y vuelto).

Los datos son independientes por navegador y por dirección web: lo que se vende en Chrome no aparece en Edge, y en modo incógnito se borra al cerrar la ventana. Para revisarlos: F12 → pestaña **Application** (o **Aplicación**) → **Local Storage** → la dirección de la app.

Si borra los datos del sitio en el navegador, se pierden las ventas. Para uso real conviene agregar una copia de respaldo o una base de datos en un servidor.
