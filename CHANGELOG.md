# Changelog

## Reconstrucción desde APK

- Extracción del APK original y conservación de `res/`, `lib/`, `kotlin/`, DEX, recursos e imágenes.
- Separación del HTML original en `index.html`, `style.css`, `app.js` y `productos.js`.
- Eliminación de la matriz inline de productos.
- Eliminación únicamente de la fila duplicada de matrícula `3568`.
- Conservación de nombres, tipos y demás matrículas.
- Persistencia de carrito, solicitantes, último solicitante, filtro, búsqueda, scroll e historial mediante `localStorage`.
- Historial de hasta 100 pedidos con detalle, copia y eliminación.
- Contadores de materiales distintos y unidades totales.
- Sustitución de handlers inline por listeners y delegación de eventos.
- Número de WhatsApp centralizado en `NUMERO_SUPERVISOR`.
- Inclusión de `MainActivity.java`, manifest y configuración Gradle reconstruidos.

## Pasada final de calidad

- Implementación de edición real de solicitantes: nombre y DNI se actualizan en el mismo registro.
- Prevención de duplicados de DNI durante altas y ediciones.
- Restauración del solicitante editado desde el estado persistido.
- Copia con prioridad `navigator.clipboard.writeText()` y fallback mediante textarea temporal y `document.execCommand("copy")`.
- Mensaje claro para copia manual cuando ambos métodos fallan.
- WhatsApp cambiado de `window.open()` a navegación directa mediante `window.location.href`.
- Descarga TXT protegida con fallback a texto `data:` cuando Blob/URL no están disponibles.
- Lectura y escritura de `localStorage` protegidas contra JSON corrupto, estructuras inválidas y almacenamiento no disponible.
- Advertencias `console.warn()` para datos locales inválidos o fallos de persistencia.
- Reemplazo de `replaceChildren()`, `Object.values()` y `closest()` por helpers compatibles.
- Eliminación de `CLAVES_MATERIALES_POR_METRO` y de la variable `cantidad` sin uso.
- Clonado explícito de items del pedido en lugar de spread de objetos.
- Documentación JSDoc de las funciones principales.
- Auditoría de IDs, listeners, imágenes, catálogo, acciones dinámicas y reglas CSS.

## Sin cambios

- No se modificó el aspecto visual ni el flujo principal.
- No se agregaron dependencias, frameworks, servidores ni conexión requerida para cargar el catálogo.
- No se modificaron las imágenes ni se reclasificaron productos a `metro`.
