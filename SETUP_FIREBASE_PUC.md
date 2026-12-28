# Configuración de Firebase para Rumbo-PUC

Esta guía documenta la configuración del proyecto Firebase independiente de **Rumbo-PUC** (Pontificia Universidad Católica de Chile), cómo activar **Authentication** y **Cloud Firestore**, dónde actualizar `firebaseConfig` si clonas el repositorio en otro proyecto y cómo publicar las reglas de seguridad (`firestore.rules`).

---

## Estado actual del proyecto ya aprovisionado

- **Proyecto Firebase:** `rumbo-puc` (*Rumbo-PUC*)
- **App Web registrada:** `Rumbo-PUC Web` (credenciales ya conectadas en [`index.html`](index.html))
- **Base de datos Cloud Firestore:** `(default)` en región `southamerica-east1` (Modo Nativo / Standard)
- **Authentication:** Proveedor **Correo electrónico/contraseña** (*Email/Password*) habilitado
- **Reglas de seguridad:** [`firestore.rules`](firestore.rules) publicadas

> **Nota sobre dominios autorizados:** Si publicas Rumbo-PUC en GitHub Pages (`kidwok06.github.io`) o en un dominio propio, asegúrate de agregarlo en **Firebase Console → Authentication → Settings → Authorized domains** (solo el hostname, sin `https://` ni barra final; `localhost` y `rumbo-puc.firebaseapp.com` vienen autorizados por defecto).

---

## 1. Crear un proyecto nuevo en Firebase Console (si deseas replicarlo)

