# KPlayer

**Un reproductor de vídeo gratuito para Windows y macOS, limpio y sin anuncios.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · Español · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md)

> Este documento es una traducción. Si hay alguna diferencia, prevalece la [versión en coreano](README.ko.md).

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64%20%7C%20macOS%2011%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/kplayer?lang=es)

![Captura de pantalla de KPlayer](images/kplayer-en.webp)

## Descripción general

KPlayer es un reproductor de vídeo y música sin anuncios ni elementos superfluos. Está basado en el motor multimedia de código abierto **libmpv**, así que reproduce directamente 38 formatos — 23 de vídeo, 12 de audio y 3 de listas de reproducción — sin instalar ningún códec.

En la ventana solo se ve el vídeo; los controles aparecen abajo únicamente cuando mueves el ratón. Suelta un archivo en la ventana y empieza a reproducirse, y cuando abres un episodio de una serie, los siguientes episodios de la misma carpeta se añaden a la lista en orden.

Todos los atajos de teclado y las acciones del ratón se pueden cambiar a tu gusto, y los subtítulos se pueden personalizar al detalle: fuente, color, contorno y posición.

## Funciones

- **38 formatos** — 23 formatos de vídeo, entre ellos MP4, MKV, AVI, MOV, WMV, WebM, TS, M2TS, VOB y RM/RMVB; 12 formatos de audio, entre ellos MP3, FLAC, AAC, M4A, WAV, OGG, Opus, WMA, APE y DSF; y 3 formatos de lista de reproducción (M3U, M3U8, PLS).
- **Sin códecs que instalar** — incluye todo lo necesario para reproducir.
- **Aceleración por hardware** — reproduce con fluidez incluso vídeo de alta resolución.
- **Arrastrar y soltar** — suelta en la ventana principal para sustituir la lista y reproducir al instante, o en la ventana de la lista de reproducción para añadir a la lista. Si sueltas una carpeta, solo se añaden sus archivos multimedia.
- **Siguientes episodios añadidos automáticamente** — al abrir un archivo, los archivos relacionados de la misma carpeta (Episodio 1, Episodio 2…) se añaden a la lista en orden.
- **Lista de reproducción** — reordenar arrastrando, repetición (todo o uno), reproducción aleatoria, y la lista se recuerda al cerrar el programa.
- **Subtítulos** — lee subtítulos SMI, SRT, ASS, SSA, VTT, SUB/IDX y SUP, y carga automáticamente los archivos de subtítulos que contienen el nombre del vídeo. Mostrar/ocultar, cambio de pista, fuente, tamaño, color, negrita, contorno, sombra, posición y alineación, y selección automática del idioma de subtítulos según el idioma de la interfaz. Suelta un archivo de subtítulos en la ventana y se añade al vídeo actual al instante.
- **Subtítulos automáticos** — transcribe la voz de los vídeos y la música sin subtítulos y la guarda como archivo de subtítulos (SRT). Si inicias sesión con una cuenta de ChatGPT, también los traduce al idioma que quieras.
- **Control de reproducción** — saltos entre capítulos, avance fotograma a fotograma, velocidad (0.25×–4.0×, paso ajustable, puede mantenerse en el archivo siguiente), giro del vídeo, capturas de pantalla (JPG/PNG).
- **Continuar viendo** — recuerda la posición de cada archivo, así que al abrirlo de nuevo sigue desde donde lo dejaste. Al volver a abrir KPlayer, también aparece seleccionado el último archivo que veías.
- **Repetición A-B** — pulsa `[` al inicio y `]` al final para repetir solo ese tramo. El tramo se marca en la barra de progreso, y puedes mover su inicio y su fin fotograma a fotograma.
- **Reproducir al revés** — actívalo desde el menú del clic derecho y el vídeo corre hacia atrás.
- **Teclas multimedia del teclado** — las teclas de reproducir/pausa, detener, siguiente y anterior funcionan incluso mientras usas otro programa.
- **Panel de información** — pulsa `TAB` para ver de un vistazo los datos del archivo, el códec, la resolución, los fotogramas y el audio.
- **Normalización de volumen** — reduce la diferencia entre los sonidos bajos y los altos (intensidad ajustable). También puedes elegir el dispositivo de salida de audio.
- **Reproducción de música** — la música sin carátula se muestra como un disco que gira junto al título de la pista.
- **Superresolución (VSR)** — con gráficos NVIDIA RTX e Intel, amplía con nitidez los vídeos pequeños al tamaño de la ventana.
- **Atajos y ratón personalizables** — asigna teclas a 36 acciones, añade tus propios atajos para avanzar o cambiar el volumen o la velocidad en la cantidad que quieras, y elige qué hacen el clic, el doble clic, el botón central, la rueda y los botones Atrás/Adelante.
- **Asociaciones de archivos** — registra las extensiones una por una en la configuración y abre directamente el selector de aplicaciones predeterminadas de Windows.
- **Aspecto limpio** — ventana oscura sin bordes, siempre visible, recuerda la posición y el tamaño de la ventana. Puedes elegir cuánto tardan en desaparecer la barra superior y la barra de control, dejarlas siempre visibles u ocultarlas del todo.
- **23 idiomas** — disponible en 23 idiomas, entre ellos coreano, inglés, japonés y chino (simplificado y tradicional); en árabe, la interfaz pasa a leerse de derecha a izquierda.

