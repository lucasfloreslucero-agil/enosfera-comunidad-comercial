# Enosfera · comunidad comercial

Landing de Enosfera con el enfoque de **Commercial Community**: una plataforma que permite a creadores, productores y empresas del vino transformar sus comunidades en oportunidades comerciales mediante **preventas colectivas** de productos y experiencias.

Parte del diseño de [enosfera-ecosistema](https://github.com/lucasfloreslucero-agil/enosfera-ecosistema) y reescribe su contenido. Esa landing y las demás quedan sin cambios.

- **Sitio publicado:** https://lucasfloreslucero-agil.github.io/enosfera-comunidad-comercial/
- **Publicación:** GitHub Pages desde la rama `main` (raíz). Cada push actualiza el sitio.
- **Estado:** en revisión, con `noindex`.

## Qué cambió respecto de enosfera-ecosistema

- **Mensaje central:** "Transformamos comunidades en oportunidades comerciales", con "Commercial Community del vino" como eyebrow.
- **Para quién:** creadores, productores y empresas (vinotecas, restaurantes, distribuidoras y marcas), en lugar de "hacen, comparten y disfrutan".
- **Propósito y cómo funciona:** la comunidad como oportunidad comercial; reunir a la comunidad, lanzar una preventa colectiva y concretar la venta.
- **Infraestructura:** las herramientas se presentan como infraestructura tecnológica, comercial e institucional.
- **Ecosistema:** comunidad segmentada por intereses, perfiles y niveles de conocimiento.
- **Modelo:** comisión solo sobre operaciones concretadas, y un aviso de lo que viene para marcas y empresas (publicidad segmentada, servicios comerciales y funcionalidades premium).
- **Preguntas frecuentes:** reescritas alrededor de las preventas colectivas.
- **Formulario:** perfiles Creador/a, Productor/a o finca, Bodega, Empresa o comercio y Miembro; intereses orientados a preventas.

## Estructura

- `index.html` — la página completa (sitio estático, sin build).
- `assets/css/tokens.css` y `assets/css/landing.css` — sistema de diseño y estilos de la landing.
- `assets/js/landing.js` — modal y formulario por perfil.
- `assets/img/` — fotos de las carpetas de Drive del proyecto.
- `scripts/dev-server.js` — servidor local: `node scripts/dev-server.js` → http://localhost:4329

## Formulario

Envía a la misma planilla que las otras landings, con `landing: "Enosfera · comunidad comercial"` (el script actual todavía no guarda ese dato). Para probar sin enviar: `?demo=ok` o `?demo=error`.

## Pendientes antes de difundir

- Validación legal de las preventas colectivas, del mecanismo de cobro cuando no se alcanza el mínimo, de las devoluciones y de la comisión.
- Confirmar quién paga la comisión: el texto dice que la paga quien compra, incluida en el precio final.
- Documentos legales reales, email y redes oficiales.
- Confirmar el uso de las fotos.
- Sacar `noindex`.
