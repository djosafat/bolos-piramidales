# Bolos Piramidales 3.8

Juego 3D de demolición por niveles. Toca cualquier punto del escenario para disparar desde el cañón. La misión consiste en vaciar todas las plataformas de objetos móviles, dentro del límite de tiros.

## Novedades

- Versión 3.8: campaña de 101 niveles. Después de superar el último nivel se presenta el mensaje final y los créditos de David J. Santana con ayuda de ChatGpt 2026, con la posibilidad de volver al nivel 1. Los explosivos son cubos con una imagen de bomba original en todas sus caras y su cantidad está limitada a cinco. En el fondo aparece progresivamente la palabra Destrucción: D en el nivel 10, una letra adicional cada diez niveles y la palabra completa en el nivel 101.

- Versión 3.7: se eliminan las columnas negras que eran obstáculos sobre las plataformas (tanto su imagen como su colisión); las columnas de soporte permanecen. El fondo, la niebla y el suelo cambian de color cada diez niveles, con una paleta que se mantiene durante la campaña. Se conservan los diseños de los escenarios, alturas, cantidad de bloques, tiros y comodines.

- Versión 3.6: plataformas de menor altura, con una diferencia de 0.65 unidades entre pisos en lugar de 2.15; la altura máxima de las plataformas de cuatro pisos baja de 10.05 a 5.55 unidades. Un 20 % más de tiros respecto a la versión 3.5 en cada nivel, redondeando hacia arriba. Se mantiene la variedad de escenarios, la cámara y todos los comodines.

- Versión 3.5: cámara principal elevada y ligeramente más alejada del cañón. El encuadre reserva la parte inferior para el cañón y prioriza la visibilidad de las plataformas, también en orientación vertical. Se conserva el origen físico del disparo, la potencia y el resto de las reglas.

- Versión 3.4: doce familias de escenarios base, de una a cuatro terrazas a alturas distintas; plataformas rectangulares, L, T, cruz, U y quebradas. El diseño rota y se refleja al avanzar ciclos. Cada plataforma tiene colisiones compuestas y su propia superficie de objetivo. El misil tiene el doble de impulso de la versión anterior, sin cambiar su trayectoria, radio de contacto, duración ni recompensas. Las plataformas y columnas siguen siendo obstáculos fijos.

- Versión 3.3: misil con un cuerpo 60 % más grueso sin cambiar su longitud. Radio de contacto igual al de la bola normal; cada impacto reproduce el impulso normal de una bola de masa 8 y velocidad 30, considerando el peso y la inercia del bloque y calibrado al impacto medio de la simulación física. El misil no pierde velocidad ni potencia tras atravesar los objetos móviles, y conserva las reglas de ruptura por material, la duración de 0.35 s y las recompensas. Las superficies fijas pueden detenerlo.

- Versión 3.2: cohete de cuerpo cilíndrico alargado blanco, punta y aletas rojas; vuelo y sonido de 0.35 segundos nominales, con distancia adaptada a la estructura. Si impacta en una plataforma o columna, el vuelo termina antes. Conserva el alcance máximo, la penetración en bloques y las recompensas.

- Versión 3.1: misil visualmente más grande, con nariz de color, aletas y estela de fuego integrada. Sonido sintetizado de paso veloz de avión con tono descendente. La física, velocidad, alcance y recompensas se conservan.

- Recarga de 0.325 s (antes 0.65 s).
- Búmeran cada 23 tiros, misil cada 33, bomba cada 50 y súper bomba cada 100. Todos son opcionales, acumulables y consumen un tiro del nivel.
- El misil atraviesa y golpea los objetos móviles que encuentra, sin perder velocidad, hasta alcanzar una superficie fija o salir de su alcance dentro del juego. Los materiales frágiles se rompen y los bloques explosivos pueden detonar.
- Piezas rectangulares y con planta en L y T, con colisiones compuestas. Se reservan las piezas irregulares principalmente para la parte superior de las estructuras para no comprometer la estabilidad inicial.
- Three.js 0.160.0 y Cannon.js 0.6.2 integrados en el HTML. No hace falta acceder a un CDN ni instalar dependencias.

## Jugar

Abre `index.html` con un navegador moderno compatible con WebGL. En Android se recomienda la orientación horizontal. Las recompensas y récords se guardan en el almacenamiento local del navegador, cuando el navegador lo permite. El almacenamiento de archivos abiertos localmente y el de una página alojada son independientes.

## Publicar en GitHub Pages

1. Crea un repositorio público, por ejemplo `bolos-piramidales`.
2. Extrae el ZIP y sube sus archivos directamente a la raíz del repositorio (no al interior de una carpeta adicional). Conserva `index.html`, `.nojekyll` y los archivos de licencia.
3. Abre **Settings → Pages**. En la sección de publicación elige **Deploy from a branch**, la rama `main` (o la rama en que subiste los archivos) y la carpeta `/(root)`. Guarda.
4. Cuando GitHub termine el despliegue, abre el enlace que aparezca en Pages, normalmente `https://TU-USUARIO.github.io/bolos-piramidales/`.

Documentación: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Archivos

- `index.html`: juego completo, autocontenido.
- `.nojekyll`: publicación estática directa.
- `THREE-LICENSE.txt` y `CANNON-LICENSE.txt`: licencias de las bibliotecas (MIT).

No se requiere servidor de aplicaciones, compilación ni instalación de paquetes.
