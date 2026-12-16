# Nota de relevo · web-CV de Adonis

**Fecha:** 13 de diciembre de 2026
**Publicado (versión 20 + PDF v12) en dos sitios, siempre a la vez:**
- claude.ai: https://claude.ai/artifact/R1Qn7xeyqyV2XCxEeQgfoG (el enlace de LinkedIn)
- Cloudflare Pages: https://adonis-gonzalez-cambon.pages.dev (proyecto `adonis-gonzalez-cambon`, cuenta de Adonis)

## Cómo actualizar Cloudflare
La clave guardada en el entorno no sirve para la subida de archivos de Pages (el proxy cambia la cabecera de la clave temporal de subida). Lo que funcionó, con permiso de Adonis:
1. Crear un KV temporal y subir los archivos con curl.
2. Desde el conector de Cloudflare (`execute`): pedir el upload-token, leer KV, hacer `/pages/assets/upload` y `upsert-hashes`, y crear el deployment con el manifest.
3. Borrar el KV.

Alternativa: Adonis arrastra el zip en el panel (Workers y Pages → proyecto → Crear implementación). Pages redirige `/recorrido.html` a `/recorrido` y el `#embed` se conserva.

## Qué está publicado
- `index-v24.html` como página (en Cloudflare, como `index.html`).
- `recorrido-v5.html` publicado como `recorrido.html` y `formacion-v6.html` publicado como `formacion.html`.
- `img/adonis.jpg`.
- `CV_Adonis_Gonzalez_Cambon-v12.pdf` (= v11 de la sesión «Búsqueda Empleo»), que se publica con el nombre `CV_Adonis_Gonzalez_Cambon.pdf`. Su enlace «Ver CV interactivo» apunta a pages.dev.
- El PDF se genera desde `cv-pdf/cv-pdf-v3.html` (Playwright, A4, una página). El PDF antiguo sigue en la raíz, sin tocar.

## Decisiones de Adonis (no cambiar sin preguntar)
- **Disponibilidad:** «Incorporación inmediata». Busca puesto en compras, logística o gestión de transporte y flotas, en A Coruña.
- **Portada (desde v13, 13-12-2026):** dos cifras, el 11 (años) y +2.000 € al mes de ahorro, y el teléfono visible. Oficio: «Compras · Aprovisionamiento · Logística · Transporte».
- **Comercio Internacional:** en la web se queda «4 módulos pendientes» (decisión de Adonis). El PDF v5 (= v03 de la sesión «Búsqueda Empleo») ya dice lo mismo. Adonis confirma que «he vaciado máquinas en fábrica» es cierto y se queda.
- **IA:** solo ChatGPT, Claude, Gemini, Perplexity y Copilot.
- **Homologación:** «Homologación como Gestor de Transporte».
- **Sistemas e inglés:** Oracle OTM como TMS. Inglés B1–B2, sin certificar.
- **Estrella Galicia:** prácticas del 01/09 al 10/12/2025 y contrato del 30/06 al 30/09/2026. En la web van solo los meses.
- **Curso de Excel e IA (2025):** quitado de todas partes.
- **Frases suyas que se mantienen:** «participé de forma destacada», «he vaciado máquinas en fábrica» e «impresoras, rentings».
- **Colores:** azul #3d8bff como único acento y el punto final en el color contrario.

## Notas de los revisores
- **Árbitro:** 8, pasa (versión 11 y PDF v2).
- **Técnico:** 8,4, pasa (versión 10).
- **Auditor de datos:** 8,5, pasa (versión 10).
- **Diseñador:** 7,5 en la versión 10. Sus cambios están aplicados, pero no se le ha vuelto a pasar.

## Pendiente
- **Diseñador:** pasar de nuevo la v11 si Adonis quiere.
- **Fuentes:** alojarlas en el propio sitio en lugar de Google Fonts (privacidad). Sin decidir.
- **Repositorio:** valorar ponerlo en privado. Es acción de Adonis.
- **Red:** marceloviedo.com quedó añadido a la red del entorno "Default" (se puede quitar). adonis-gonzalez-cambon.pages.dev también se añadió, para revisar la web.
- **Dominio propio:** sin decidir. Si se compra, se conecta al proyecto de Pages.
- **Avisos programados de los ejes del máster:** Eje 2 el 28/12/2026, Eje 3 el 20/01/2027, Eje 4 el 11/02/2027, Eje 5 el 04/03/2027, Eje 6 el 07/04/2027, Eje 7 el 04/05/2027 y fin el 03/06/2027. En cada uno se añade el hito al array EV de la etapa del máster en una formacion-vN.html nueva, se publica en los dos sitios y se avisa a Adonis.


## v13 (13-12-2026), en preparación
- `index-v13.html` con los cambios pedidos desde la sesión «Búsqueda Empleo» (todo menos Comercio Internacional). Árbitro: 8/10, PASA.
- `CV_Adonis_Gonzalez_Cambon-v5.pdf` = el PDF v03 de esa sesión (el v4 = su v02, descartado). Se publicaría con el nombre `CV_Adonis_Gonzalez_Cambon.pdf`.
- Sin publicar todavía: falta el OK de Adonis. Al publicar, avisar a la sesión «Búsqueda Empleo».

