# Pedido de Materiales: reconstrucción desde APK

Esta carpeta contiene una base fuente reconstruida a partir de `app-debug1.apk`.

## Actualizar catálogo

Reemplazar únicamente `app/src/main/assets/productos.js`. El archivo debe mantener este formato:

```javascript
const productos = [
  { "nombre": "...", "matricula": "...", "foto": "Fotos/imagenes_sap/123.jpg", "tipo": "unidad" }
];
```

No es necesario modificar `app.js`.

## Estructura

- `app/src/main/assets/index.html`: estructura y referencias a recursos.
- `app/src/main/assets/style.css`: estilos extraídos y estilos mínimos del historial.
- `app/src/main/assets/app.js`: lógica vanilla, carga offline, persistencia e historial.
- `app/src/main/assets/productos.js`: catálogo con una sola entrada para matrícula `3568`.
- `app/src/main/AndroidManifest.xml` y `MainActivity.java`: host WebView reconstruido, no recuperado literalmente del APK.

## Limitaciones

El APK no contiene el proyecto fuente, el Gradle original ni la clave de firma. El manifest original estaba en formato binario y el código nativo no pudo decompilarse porque no había apktool/jadx/CFR. El número supervisor queda como `NUMERO_SUPERVISOR` en `app.js` y debe reemplazarse antes de distribuir.

`index.html` carga `productos.js` antes de `app.js`; no se usa red, `fetch`, `XMLHttpRequest` ni Promises para cargar el catálogo.

## Android Studio y Gradle

Referencia de compatibilidad utilizada:

- Android Studio Hedgehog 2023.1.1 Patch 2.
- Android Gradle Plugin 8.2.2.
- Gradle Wrapper 8.2.1.
- JDK 17.
- `compileSdk 34`, `minSdk 23`, `targetSdk 34`.

Abrir directamente esta carpeta en Android Studio, esperar la sincronización de Gradle y ejecutar la variante `app > debug`.
