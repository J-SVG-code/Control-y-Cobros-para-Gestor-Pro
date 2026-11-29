# Control de Cobros — GestorPro (Acceso Administrador Exclusivo)

Desarrollado por **Joelbi José Salazar Vargas**.

## Cambios aplicados
1. **Inicio de sesión exclusivo con Firebase Auth (`signInWithEmailAndPassword`):**
   - Solo permite el acceso al correo **`joelvysalazar@gmail.com`** con tu contraseña guardada en Firebase Authentication.
   - Si intentan entrar con otro correo o sin iniciar sesión, el panel permanece oculto y cierra la sesión automáticamente.
2. **Lectura y normalización de cuentas desde Firebase:**
   - Al iniciar sesión, lee `stores` (y `negocios` por compatibilidad) normalizando campos como `nombre`, `storeName`, `planId`, `plan`, `extraEmployees`, `paidUntil`, `lockDateMs` y `trialEndsAt`.
   - Si ocurre un error de permisos en Firestore, muestra un aviso claro en pantalla en lugar de fallar en silencio.
3. **Actualización de Service Worker (`control-cobros-facil-v3`):**
   - Limpia la caché anterior (`v2`) al abrir la app.
4. **Archivo `firestore.rules` incluido:**
   - Reglas listas para pegar en Firebase Console -> Firestore Database -> Reglas, otorgando control total a `joelvysalazar@gmail.com`.