## Descarga / Instalación

| Paquete | Enlace |
|---|---|
| Instalador | [Descargar](https://down.kilho.net/kplayer?lang=es) |
| Portátil (ZIP) | [Descargar](https://down.kilho.net/kplayer?lang=es&nosetup) |
| macOS (dmg) | [Descargar](https://down.kilho.net/kplayer?lang=es&mac) |

Para la versión portátil, descomprime el ZIP donde quieras y ejecuta `KPlayer.exe`. En macOS, abre el dmg y arrastra KPlayer a la carpeta Aplicaciones. Las pantallas y los menús de este documento se basan en la versión para Windows.

Al terminar la instalación, el instalador asocia a KPlayer los archivos más comunes, como MP4, MKV, AVI, MOV, WMV, WebM, TS, MP3, FLAC, M4A y WAV. La versión portátil no toca las asociaciones; si las necesitas, regístralas tú mismo en Configuración → **Asociaciones**.

## Uso

### Primeros pasos

1. Al iniciar KPlayer aparece la pantalla de inicio con el **logotipo de KPlayer** en el centro.
2. Arrastra un archivo de vídeo o de música a la ventana. También puedes hacer clic en el logotipo o pulsar `Ctrl+O` para elegir un archivo.
3. La reproducción empieza al instante. Mueve el ratón y los controles aparecen abajo; déjalo quieto un momento y desaparecen.
4. `Space` pausa, `←` `→` saltan 5 segundos, `↑` `↓` ajustan el volumen. `Enter` o un doble clic pasan a pantalla completa, y `ESC` vuelve atrás.
5. El botón de lista de reproducción abajo a la derecha abre la ventana de la lista, y el botón del engranaje junto a él abre la configuración.

### La ventana

**Ventana de reproducción**

| Elemento | Qué hace |
|---|---|
| Barra superior | El archivo en reproducción, como `nombre de carpeta > nombre de archivo [posición/total]`. A la derecha: chincheta (siempre visible) · minimizar · pantalla completa · cerrar |
| Barra de progreso | Haz clic o arrastra para desplazarte. Al pasar el ratón, un globo muestra una vista previa de la escena y el tiempo en ese punto; si el archivo tiene capítulos, aparecen sus marcas |
| ⏮ ▶ ⏭ | Archivo anterior / reproducir-pausa / archivo siguiente |
| Altavoz | Haz clic para silenciar. Al pasar el ratón se despliega la barra de volumen |
| Tiempo | Posición actual / duración total |
| Subtítulos | Mostrar/ocultar subtítulos. Se ve atenuado en los archivos sin subtítulos; al hacer clic, KPlayer pregunta si quieres generarlos |
| Engranaje | Configuración |
| Lista | Abrir/cerrar la ventana de la lista de reproducción |

Arrastra cualquier parte de la ventana para moverla y arrastra un borde para cambiar su tamaño. Si mantienes pulsada `Shift` mientras arrastras un borde, el tamaño cambia conservando la proporción del vídeo. Al cambiar el volumen o la velocidad, el nuevo valor se muestra un momento en el centro de la pantalla.

**Menú contextual (clic derecho)**

| Menú | Qué hace |
|---|---|
| Abrir archivo / Abrir carpeta | Elegir un archivo o una carpeta, añadirlo a la lista y reproducirlo |
| Tamaño de pantalla | 50% · 100% · 150% · 200% del tamaño del vídeo, Pantalla completa, Pantalla completa (estirada) |
| Repetición A-B | Establecer inicio A-B · Establecer fin A-B · Quitar repetición A-B |
| Girar vídeo | Gira el vídeo 90° en el sentido de las agujas del reloj |
| Reproducir al revés (experimental) | Reproduce el archivo actual al revés (elígelo de nuevo para volver a la normalidad) |
| Lista de reproducción / Configuración | Abre la ventana de la lista de reproducción o la de configuración |
| Creado por Kilho | Abre el sitio web |
| Salir | Cierra el programa |

**Ventana de la lista de reproducción**

| Botón | Qué hace |
|---|---|
| Repetir | Cada pulsación alterna Sin repetición → Repetir todo → Repetir uno |
| Aleatorio | Activa/desactiva la reproducción aleatoria |
| + | Añadir — Archivo / Carpeta |
| − | Eliminar — Archivos seleccionados / Archivos no seleccionados / Todo / Archivos ausentes |
| Lupa | Buscar en la lista — muestra solo los elementos que contienen lo que escribes |

Haz doble clic en un elemento para reproducirlo; la tecla `Delete` quita de la lista los elementos seleccionados (los archivos no se borran). El elemento en reproducción se muestra en otro color. En cuanto se abre la ventana de la lista, puedes elegir un elemento con las teclas de flecha y reproducirlo con `Enter`.

### Cómo…

**Ver una serie en orden desde el episodio 1**
Basta con abrir un episodio. KPlayer busca en la misma carpeta los archivos cuyo nombre continúa con un número (`Episodio 1`·`Episodio 2`, `S01E01`·`S01E02`, etc.) y los añade a la lista en orden numérico — `2` va antes que `10`. Si abres el episodio 3, la lista empieza en el episodio 1, pero la reproducción empieza en el episodio 3.
- Aunque no tengan número, los archivos cuyo nombre empieza igual, como `Película` y `Película 2`, también se añaden.
- Al abrir un vídeo no se cuelan los archivos de música de la misma carpeta, y al abrir música no se cuelan los vídeos.
- Para añadir todos los archivos del mismo tipo de la carpeta, pon Configuración → **General → Añadir archivos de la carpeta** en **Todos los archivos**; para añadir solo el archivo que abriste, ponlo en **Desactivado**.

**Empezar una lista nueva / añadir al final de la lista**
Si sueltas archivos en la **ventana principal**, la lista actual se vacía y se sustituye por los archivos soltados, que empiezan a reproducirse al instante. Si los sueltas en la **ventana de la lista de reproducción**, se añaden al final de la lista mientras el vídeo actual sigue reproduciéndose. Si no hay nada abierto, la reproducción empieza por el primero añadido. Un archivo que ya está en la lista nunca se añade dos veces.

**Añadir una carpeta entera**
Arrastra una carpeta a la ventana o haz clic derecho → **Abrir carpeta**. KPlayer busca también en las subcarpetas y añade a la lista solo los archivos que puede reproducir; las imágenes, los documentos y otros archivos se descartan automáticamente.

**Abrir varios archivos desde el Explorador**
Selecciona varios archivos en el Explorador y pulsa Enter: todos van a una sola ventana de KPlayer ya abierta, el primer archivo se reproduce y el resto se añade a la lista. Lo que ocurre cuando KPlayer ya está abierto se elige en Configuración → **General → Si ya se está ejecutando**.
- **Reproducir en la instancia abierta** (predeterminado) — el archivo recién abierto se reproduce al instante en la ventana ya abierta.
- **Añadir a la lista abierta** — sigue reproduciendo lo que estabas viendo y solo lo añade a la lista. Útil para ir juntando canciones mientras escuchas música.
- **Permitir varias** — abre una ventana nueva para cada archivo. Sirve para comparar dos vídeos uno al lado del otro.

**Abrir listas de reproducción M3U o PLS**
Abre o suelta un archivo de lista de reproducción y las pistas que contiene se añaden a la lista y se reproducen desde la primera. Funcionan las rutas escritas en relación con la ubicación del archivo de lista, y también las listas guardadas en el Bloc de notas con nombres en otros alfabetos.

**Escuchar música en orden aleatorio**
Activa el botón **Aleatorio** en la ventana de la lista de reproducción. Ninguna pista se repite hasta que se ha reproducido toda la lista; tras una vuelta completa, la lista se vuelve a mezclar y la reproducción continúa. El botón anterior (⏮) retrocede por el orden en que realmente escuchaste. Pasa el ratón sobre el botón para ver una descripción del modo actual.

**Repetir una pista / repetir toda la lista sin fin**
Pulsa el botón **Repetir** en la ventana de la lista de reproducción para cambiar a **Repetir uno** o **Repetir todo**. Repetir uno tiene prioridad aunque la reproducción aleatoria esté activada. Con Sin repetición, la reproducción se detiene al final de la lista con el último fotograma en pantalla.

**Ordenar los archivos que ya has visto**
Haz clic derecho en un elemento de la ventana de la lista → **Eliminar**. **Quitar seleccionados de la lista**, **Vaciar la lista** y **Quitar archivos inexistentes de la lista** solo los sacan de la lista, mientras que **Eliminar archivo** envía el propio archivo a la Papelera de reciclaje. **Eliminar archivo (con subtítulos)** envía también los archivos de subtítulos con el mismo nombre. Antes aparece una confirmación.
Para quitar de en medio el archivo que estás viendo, pulsa `Delete` en la ventana de reproducción. Tras confirmar, el archivo va a la Papelera de reciclaje y se reproduce el siguiente. Sus subtítulos se quedan donde están.

**Cambiar el orden de la lista**
Agarra un elemento y arrástralo hacia arriba o hacia abajo. Puedes seleccionar varios elementos con `Ctrl` o `Shift` y moverlos a la vez. Si arrastras hasta el borde de la lista, se desplaza sola.

**Mantener en la lista archivos de una memoria USB o una unidad de red**
Al desconectar la unidad, sus archivos no desaparecen de la lista; esos elementos se muestran con su ruta completa. Cuando llega su turno, aparece brevemente el aviso "Archivo no encontrado" en pantalla y KPlayer pasa al archivo siguiente. Al volver a conectar la unidad, los elementos vuelven a mostrarse como antes por sí solos. Para quitar solo los archivos que de verdad ya no existen, usa **− → Archivos ausentes** en la ventana de la lista de reproducción.

**Conservar la lista para la próxima vez**
Con Configuración → **General → Guardar lista** en **Lista + último archivo** (predeterminado), la lista que tenías al cerrar KPlayer vuelve en el siguiente inicio, con el archivo que estabas viendo seleccionado. Aunque inicies KPlayer con doble clic en un archivo del Explorador, se reproduce ese archivo y no la primera pista de la lista anterior. Para conservar solo la lista, elige **Solo lista**; para empezar siempre con una lista vacía, ponlo en **Desactivado**.

**Seguir un vídeo donde lo dejaste**
Basta con abrir el archivo de nuevo. KPlayer recuerda la posición de cada archivo, reproduce desde ahí y muestra un breve aviso como "Reanudando en 12:34". Puedes alternar entre varios vídeos y cada uno sigue por su cuenta. Los archivos vistos hasta el final empiezan desde el principio, y los de menos de 3 minutos no se recuerdan. Para empezar siempre desde el principio, pon Configuración → **General → Reanudar donde lo dejaste** en **Desactivado**.

**Activar y desactivar los subtítulos**
Si un archivo tiene subtítulos, se muestran desde el principio. Haz clic en el **botón de subtítulos** de abajo o pulsa `V` para desactivarlos y activarlos. Los archivos de subtítulos de la misma carpeta cuyo nombre contiene el del vídeo (`película.srt`, `película.es.srt`, etc.) se cargan automáticamente.
- Para empezar con los subtítulos desactivados, pon Configuración → **Subtítulos → Mostrar subtítulos de forma predeterminada** en **Desactivado**.
- Elige qué subtítulos se cargan automáticamente en **Carga automática de subtítulos externos**: **Solo con el mismo nombre** · **Que contengan el nombre del vídeo** (predeterminado) · **Todos los subtítulos de la carpeta** · **Desactivado**.
- Para usar un archivo de subtítulos con otro nombre, suéltalo en la ventana del reproductor o en la de la lista y se añade al vídeo actual al instante.
- Si hay varias pistas de subtítulos, cámbialas con `J` / `Shift+J`.
- En los MKV con varias pistas, KPlayer elige primero los subtítulos en el idioma de la interfaz y, si no los hay, en inglés. Si prefieres otros idiomas, escríbelos en el orden que quieras en **Idiomas de subtítulos preferidos**, por ejemplo `ja,jpn,en,eng`.

**Crear subtítulos para un vídeo que no los tiene (subtítulos automáticos)**
Al reproducir un archivo sin subtítulos, el botón de subtítulos de abajo se ve atenuado. Haz clic en él y elige **Sí**: KPlayer transcribe la voz y crea los subtítulos. Aparecen en pantalla a medida que se generan, así que no hace falta esperar al final, y se guardan junto al vídeo como `nombre-del-vídeo.srt`, listos para la próxima vez.
- La primera vez se descargan unos archivos de datos (2,4 GB). Para tenerlos de antemano, pon Configuración → **Subtítulos → Subtítulos automáticos** en **Activado**.
- Para traducir a otro idioma, pon **Subtítulos automáticos** en **Activado**, haz clic en el engranaje de al lado para abrir **Ajustes de subtítulos**, elige un idioma en **Traducir a** y pulsa **Iniciar sesión** con tu cuenta de ChatGPT. Si no usas la traducción, no hace falta iniciar sesión.
- También funciona con archivos de audio, como música o grabaciones de clases.
- Haz clic en el aviso de progreso para cancelar a mitad.

**Hacer los subtítulos más legibles o cambiar su tamaño y posición**
En Configuración → **Subtítulos** puedes cambiar el tamaño, la fuente, la negrita, el color del texto, el grosor y el color del contorno, la sombra, la posición y la alineación. Escribe parte de un nombre en el cuadro de fuente para ver solo las fuentes instaladas que coinciden. Los cambios se ven al instante en la reproducción, así que puedes ajustarlos mientras miras. Para bajar los subtítulos a la franja negra bajo el vídeo, ajusta **Posición**.
Para los subtítulos con efectos y estilos (ASS), como los de karaoke, pon **Preferir el estilo del archivo de subtítulos** en **Activado** y se verán como los define el archivo de subtítulos.

**Ver clases y reuniones más rápido**
`C` acelera, `X` ralentiza y `Z` vuelve a 1.0×. El rango va de 0.25× a 4×, y cada vez que la cambias, la velocidad actual aparece un momento en el centro de la pantalla.
- Elige cuánto cambia cada pulsación en Configuración → **General → Paso de velocidad**: 0.1x (predeterminado), 0.25x o 0.5x.
- Si ves varias clases seguidas, pon **Mantener la velocidad de reproducción** en **Activado** y el archivo siguiente se reproduce a la misma velocidad.

**Encontrar la escena exacta**
`←` / `→` se desplazan 5 segundos, y `,` / `.` avanzan o retroceden un fotograma. En los vídeos con capítulos, `Ctrl+←` / `Ctrl+→` saltan entre capítulos, y los capítulos también se marcan en la barra de progreso. Si necesitas otros saltos, como 1 o 30 segundos, añade tu propio atajo (consulta "Crear atajos que avancen la cantidad que quieras" más abajo).

**Repetir una escena o un pasaje una y otra vez (repetición A-B)**
Pulsa `[` donde empieza el tramo y `]` donde termina, y solo ese tramo se repite. El tramo se muestra en color en la barra de progreso, y `\` quita la repetición. Si marcas solo el final, se repite desde el principio hasta ese punto. El menú clic derecho → **Repetición A-B** hace lo mismo, y la repetición se quita sola al pasar a otro archivo.
Para ajustar los puntos con más precisión, `Ctrl+[` / `Ctrl+]` adelantan el inicio o el fin un fotograma, y `Alt+[` / `Alt+]` lo retrasan un fotograma. En pausa, se muestra el fotograma del punto movido, así que puedes ajustarlo mientras miras.
Muy útil para escuchar una frase muchas veces al estudiar idiomas o para repetir un pasaje al practicar un instrumento.

**Ver un vídeo al revés**
Clic derecho → **Reproducir al revés (experimental)** y el vídeo corre hacia atrás desde la posición actual. Elígelo de nuevo para volver al sentido normal; el archivo siguiente siempre empieza hacia delante.

**Guardar una escena como imagen**
Pulsa `S` y la escena actual se guarda en el **Escritorio** con un número añadido al nombre del archivo, como `video.mp4-0001.jpg`. Cambia la carpeta y el formato (JPG/PNG) en Configuración → **General → Captura de pantalla**. El botón de la derecha alterna entre JPG y PNG con cada clic. Elige PNG para guardar sin pérdida de calidad.

**Ver en una ventana pequeña mientras trabajas**
Pulsa el botón de la **chincheta** en la barra superior y la ventana queda siempre por encima de las demás (también la ventana de la lista de reproducción). Reduce la ventana al tamaño que quieras y déjala en una esquina de la pantalla. Con clic derecho → **Tamaño de pantalla → 50%** la reduces de golpe a la mitad del tamaño del vídeo.

Pulsa `1` · `2` · `3` · `4` para cambiar la ventana al 50% · 100% · 150% · 200% del tamaño del vídeo de una vez. En los vídeos grabados en vertical, cada pulsación de `R` gira la imagen 90 grados en el sentido de las agujas del reloj, y la forma de la ventana la acompaña. También puedes girarlo con clic derecho → **Girar vídeo**.

**Elegir el tamaño de la ventana al abrir un vídeo**
Elígelo en Configuración → **General → Tamaño de ventana al reproducir**.
- **Mantener el último tamaño** (predeterminado) — el tamaño que usas siempre.
- **Ajustar al vídeo** — ajusta la ventana al tamaño original de cada vídeo. Si es mayor que la pantalla, la reduce para que quepa manteniendo la proporción.
- **Pantalla completa** — empieza en pantalla completa en cuanto se abre un vídeo.

La posición y el tamaño de la ventana se recuerdan al cerrar KPlayer, y si ese monitor se ha desconectado, la ventana se abre en una pantalla visible.

**Llenar la pantalla con un vídeo de otra proporción**
Con clic derecho → **Tamaño de pantalla → Pantalla completa (estirada)** el vídeo se estira a todo el monitor sin franjas negras. Al salir de pantalla completa vuelve a la proporción original. Si lo usas a menudo, asigna el doble clic a **Pantalla completa estirada / restaurar** en Configuración → **Ratón**.

**Dejar siempre visibles la barra superior y la barra de control, u ocultarlas del todo**
En Configuración → **General**, pon **Barra de título** (la barra superior) y **Barra de control** cada una en **Ocultar automáticamente** (2, 1, 0,5 o 0,3 segundos; 2 por defecto), **No mostrar nunca** o **Mostrar siempre**. Las barras no desaparecen mientras el ratón está sobre ellas. Elige **Mostrar siempre** para tener a la vista el nombre de la carpeta y el tiempo de reproducción, o **No mostrar nunca** para ver solo el vídeo aunque muevas el ratón. Los avisos como el volumen y la velocidad siguen apareciendo con No mostrar nunca.
Con Ocultar automáticamente, al desplazarte con teclas como `←` `→` las dos barras aparecen un momento con la posición actual, sin necesidad de mover el ratón.

**Controlar la reproducción con las teclas multimedia del teclado**
Las teclas de reproducir/pausa, detener, pista siguiente y pista anterior de tu teclado funcionan de inmediato, incluso mientras miras la ventana de otro programa. Detener para la reproducción y vuelve al principio. La ventana emergente del volumen muestra el nombre del archivo en reproducción.

**Igualar el volumen que cambia de un vídeo a otro**
La **normalización de volumen** está activada por defecto: sube los diálogos bajos y reduce los efectos fuertes. Para reducir más la diferencia, pon Configuración → **Audio → Intensidad de normalización** en **Alta**; para oír el sonido original, pon **Usar normalización de volumen** en **Desactivado**. El volumen al iniciar se define en **Volumen predeterminado**.
Si subes el volumen mientras está silenciado, el silencio se quita automáticamente.

**Enviar el sonido a otros altavoces o auriculares**
Elige un dispositivo en Configuración → **Audio → Dispositivo de salida** y el sonido cambia al instante. El valor predeterminado es **Automático**, que sigue el dispositivo predeterminado de Windows.

**Desplazarse con la rueda en lugar de cambiar el volumen (cambiar las acciones del ratón)**
En Configuración → **Ratón**, elige una función para Clic simple botón izquierdo, Doble clic botón izquierdo, Clic botón central, Rueda arriba, Rueda abajo, Botón Atrás y Botón Adelante. Por ejemplo, pon la rueda en **Avanzar / Retroceder**, el clic simple en **Reproducir/Pausa** y el botón central en **Reproducir siguiente archivo**.

**Usar las teclas a las que estás acostumbrado**
En Configuración → **Atajos**, haz clic en el cuadro de tecla junto a la acción que quieras cambiar y pulsa la tecla (o combinación de teclas). `Esc` cancela y `Backspace` restaura la tecla predeterminada de esa acción. Si otra acción ya usa la tecla, KPlayer te avisa y no la cambia. También puedes asignar teclas a **Lista de reproducción**, **Configuración** y **Siempre visible**, que no tienen tecla por defecto. La tecla que mantienes pulsada para cambiar el tamaño de la ventana conservando la proporción (`Shift` · `Ctrl` · `Alt`) también se elige en esta tarjeta, en **Redimensionar manteniendo la proporción**. Los atajos predeterminados son:

| Tecla | Acción |
|---|---|
| `Space` | Reproducir/Pausa |
| `Enter` | Pantalla completa (`ESC` para salir) |
| `←` / `→` | Retroceder 5 s / Avanzar 5 s |
| `Ctrl+←` / `Ctrl+→` | Capítulo anterior / Capítulo siguiente |
| `,` / `.` | Fotograma anterior / Fotograma siguiente |
| `↑` / `↓` | Volumen +5 / −5 |
| `M` | Silencio |
| `Page Up` / `Page Down` | Archivo anterior / Archivo siguiente |
| `V` | Mostrar/ocultar subtítulos |
| `J` / `Shift+J` | Siguiente pista de subtítulos / Pista de subtítulos anterior |
| `S` | Captura de pantalla |
| `X` / `C` | Reducir / Aumentar la velocidad (según el paso de velocidad) |
| `Z` | Velocidad 1.0x |
| `[` / `]` / `\` | Establecer inicio / fin A-B / Quitar repetición A-B |
| `Ctrl+[` / `Ctrl+]` | Inicio / Fin A-B −1 fotograma |
| `Alt+[` / `Alt+]` | Inicio / Fin A-B +1 fotograma |
| `1` / `2` / `3` / `4` | Tamaño de pantalla 50% / 100% / 150% / 200% |
| `R` | Girar vídeo |
| `Ctrl+O` | Abrir archivo |
| `Delete` | Enviar a la Papelera el archivo en reproducción (fijo) |
| `TAB` | Panel de información (fijo) |
| Teclas multimedia | Reproducir/pausa · detener · siguiente · anterior (fijas) |

**Crear atajos que avancen la cantidad que quieras**
En Configuración → **Atajos**, pasa el ratón por las filas **Retroceder 5 s** · **Avanzar 5 s** · **Volumen -5** · **Volumen +5** · **Reducir la velocidad** · **Aumentar la velocidad** y aparece **+**. Haz clic para añadir una fila y define la cantidad y la tecla. Por ejemplo, puedes asignar avanzar 30 segundos a `Shift+→` y volumen +2 a `0`. Las filas añadidas se quitan con **×**.

**Ver los datos del archivo (códec, resolución, tasa de bits)**
Pulsa `TAB` durante la reproducción para ver en una sola pantalla el nombre, el formato y el tamaño del archivo, el códec de vídeo, la resolución y los fotogramas por segundo, si se usa decodificación por hardware, el códec de audio, los canales y la frecuencia de muestreo, la pista de subtítulos y el volumen. Se actualiza cada segundo; pulsa `TAB` otra vez para cerrarlo.

**Abrir los archivos de vídeo con KPlayer al hacer doble clic**
En Configuración → **Asociaciones**, marca las extensiones que quieras. **Tipos principales** marca solo los formatos más usados y **Seleccionar todo** marca los 38; cada extensión se registra en cuanto la marcas. Los archivos registrados por KPlayer reciben un icono propio de su extensión.
En Windows 10 y 11 tienes que elegir tú mismo la aplicación predeterminada, así que junto a las extensiones cuya aplicación predeterminada es otro programa aparece la marca **[Sin aplicar]**. Haz clic en esa marca para abrir directamente el selector de aplicaciones predeterminadas de Windows y elige KPlayer. Con **Abrir la configuración de aplicaciones predeterminadas de Windows** abres la configuración de Windows para cambiarlas todas a la vez.
- Si mueves la carpeta portátil a otro lugar, las asociaciones se ajustan a la nueva ubicación la próxima vez que ejecutes KPlayer.
- Al desinstalar la versión instalada, todas las asociaciones que registró KPlayer vuelven a su estado anterior.

**Restablecer la configuración**
Pulsa **Restablecer** abajo a la izquierda de la ventana de configuración para devolver todos los ajustes, los atajos y las acciones del ratón a sus valores predeterminados. El idioma de la interfaz y las asociaciones de archivos no cambian.

**Ajustar la salida de vídeo a tu tarjeta gráfica**
En Configuración → **Vídeo**, elige **Decodificación por hardware** (Automático (seguro) / Automático / No usar), **Controlador de salida**, **API gráfica** (Automático / Direct3D 11 / OpenGL / Vulkan), **Sincronización de pantalla**, **Escalador** y **Desentrelazado**. En la mayoría de los casos, los valores predeterminados son los mejores. Los ajustes de esta tarjeta se aplican la próxima vez que inicies KPlayer (la superresolución se aplica al instante).

**Ver con nitidez vídeos pequeños en una ventana grande (superresolución)**
Si tienes gráficos NVIDIA RTX o Intel, elige tu tarjeta gráfica en Configuración → **Vídeo → Superresolución (VSR)**. Cuando el vídeo es más pequeño que la ventana, se amplía con nitidez al tamaño de la ventana, hasta 4×. La función correspondiente también debe estar activada en la configuración del controlador gráfico (en NVIDIA, «RTX Video Enhancement» en el panel de control). El panel de información de `TAB` muestra si está activa.

## Configuración

Los ajustes se cambian en las tarjetas de la ventana de configuración y se guardan al instante (la tarjeta **Vídeo**, salvo la superresolución, se aplica al reiniciar).

| Tarjeta | Elemento | Predeterminado |
|---|---|---|
| General | Modo de repetición · Reproducción aleatoria | Sin repetición · Desactivado |
| | Guardar lista · Reanudar donde lo dejaste | Lista + último archivo · Activado |
| | Mantener la velocidad de reproducción · Paso de velocidad | Desactivado · 0.1x |
| | Añadir archivos de la carpeta | Solo archivos relacionados |
| | Si ya se está ejecutando | Reproducir en la instancia abierta |
| | Captura de pantalla (carpeta · formato) | Escritorio · JPG |
| | Tamaño de ventana al reproducir · Siempre visible | Mantener el último tamaño · Desactivado |
| | Vista previa en la barra de progreso | Activado |
| | Barra de título · Barra de control | Ocultar automáticamente 2 s · Ocultar automáticamente 2 s |
| | Idioma | Sistema (formato regional de Windows) |
| Vídeo | Decodificación por hardware · Controlador de salida · API gráfica · Sincronización de pantalla · Escalador · Desentrelazado | Automático (seguro) · Alta calidad · Automático · Remuestreo de pantalla · Lanczos · Automático |
| | Superresolución (VSR) | No usar |
| Audio | Dispositivo de salida · Volumen predeterminado | Automático · 100 |
| | Usar normalización de volumen · Intensidad de normalización | Activado · Media |
| Subtítulos | Mostrar subtítulos de forma predeterminada · Carga automática de subtítulos externos | Activado · Que contengan el nombre del vídeo |
| | Idiomas de subtítulos preferidos | Idioma de la interfaz + inglés |
| | Fuente · Negrita | (Predeterminado) · Desactivado |
| | Subtítulos (tamaño · color del texto) | 55 · Blanco |
| | Contorno (grosor · color) · Sombra | 3 · Negro · 0 |
| | Posición (posición vertical · alineación) | 100 · Centro |
| | Preferir el estilo del archivo de subtítulos | Desactivado |
| | Subtítulos automáticos · Traducir a | Desactivado · No traducir |
| Asociaciones | Registro por extensión · Selector de aplicaciones predeterminadas | El instalador registra los tipos principales |
| Atajos | Teclas de 36 acciones · tus propias teclas de avance, volumen y velocidad · Redimensionar manteniendo la proporción | Tabla anterior · Shift + arrastrar |
| Ratón | Clic simple · Doble clic · Botón central · Rueda arriba/abajo · Botón Atrás/Adelante | No hacer nada · Pantalla completa / restaurar · No hacer nada · Subir volumen / Bajar volumen · No hacer nada |

La configuración y la lista de reproducción se guardan en la misma carpeta que el programa, así que si mueves la carpeta portátil entera, se van con ella. La ventana de configuración es siempre oscura, como el reproductor.

El idioma de la interfaz sigue al principio el formato regional de Windows; cámbialo en Configuración → **General → Idioma** y se aplica al instante. Los idiomas disponibles son coreano, inglés, alemán, japonés, francés, chino (simplificado y tradicional), neerlandés, sueco, danés, noruego, español, italiano, portugués (Brasil y Portugal), árabe, polaco, turco, indonesio, vietnamita, hindi, ruso y tailandés; los demás idiomas se muestran en inglés.

## Requisitos

- Windows 10 o Windows 11, **64 bits**
- macOS 11 o posterior (Apple silicon · Intel)
- No hay que instalar códecs ni otros componentes.
- Los subtítulos automáticos necesitan conexión a Internet para descargar una vez los archivos de datos (2,4 GB) y, en Windows, una CPU compatible con AVX2. La traducción necesita conexión a Internet y una cuenta de ChatGPT.

## Actualizaciones

KPlayer **no** se actualiza solo. Al iniciarse comprueba si hay una versión nueva y muestra un aviso; si decides descargarla, se abre la página de descarga y el programa se cierra. Las versiones nuevas se publican manualmente tras una verificación interna y se anuncian en la [página de KPlayer](https://kilho.net/kplayer). Consulta el [aviso sobre la política de actualizaciones](https://en.kilho.net/archives/notice/2940).

## Licencia

El programa KPlayer es **Freeware**. Úsalo gratis y sin restricciones donde quieras — en casa, en el trabajo, en escuelas y en organismos públicos — y redistribúyelo libremente en cualquier lugar.

Los componentes de código abierto utilizados, incluido el motor de reproducción libmpv (LGPL), y sus licencias pueden consultarse en Configuración → **Acerca de**.

## Enlaces

- Sitio web: <https://kilho.net/kplayer>
- Foro: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
