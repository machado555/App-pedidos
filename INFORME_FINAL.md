# Informe final de reconstrucción

## Resultado

Se reconstruyó una base fuente mantenible en `app/` a partir del APK original. El APK original no fue modificado.

Se generó `dist/pedido-materiales-reconstruido-unsigned.apk` con 30.481.085 bytes. Es un ZIP APK válido a nivel de empaquetado y contiene los recursos web nuevos, pero no está firmado y no se pudo verificar su instalación en dispositivo.

## Archivos creados

- `app/src/main/assets/index.html`
- `app/src/main/assets/style.css`
- `app/src/main/assets/app.js`
- `app/src/main/assets/productos.js`
- `app/src/main/AndroidManifest.xml`
- `app/src/main/java/com/example/d/MainActivity.java`
- `app/src/main/res/values/styles.xml`
- `build.gradle`, `settings.gradle`, `app/build.gradle`
- `README_RECONSTRUCCION.md`
- `AUDITORIA_PREVIA.md`
- `INFORME_FINAL.md`

También se conservaron los recursos extraídos del APK: DEX, `res/`, `lib/`, `kotlin/`, `resources.arsc`, manifest binario e imágenes.

## Cambios realizados

- Separación completa de HTML, CSS, JavaScript y catálogo JSON.
- Catálogo reducido de 848 a 847 entradas eliminando sólo la fila duplicada de matrícula `3568`; una entrada `3568` permanece.
- No se modificaron nombres, tipos ni otras matrículas.
- Catálogo cargado mediante `productos.js` antes de `app.js`, sin `fetch`, `XMLHttpRequest` ni Promises.
- Persistencia de carrito, solicitantes, último solicitante, último filtro, última búsqueda, scroll del catálogo e historial mediante `localStorage`.
- Historial limitado a 100 pedidos, con fecha, hora, solicitante, DNI, materiales, cantidades y texto enviado.
- Panel colapsable con ver detalle, copiar nuevamente y eliminar.
- Número único configurable mediante `NUMERO_SUPERVISOR` en `app.js`; el valor entregado es un placeholder `5490000000000`.
- Confirmación al vaciar y finalizar; mensaje de pedido guardado.
- Contadores de materiales distintos y unidades totales.
- Event delegation para catálogo, carrito e historial; no quedan handlers inline.
- El catálogo puede actualizarse reemplazando sólo `productos.js`.

## Archivos eliminados

- No se eliminó ningún archivo del APK original.
- En el artefacto empaquetado no se conservaron las firmas `META-INF` originales porque dejan de ser válidas al cambiar los assets.

## Auditoría resumida

- Productos: 848 originales; 847 reconstruidos.
- Imágenes JPG: 848; faltantes: 0; referencias rotas: 0.
- Nombres repetidos: 2 grupos.
- Matrículas inválidas: 0.
- Duplicados de imagen por hash: 14 grupos, 29 archivos involucrados.
- Resolución dominante: 421×302, en 723 imágenes.
- Peso total de JPG: 23.234.898 bytes.
- Código original: 20 funciones, 12 `onclick`, 1 `oninput`, 2 listeners explícitos y un bloque CSS/JS inline.
- No se identificó una función original inequívocamente nunca utilizada; sí había lógica mezclada y búsquedas lineales repetidas.

## Pendientes y riesgos

- Instalar o disponer de Android SDK, Gradle/Android Gradle Plugin, JDK y `adb` para compilar y probar realmente.
- Firmar el APK con una clave nueva. La clave de firma original no está disponible; una versión firmada con clave nueva requerirá desinstalar la aplicación anterior si conserva el mismo `applicationId`.
- Confirmar en un dispositivo que `productos.js` se carga correctamente desde `file://` en el WebView real.
- Confirmar el `applicationId`, permisos, SDK objetivo, minify y configuración nativa originales: el manifest recuperado es binario y el fuente nativo no estaba incluido.
- Revisar manualmente las matrículas cuyos nombres incluyen cable, conductor, fleje, cinta o alambre; no se reclasificaron automáticamente.
- Comparar visualmente la app reconstruida contra la original; no se reemplazaron ni recomprimieron imágenes.
- Reemplazar `NUMERO_SUPERVISOR` por el número real antes de usar WhatsApp.

## Pruebas recomendadas

1. Compilar con el SDK Android disponible y firmar debug.
2. Instalar en un dispositivo limpio y abrir el catálogo offline.
3. Buscar por nombre y matrícula, comprobar scroll y restauración de búsqueda.
4. Agregar, sumar, restar, cerrar/reabrir y confirmar persistencia del carrito.
5. Finalizar un pedido, revisar historial, detalle, copia y eliminación.
6. Probar WhatsApp con el número real y validar que no se abra el selector.
7. Reemplazar `productos.js` por otro catálogo con el mismo esquema y confirmar que no se modifica `app.js`.
