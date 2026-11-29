# Control de Cobros — GestorPro (Paquete Actualizado)

Desarrollado por **Joelbi José Salazar Vargas**.

## Planes y Reglas de GestorPro Integrados
- **1 mes gratis de prueba** por negocio desde su fecha de ingreso (30 días), con todas las funciones y sincronización en la nube habilitadas.
- **Plan 1 — Individual ($6/mes):** 1 usuario (Solo Dueño).
- **Plan 2 — Negocio ($10/mes):** Dueño + hasta 2 Empleados.
- **Plan 3 — Empresa ($23/mes):** Dueños/Socios (hasta 3) + Encargado (1) + hasta 5 Empleados.
- **Empleados extra:** **+$2/mes** por cada empleado adicional sincronizado.
- **Cobro mensual:** Calculado en USD y convertido a moneda local según la tasa BCV, con bloqueo automático por vencimiento o inhabilitación manual (`stores/{storeId}` y `lock_schedules/{storeId}` en Firebase `gestor-pro-venezuela`).
- **Pago Móvil oficial:** Banco `0102` • Teléfono `04121988110` • C.I./RIF `30022433`.

## Archivos Incluidos
- `index.html`: Aplicación PWA completa de Control de Cobros conectada al proyecto Firebase `gestor-pro-venezuela` y con respaldo local offline.
- `manifest.json`: Configuración PWA (`./index.html`, `./icono-192.png`, `./icono-512.png`).
- `styles.css`: Estilos encapsulados con `@layer base`.
- `sw.js`: Service Worker para funcionamiento offline y caché.
- `README.md`: Documentación del paquete.

*(Conserva `./icono-192.png` y `./icono-512.png` en la raíz del repositorio).*
