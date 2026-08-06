# Auditoría previa del APK

Fecha: 2026-08-06

## Fuente disponible

- Archivo original: `C:\Users\rmachado\Documents\App luciano Machado\app-debug1.apk`.
- Tamaño del APK original: 32.900.091 bytes.
- El APK contiene `assets/index.html`, 5 archivos DEX, `res/`, `lib/`, `kotlin/`, `AndroidManifest.xml` binario y `resources.arsc`.
- No contiene el proyecto Gradle ni el fuente Kotlin/Java legible.
- `apktool`, `jadx`, CFR, Gradle, Android SDK y ADB no están disponibles en el entorno.

## Catálogo

- Productos: 848.
- Tipos: 848 `unidad`; no hay productos `metro`.
- Matrículas duplicadas: `3568`, exactamente 2 entradas idénticas.
- Matrículas inválidas: 0 según la regla de dígitos.
- Productos sin foto: 0.
- Referencias de foto rotas: 0.
- Nombres repetidos: 2 nombres, cada uno con 2 entradas:
  - `CARTUCHO PROP P/INST/DESAR CNCT AZ-AMARI`
  - `CONECTOR A PRESION T/CUNA RIG TM(AGOTAR)`
- Materiales que requieren revisión manual de tipo: se detectaron nombres con `cable`, `conductor`, `fleje`, `cinta` o `alambre`; se conservará `unidad` y se dejará TODO en el código.

## Imágenes

- Archivos JPG: 848.
- Peso total de JPG: 23.234.898 bytes.
- Peso medio: 27.399 bytes.
- Resolución dominante: 421×302 (723 imágenes).
- Resto de resoluciones: 423×299 (20), 423×300 (17), 423×298 (16), 423×303 (14), 423×302 (11), 423×304 (11), 421×310 (1), 421×303 (1), 421×302 (1), 423×297 (7), 423×296 (6), 423×305 (6), 420×302 (2), 423×306 (2), 423×375 (1).
- Duplicados por SHA-256: 14 grupos, 29 archivos involucrados; no se eliminarán en esta etapa porque no se solicitó cambiar imágenes.
- Optimización propuesta: recomprimir conservando dimensiones y calidad visual, previa comparación visual y sin sustituir archivos ahora.

## Código y marcado

- `index.html`: 5.695 líneas y aproximadamente 153 KB.
- CSS inline: 1 bloque `<style>`.
- JavaScript inline: 1 bloque `<script>`.
- Handlers inline: 12 `onclick` y 1 `oninput`.
- Listeners explícitos: 2 `addEventListener`; el catálogo recrea handlers inline en cada render.
- Funciones declaradas: 20.
- Funciones claramente usadas por el HTML o por otras funciones: todas las 20 aparecen referenciadas; no se puede afirmar código muerto sólo mediante análisis textual.
- Funciones extensas: `cargarCatalogo`, `actualizarCarrito` y `finalizarPedido` mezclan render, eventos, estado y persistencia inexistente.
- Variables globales principales: `productos`, `carrito`, `pedidoFinalizado`, `solicitantes`; la separación de datos permitirá reducir el estado global.
- HTML repetido: plantillas de tarjetas de catálogo y filas de carrito recreadas en cada actualización.
- CSS repetido: no se detectaron bloques `<style>` duplicados; sí hay estilos de estado repetidos mediante asignación de `className`.
- Historial, persistencia del carrito, último filtro/scroll y número fijo de WhatsApp no existen en el original.

## Limitaciones

- El `AndroidManifest.xml` recuperado es binario de Android; sin apktool no puede traducirse de forma confiable a XML legible.
- No se pudo confirmar `setAllowFileAccessFromFileURLs`, `setAllowUniversalAccessFromFileURLs`, permisos, Gradle, firma original ni configuración de minify.
- Se reconstruirá una base fuente independiente y se intentará producir un APK a partir de las herramientas presentes. Si no hay SDK/compilador, se entregará el código y se dejará el APK original sin modificar, documentando el bloqueo.
