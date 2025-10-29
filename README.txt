FVT - PreRegistro (Realtime DB + Firebase Auth)
===============================================

Archivos incluidos:
- index.html      -> Login público (botón Registrarme)
- registro.html   -> Registro público (genera QR y descarga imagen)
- admin.html      -> Panel administrador (requiere login y rol admin)
- css/, js/       -> Código fuente (editar firebase-config.js)
- README.txt      -> Este documento

PASOS RÁPIDOS para configurar Firebase y desplegar (GUÍA paso a paso)
----------------------------------------------------------------------
1) Crear proyecto en Firebase
   - Ve a https://console.firebase.google.com/ y crea un nuevo proyecto.
   - Ponle un nombre (ej. FVT-Entrega) y sigue los pasos.

2) Habilitar Authentication (Email/Password)
   - En la consola > Authentication > Métodos de inicio de sesión > habilita 'Correo/Contraseña'.
   - Opcional: crea manualmente el usuario administrador con correo: administrador10@gmail.com y contraseña: 1234administrador10
     (O deja que el sitio lo cree la primera vez que ingreses con esos datos).

3) Habilitar Realtime Database
   - Consola > Realtime Database > Crear base de datos.
   - Comienza en modo de pruebas si estás probando, luego cambia reglas a producción.
   - URL que vas a necesitar: algo así como https://your-project-id-default-rtdb.firebaseio.com

4) Reglas recomendadas (production)
   - Ve a Realtime Database > Reglas y coloca:
     {
  "rules": {
    "registros": {
      ".read": "auth != null && root.child('roles').child(auth.uid).val() === 'admin'",
      ".write": "true"
    },
    "roles": {
      ".read": "auth != null && root.child('roles').child(auth.uid).val() === 'admin'",
      ".write": "auth != null && root.child('roles').child(auth.uid).val() === 'admin'"
    }
  }
}

   - Nota: Estas reglas permiten que solo admins lean la lista. Ajusta según necesites.

5) Copiar SDK config
   - Consola > Project Settings > Tus apps > Web app > registrar app (si no existe) y copia el objeto firebaseConfig.
   - Pega ese objeto en el archivo: js/firebase-config.js (reemplaza el placeholder).

6) (Opcional) Crear el admin manualmente
   - Ve a Authentication > Users > Añadir usuario y crea: administrador10@gmail.com / 1234administrador10
   - Obtén su UID y en la sección Database > Realtime Database > añade manualmente en la raíz:
     roles/{UID} = "admin"
   - Ejemplo: roles: { "UID_DEL_ADMIN": "admin" }

7) Probar localmente
   - Sube la carpeta a Netlify (arrastrando la carpeta o conectando un repo).
   - Abre la página principal y prueba Registro. Luego inicia sesión con el admin y entra al panel.

8) Seguridad final
   - Cambia las reglas de Realtime Database para producción (solo admins pueden leer).
   - Considera añadir Cloud Functions si quieres lógica server-side adicional.

¿Problemas? Te guío paso a paso para pegar firebaseConfig, crear el admin y asegurar las reglas.

