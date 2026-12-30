# Braille Music Notepad (Anotador Musical Braille)

Editor de musicografía braille para personas ciegas y sus docentes. Se escribe con seis teclas (F D S · J K L), con una línea braille o con el cuadro de signos, y la aplicación muestra al mismo tiempo la partitura en tinta, revisa lo escrito y la hace sonar.

Pensado para usarse con lectores de pantalla (NVDA, JAWS, Narrador) y líneas braille. Sigue el Manual Internacional de Musicografía Braille y el Music Braille Code 2015 (BANA).

Usar en línea: https://solucionesaccesibles.app/braille-music-notepad/ (la página es liviana y los sonidos se descargan cuando hacen falta).

Usar sin conexión: descarga `braille-music-notepad-completo.html`, que trae los sonidos dentro, y ábrelo en Chrome o Edge. Es el mismo programa; ese archivo también sirve para compartirlo. (El dibujo de la partitura en tinta y las exportaciones a PDF y MP3 necesitan conexión a internet.)

## Qué hace

- **Escritura braille** con seis teclas, desde la línea braille o insertando signos desde el cuadro de signos (F9), organizado por categorías: notas, cabezas de nota, silencios, octavas, alteraciones, compás, claves, intervalos, barras, repeticiones y saltos, dinámicas, articulación, adornos, digitación (teclado y guitarra), partes, percusión y batería, y más.
- **Lectura accesible** celda por celda: nombre del signo, puntos, nombre y puntos, o solo el sonido de las notas.
- **Revisión** de la escritura con avisos (F8 abre cada aviso y lleva a su lugar) y escucha del compás del cursor (F2).
- **Partitura en tinta** al momento, con letra, análisis armónico, bajo cifrado, guías de ensayo y textos.
- **Reproducción** con piano, cuerdas, vientos, arpa, timbales y batería, con metrónomo y cuenta de inicio.
- **Formatos:** trabajo propio `.bmn`; braille `.brf`, `.bra` y texto Unicode `.txt`; MusicXML, PDF de la partitura en tinta, LilyPond, MIDI y MP3 (Archivo › Exportar). Archivo › Abrir (Ctrl+O) abre `.bmn`, `.bra`, `.brf` y MusicXML desde un solo cuadro.
- **Plantillas:** melodía, piano, guitarra, órgano, batería, voz y piano, voz y guitarra, instrumento y piano, trío con piano, cuarteto de cuerdas, quinteto de viento, banda y coro SATB (solo o con piano), con la primera paralela preparada.
- **Formas de transcripción:** compás sobre compás, sección por sección, compás por compás; papel de 40 × 25 (línea braille) o 30 × 27 (A4).

Estado: en desarrollo, publicado para pruebas.

## Licencia

Software libre bajo la licencia GNU GPL 3.0 (ver `LICENSE`). Desarrollado por Soluciones Accesibles.

- Piano: Salamander Grand Piano (Alexander Holm), licencia CC BY 3.0.
- Cuerdas, maderas, metales, arpa y percusión de orquesta: VSCO 2 Community Edition (Versilian Studios), dominio público (CC0); órgano grabado por Simon Dalzell (Ivy Audio).
- Batería, coro («Aah»), saxofones, bajo y guitarra eléctrica: banco MS Basic de MuseScore, licencia MIT (ver `creditos/LICENCIA-MS-Basic.md`).
- Guitarra: muestras de «quartertone» (Freesound), tomadas de tonejs-instruments (Nicholaus Brosowsky), licencia CC BY 3.0.
- Partitura en tinta: abcjs (licencia MIT). Exportación a MP3: lamejs (LGPL), cargado desde cdnjs.

Contacto: Soluciones Accesibles, solucionesaccesibles@hotmail.com