1. Ingresa a [Firebase Console](https://console.firebase.google.com/) con tu cuenta de Google.
2. Haz clic en **Agregar proyecto** (*Add project*).
3. Asigna un nombre al proyecto, por ejemplo: **`rumbo-puc`** (o un ID único disponible).
4. (Opcional) Activa o desactiva Google Analytics según prefieras y haz clic en **Crear proyecto**.

---

## 2. Registrar la aplicación Web y obtener `firebaseConfig`

1. Dentro de tu proyecto en Firebase Console, abre **Configuración del proyecto** (ícono de engranaje ⚙️ → *Project settings*).
2. En la sección **Tus apps**, haz clic en el ícono **Web (`</>`)**.
3. Dale un apodo, por ejemplo `Rumbo-PUC Web`, y haz clic en **Registrar app**.
4. Copia el objeto `firebaseConfig` que entrega Firebase (o descárgalo por CLI con `npx -y firebase-tools@latest apps:sdkconfig WEB --project <TU_PROJECT_ID>`).

---

## 3. Pegar `firebaseConfig` en `index.html`

1. Abre [`index.html`](index.html) y busca el bloque `const firebaseConfig = { ... };`.
2. Reemplaza los valores por los de tu proyecto Firebase:

```js
const firebaseConfig = {
  apiKey: "TU_API_KEY_PUC",
  authDomain: "TU_PROJECT_ID_PUC.firebaseapp.com",
  projectId: "TU_PROJECT_ID_PUC",
  storageBucket: "TU_PROJECT_ID_PUC.firebasestorage.app",
  messagingSenderId: "TU_SENDER_ID_PUC",
  appId: "TU_APP_ID_PUC"
};
```

> **Modo local sin cuenta:** Si alguna vez dejas placeholders que comiencen con `TU_`, Rumbo-PUC detectará automáticamente que Firebase no está conectado y funcionará en **modo local (sin cuenta)** sin errores de red.

---

## 4. Activar Firebase Authentication (Correo / Contraseña)

1. En Firebase Console, ve a **Compilación → Authentication** y haz clic en **Comenzar**.
2. En la pestaña **Sign-in method**, selecciona **Correo electrónico/contraseña** (*Email/Password*).
3. Activa la primera opción (**Correo electrónico/contraseña**) y guarda los cambios.
4. En **Authentication → Settings → Authorized domains**, agrega el dominio donde hospedarás Rumbo-PUC (por ejemplo, `kidwok06.github.io` o tu dominio personalizado).

También puedes desplegar la configuración declarada en `firebase.json` mediante CLI:

```bash
npx -y firebase-tools@latest deploy --only auth --project rumbo-puc
```

---

## 5. Crear la base de datos Cloud Firestore

1. En Firebase Console, ve a **Compilación → Firestore Database** y haz clic en **Crear base de datos**.
2. Elige la ubicación más cercana (por ejemplo, `southamerica-east1` — São Paulo).
3. Selecciona **Iniciar en modo de producción** y haz clic en **Crear**.

Las colecciones que utiliza Rumbo-PUC se crean automáticamente al usar la aplicación:
- `/catalog/{courseId}`: catálogo global base de asignaturas PUC (lectura pública, escritura solo admin verificado).
- `/catalogSemesters/{semesterId}`: catálogo versionado por periodo (`2026-2`, `2027-TAV`, `2027-1`, etc.; lectura pública, escritura solo admin verificado).
- `/consultations/{consultationId}`: directorio de horarios de consulta por campus UC (`San Joaquín`, `Casa Central`, `Lo Contador`, `Oriente`, `Villarrica`; lectura pública, escritura solo admin verificado).
- `/users/{userId}`: bóveda privada cifrada E2E (AES-GCM-256) por usuario (acceso estricto solo al propietario `request.auth.uid == userId`).

---

## 6. Publicar `firestore.rules`

### Opción A — Con Firebase CLI (recomendado)
```bash
npx -y firebase-tools@latest login
npx -y firebase-tools@latest use rumbo-puc
npx -y firebase-tools@latest deploy --only firestore:rules
```

### Opción B — Directamente desde Firebase Console
1. En Firebase Console, abre **Firestore Database → Reglas** (*Rules*).
2. Copia el contenido completo de [`firestore.rules`](firestore.rules) y pégalo en el editor reemplazando las reglas por defecto.
3. Haz clic en **Publicar** (*Publish*).

---

## 7. Sistema multi-administrador extensible

Para autorizar a un nuevo administrador, su correo debe estar registrado en **ambos** archivos y verificado (`email_verified == true`) en Firebase Auth:

1. **En `index.html`** (busca `const ADMIN_EMAILS`):
   ```js
   const ADMIN_EMAILS = [
     "jorqueragaspar58@gmail.com",
     "otro.admin@ejemplo.com" // Descomentar y reemplazar para añadir otro administrador
   ];
   ```
2. **En `firestore.rules`** (busca `function isAdmin()`):
   ```cel
   function isAdmin() {
     return request.auth != null
       && request.auth.token.email_verified == true
       && request.auth.token.email in [
         'jorqueragaspar58@gmail.com',
         'otro.admin@ejemplo.com'
       ];
   }
   ```
3. **Publica nuevamente las reglas:** `npx -y firebase-tools@latest deploy --only firestore:rules`.
4. **Verifica el correo del administrador:** al iniciar sesión por primera vez en Rumbo-PUC con una cuenta admin, abre **⚙️ Administrador** y haz clic en **Reenviar verificación** si aparece el aviso de correo no verificado; abre el enlace recibido y vuelve a iniciar sesión.

---

## 8. Verificación rápida post-configuración

1. Abre `index.html` desde `https://kidwok06.github.io/rumbo-puc/` o `http://localhost` para habilitar Web Crypto (AES-GCM-256).
2. Registra una cuenta admin (con un correo en `ADMIN_EMAILS`) y verifica el correo electrónico.
3. Abre **⚙️ Administrador**, crea un ramo de prueba (por ejemplo `MAT1610` con Interrogaciones I1–I3 y Controles/Tareas) o importa un programa PUC en PDF y confirma que aparece en Firestore bajo `/catalogSemesters/{periodo}` y `/catalog`.
4. Inicia sesión con una cuenta de estudiante normal y confirma que puede leer el catálogo, guardar sus notas cifradas en `/users/{uid}` y que el botón de Administrador permanece oculto.