## v14 (13-12-2026), PUBLICADA en claude.ai y Cloudflare (la v13 no se llegó a publicar). Árbitro 8/10 PASA; corregidos .cert small a 400 y pesos 800→700
- «Cursando máster en IA» en la portada; huecos más cortos en el móvil (portada→máster y formación→contacto).
- «he vaciado máquinas de cajas de poliespán en fábrica».
- Idiomas: Español y Gallego, bilingüe; Inglés B1–B2.
- Sistema tipográfico del diseñador: Archivo Black solo para carteles; Montserrat 400/600/700; mayúsculas espaciadas solo en etiquetas de sección y en el sello.
- El PDF v5 no incluye el gallego.

## v15 (13-12-2026), PUBLICADA en claude.ai y Cloudflare
- Inglés: «Intermedio · B1–B2» (sin «sin certificar»). Comercio Internacional: «los 4 últimos módulos» (confirmado por Adonis).
- PDF v7 = v06 de «Búsqueda Empleo».
- Decisión de Adonis: se quedan «Bilingüe» en Español y Gallego y «he vaciado máquinas de cajas de poliespán en fábrica». No volver a proponer cambiarlos.

## v16 (13-12-2026), PUBLICADA en claude.ai y Cloudflare
- Curso añadido: «Project Management · Lidera Knowledge · 2025». PDF v8 = v07 de «Búsqueda Empleo».

## v17 (14-12-2026), PUBLICADA en claude.ai y Cloudflare. Árbitro 8,5/10 PASA
- Revisión ATS del orientador: <title> «Adonis González Cambón · Compras, Logística y Transporte · A Coruña»; JSON-LD Person (nombre, puesto, Arteixo, LinkedIn; nada más).
- Cada sección: h2 claro (.eti) + eslogan como <p class="titulo">.
- Frase fijada más corta: «¿UN COSTE MEJORABLE?» / «LO OPTIMIZO.», .pin 135vh.
- Oficio «Comprador · …», resumen «Comprador y técnico de aprovisionamiento y logística…», Ain con rentings/telefonía/copias y control de stock, habilidades nuevas (inventarios, previsión/KPI, picking SGA/WMS, rutas), AyF 2014.
- Decisiones de Adonis: punto azul tras CAMBÓN se queda; fechas de la web «Jun – sep 2026» (no numéricas); prácticas Estrella Galicia oct – dic 2025; sin Power BI.

## v19 (15-12-2026), PUBLICADA en claude.ai y Cloudflare
- Ain Active: «Gestión de la documentación CAE en las plataformas de clientes (Inditex, Gas Natural, Endesa, Enel).» Sin «primeros 3 meses» (decisión de Adonis). La v18 se descartó sin publicar.

## Firma de correo (16-12-2026)
- `img/firma-roles.gif` (GIF 640×40 de la sesión «Búsqueda Empleo») publicado solo en Cloudflare: /img/firma-roles.gif. La firma enlaza a esa ruta y a /img/adonis.jpg: no mover ni renombrar ninguno. Incluirlo en cada despliegue de Cloudflare.

## v20 (16-12-2026), PUBLICADA en claude.ai y Cloudflare (árbitro 9/10; diseñador y orientador consultados)
- Menú: «Adonis González Cambón» (13 px; se oculta por debajo de 440 px). Enlaces del menú centrados en escritorio.
- Desplegables: «Ver mi experiencia año a año» / «Ver mi formación año a año», sin subtítulo (propuesta del orientador aceptada por Adonis).
- Recorrido v5: hito 2015 con «Inicio en compras». Formación v6: «Base» → «Hasta 2014».
- Cada despliegue de Cloudflare incluye img/firma-roles.gif.

## v21–v22 (16-12-2026), v22 PUBLICADA en claude.ai y Cloudflare
- Contacto: titular «¿Encajo en / tu proyecto?» (antes «¿Hablamos de cómo bajar costes?»). Texto: «Si tienes un proyecto de compras, logística o gestión de transporte y flotas en la zona de A Coruña en el que pueda encajar, ponte en contacto conmigo. Me podría incorporar de inmediato.» (frase de Adonis; consultados orientador y escribir-como-yo).
- v21 (con «Me incorporo de inmediato») no se publicó.

## v23 (16-12-2026), PUBLICADA en claude.ai y Cloudflare
- Menú en móvil (≤900 px): segunda fila con Experiencia, Habilidades, Formación y Contacto (antes ocultos). scroll-padding-top 124 px y portada con padding-top 136 px en móvil para que el menú no tape nada.

## v24 (16-12-2026), PUBLICADA en claude.ai y Cloudflare
- Menú móvil: enlaces en una sola línea (nowrap) con letra clamp(10px, 3.1vw, 13px) y un pequeño script que reduce la letra si no caben (móviles con letra del sistema grande). Probado de 320 a 412 px y con zoom 1,15–1,6.
- Oficio: «Comprador&nbsp;· Aprovisionamiento»: si corta la línea, el punto queda al final y no al principio.
