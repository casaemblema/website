# emblema.casa

Sitio de Casa Emblema. Una sola página estática, sin dependencias y sin
build. Se sirve desde GitHub Pages con dominio propio.

## Estructura

```
index.html            Sitio completo. Fuentes y logo embebidos en base64.
                      Cero peticiones externas: carga aunque el visitante
                      tenga un bloqueador agresivo (Brave, uBlock).
404.html              Página de error, mismo sistema visual.
robots.txt            Permite buscadores y motores de IA. Declara sitemap.
sitemap.xml           Una URL. Actualizar <lastmod> en cada cambio de fondo.
llms.txt              Resumen en texto plano para motores de respuesta.
site.webmanifest      Nombre, colores e iconos para "añadir a inicio".
favicon.ico           16/32/48/64 px.
icon-192.png
icon-512.png          También es el logo declarado en el JSON-LD.
apple-touch-icon.png  180 px.
og.jpg                1200×630. Vista previa al compartir el link.
```

## Reglas

1. **No agregar hojas de estilo ni fuentes externas.** Un `<link rel=
   "stylesheet">` a un dominio ajeno bloquea el primer pintado: si ese
   dominio está bloqueado o lento, el visitante ve una pantalla en blanco.
   Ya pasó una vez con Google Fonts y Brave.
2. **El fondo va en línea en la etiqueta `<html>`.** Garantiza que no haya
   destello blanco antes de que cargue el CSS.
3. **La primera pantalla se lee sin JavaScript.** La regla
   `.st[data-i="0"]{opacity:1}` existe para eso. No quitarla.
4. **El `<h1>` es `.vh`** (fuera de pantalla, visible para lectores de
   pantalla y buscadores). No es decorativo: es la única cabecera de
   nivel 1 del documento.
5. Si se agrega una página nueva, agregarla a `sitemap.xml`.

## Desplegar

Commit a la rama principal. GitHub Pages publica en 1–2 minutos.
Verificar que *Settings → Pages → Enforce HTTPS* siga activo.

## Metadatos

Título, descripción, canonical, Open Graph, Twitter Card y JSON-LD
(`Organization` + `ProfessionalService` + `WebSite` + `WebPage`) viven en
el `<head>` de `index.html`. Si cambia el correo, el Instagram o la
descripción del negocio, hay que actualizarlos **también** dentro del
bloque JSON-LD — es lo que Google usa para resolver la entidad.
