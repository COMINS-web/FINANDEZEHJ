# Proteger los datos en Firebase

La app ya trae el botón **🔑 Iniciar sesión** (Google). Para que *solo tú y tu asistente* puedan leer o modificar las finanzas, hay que hacer 3 cosas en la consola de Firebase (proyecto `finanzas-ehj`).

> ⚠️ **Orden importante:** primero sube el nuevo `index.html` e inicia sesión con Google en cada dispositivo. Publica las reglas (paso 3) **al final**; si las publicas antes, la app dejará de sincronizar hasta que inicies sesión.

## 1. Activar el login con Google
Firebase Console → **Authentication** → **Sign-in method** → **Google** → *Habilitar* → Guardar.

## 2. Autorizar el dominio de la app
Authentication → **Settings** → **Authorized domains** → *Add domain* → `comins-web.github.io`

## 3. Reglas de Firestore
Firestore Database → **Rules** → reemplaza todo por lo siguiente, cambia los dos correos por los reales y pulsa **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /usuarios/ehj-director {
      allow read, write: if request.auth != null
        && request.auth.token.email_verified == true
        && request.auth.token.email in [
             'TU_CORREO@gmail.com',
             'CORREO_DE_TU_ASISTENTE@gmail.com'
           ];
    }
    // Todo lo demás, cerrado
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

No escribas los correos reales en este archivo: el repositorio es público.

## Cómo comprobarlo
- Abre la app en una ventana de incógnito **sin** iniciar sesión: el botón debe decir *"🔑 Inicia sesión para sincronizar"* y no deben cargarse datos de la nube.
- Inicia sesión con tu cuenta: los datos aparecen y el indicador dice *🟢 Conectado a la nube*.
- Con una cuenta que no está en la lista, la nube debe rechazar el acceso.
