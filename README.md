# Bodega 3D ENEA · Quinta (Materias Primas)

Mapa 3D de la bodega de Materias Primas de la planta ENEA (Refrigerado y Fresco A–E), con el plan de ubicación por SKU,
carga del inventario del WMS, búsqueda por producto o ubicación, recorrido por los pasillos, tarjas RG, QR, picking y respaldo.

## Publicar en GitHub Pages
1. Crea un repositorio (por ejemplo `bodega3d-enea`) y sube **todo el contenido de esta carpeta** a la raíz
   (`index.html`, `config.js`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `.nojekyll`, carpeta `datos`).
2. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)` → Save.
3. Al minuto queda en `https://TU-USUARIO.github.io/bodega3d-enea/`. En el celular se puede "Agregar a pantalla de inicio".

## Archivos
| Archivo | Para qué |
|---|---|
| `index.html` | La app completa (Three.js, lector de Excel y QR incluidos; funciona sin otras descargas). |
| `config.js` | Conexión a Firebase para compartir datos entre varios equipos. Vacío = cada equipo guarda solo lo suyo. |
| `manifest.webmanifest`, `icon-*.png`, `sw.js` | Para instalarla como app en el celular y abrirla sin señal (siempre busca primero la versión nueva). |
| `datos/Plan_Ubicacion_ENEA.xlsx` | Plan de ubicación por SKU (criterios, plan por SKU, vista por rack, mapa). |

## Uso rápido
- **Viendo: plan / Viendo: stock** — la bodega llena según el plan, o el stock real cargado.
- **Cargar WMS** — sube el `REPORTEINVENTARIO…xlsx` del WMS (Reemplazar todo / Solo actualizar).
- **Solo nivel 1** — muestra solo las ubicaciones de picking.
- **Recorrer pasillos** — caminar por la bodega (flechas o botones, Q/E para girar).
- Buscar por SKU, nombre o código de ubicación (ej. `F-C-7-2-1`); lo encontrado se pinta de verde.

## Plan ENEA (resumen)
- Nivel 1 solo picking, con el consumo de 1 día por SKU; niveles 2 y 3 reserva (2º día) y excedente.
- Refrigerado: cremas, bizcochos, jarabes, cream cheese. Fresco A–B: hojarascas, sub discos, discos panqueque y merengue, cremas de fresco y demás.
  Fresco C: mermeladas, trufas, merengues congelables y, al final, frutas en conserva. Fresco D: cúpulas, strech film (2 ubicaciones) y etiquetas (últimas 4, columnas 17-18).
  Fresco E: cajas y cartón. Paso de grúa y personal en columnas 1-2 del nivel 1 de Fresco C y D.

Para actualizar el plan, se reemplaza `index.html` (y el Excel de `datos/`) por la nueva versión.
