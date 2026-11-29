# Control de Cobros — Gestor Pro (Actualizado y Corregido)

Desarrollado por **Joelbi José Salazar Vargas**.

## Correcciones aplicadas
1. **Validación de administrador con UID exacto (`RhijOZhr1MSJYgNu73YxjiAZffL2`) y respaldo por correo (`joelvysalazar@gmail.com`)** tanto en `firestore.rules` como en `index.html`.
2. **Escucha en tiempo real (`onSnapshot`)** en `stores`, `negocios`, `users` y `subscription_requests` para que los registros ya existentes y los nuevos aparezcan automáticamente sin depender solo de tocar `Sync`.
3. **Pestaña `Usuarios`** para visualizar las cuentas registradas en `users` y cargarlas rápidamente al formulario de activación.
4. **Caché actualizada (`control-cobros-facil-v4`)** en `sw.js`.
