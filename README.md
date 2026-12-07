# 👑 Carta a los Reyes Magos · Familia

App para que cada miembro de la familia escriba su carta a los Reyes, todos podáis leer las de los demás y votéis los Premios Camello de Oro.

**Web:** https://davidloga.github.io/reyes-magos/

## Cómo se usa

1. Cada uno toca su foto y pasa el **control de seguridad del Palacio Real** (cualquier respuesta vale).
2. En el inicio hay tres botones:
   - **✍️ Mi carta**: 4 pasos. Cómo me he portado, lista de deseos (qué y dónde se compra: tienda o enlace), chivatazos de carbón y confesiones. Se puede ver cómo queda, mandar al WhatsApp, imprimir o borrar.
   - **📮 Cartas de todos**: las cartas de la familia, el ranking de carbón y las pullas.
   - **🏆 Votaciones**: 9 categorías. Los resultados se ven al votar.
3. **La gala**: cuando estéis juntos, David entra con su perfil, va a Votaciones y pulsa **🎬 Abrir la gala**. Se cierran las votaciones para todos y se van abriendo los sobres uno a uno. Al final se puede mandar el palmarés al grupo. Si se abre sin querer, David puede reabrir las votaciones desde el palmarés.
   - Para ensayar la gala sin cerrar nada: `https://davidloga.github.io/reyes-magos/?gala=1`

Detalles: el carbón pedido para Noah rebota a quien lo pide 👶. Cualquiera con el enlace puede entrar con cualquier perfil, así que no lo publiques fuera de la familia.

## Datos (Firebase)

Las cartas y los votos se guardan en Firestore, en el proyecto `reyes-familia-17770` (colecciones `cartas` y `votos`). Reglas publicadas:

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

Desde el 31 de enero de 2027 ya no se puede escribir (se sigue pudiendo leer). Para el año que viene, cambia esa fecha en la pestaña **Reglas** de Firestore y borra las colecciones para empezar de cero.

## Fotos

En `fotos/` hay dos imágenes por persona: `<id>.webp` (pegatina entera) y `<id>-cara.webp` (cara en redondo). Si falta alguna, se muestra un emoji.

## Personalizar

En `index.html`:
- `FAMILIA`: nombres, emojis e ids.
- `PREMIOS`: categorías de las votaciones.
- `PREGUNTAS`: preguntas del control de seguridad.
- `ORGANIZA`: quién puede abrir la gala (ahora `david`).
