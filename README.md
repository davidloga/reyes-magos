# 👑 Carta a los Reyes Magos · Familia

App de una sola página para que cada miembro de la familia escriba su carta a los Reyes y todos podáis leer las cartas de los demás, con pullas, chivatazos de carbón y veredicto real.

## 1. Subirla a GitHub Pages (5 min)

1. En github.com: **New repository** → nombre `reyes-magos` → Public → Create.
2. **Add file → Upload files** → arrastra `index.html` (y este README) → Commit.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch `main` / `(root)` → Save.
4. En 1-2 minutos estará en `https://TU-USUARIO.github.io/reyes-magos/`

Sin Firebase ya funciona, pero en **modo prueba**: cada móvil solo ve sus propias cartas.

## 2. Crear la base de datos gratis en Firebase (5 min)

1. Entra en https://console.firebase.google.com → **Crear proyecto** (p. ej. `reyes-familia`). Puedes desactivar Google Analytics.
2. Menú **Compilación → Firestore Database → Crear base de datos** → ubicación `eur3 (Europe)` → *Iniciar en modo de producción*.
3. Pestaña **Reglas** → pega esto y pulsa **Publicar**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{coleccion}/{persona} {
      allow read: if coleccion in ['cartas','votos'];
      allow write: if coleccion in ['cartas','votos']
                   && request.time < timestamp.date(2027, 1, 31)
                   && persona in ['jesus','pili','david','sara','manolo','mari','noah'];
    }
  }
}
```

   (Se puede escribir hasta el 31 de enero de 2027 y solo en las cartas y votos de la familia.)

4. **⚙️ Configuración del proyecto → Tus apps → icono `</>` (Web)** → pon un nombre → Registrar. Te mostrará un bloque `const firebaseConfig = { ... }`.
5. En `index.html`, busca `const FIREBASE_CONFIG = null;` y cámbialo por tu configuración:

```js
const FIREBASE_CONFIG = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
};
```

6. Sube de nuevo `index.html` a GitHub. ¡Listo! Pasa el enlace al grupo de la familia.

> La `apiKey` de Firebase no es secreta: está pensada para ir en la página. Lo que protege los datos son las reglas del paso 3.

## Fotos de cada uno

Crea una carpeta `fotos/` en el repositorio con `jesus.jpg`, `pili.jpg`, `david.jpg`, `sara.jpg`, `manolo.jpg`, `mari.jpg` y `noah.jpg` (cuadradas, unos 300×300 px). Si falta alguna, se muestra su emoji.

## Cosas que trae

- Selector "¿Quién eres?" + **control de seguridad del Palacio Real** con una pregunta absurda (se recuerda en cada móvil).
- **Premios Camello de Oro**: 9 categorías votadas por todos (carbón, porra del haba del roscón, último en levantarse, carta más cara, Pinocho Real…). Los resultados se ven cuando votas, con Salón de la Fama.
- **Excusómetro**: genera excusas para la sección de confesiones.
- Noticias de última hora "desde Oriente" con nombres de la familia.
- Carta con: Rey destinatario, medidor de bondad, confesiones, lista de deseos con "nivel de antojo", carbón para otros con motivo y P.D.
- Buzón con todas las cartas, sello de los Reyes (Aprobado / En revisión / Ni de broma) y bondad "según los Reyes" (la declarada menos chulería, chivatazos y listas demasiado largas; confesar da bonus).
- Ranking oficial de carbón. El carbón pedido para Noah rebota al que lo pide 👶.
- Pullas en cada carta (rápidas o escritas).
- Botón para imprimir la carta y dejarla en los zapatos.
- Cuenta atrás hasta el 6 de enero, nieve y confeti.

## Personalizar

En `index.html`, el bloque `FAMILIA` tiene nombre, emoji y apodo de cada uno. Si cambias los `id`, actualiza también la lista de las reglas de Firestore.
