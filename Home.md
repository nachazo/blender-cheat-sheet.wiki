Utilizaré esta wiki para toma ciertos apuntes.
Lo interesante aquí es:

- El **_cheatsheet_**: https://raw.githubusercontent.com/nachazo/blender-cheat-sheet/main/blender-cheat-sheet.pdf
- El **listado de recursos gratuitos**: https://github.com/nachazo/blender-cheat-sheet/wiki/Recursos-gratuitos

## Anotaciones, trucos, posibles cambios a futuro para cheatsheet etc

- Correcciones/añadidos
  - Corregir: en pág 2, en "Merge Base Names" añadir que hay que marcar "Auto Rename/Replace".
  - `ALT` + `R`: Resetea la posición de un objeto (por ejemplo, al importar un asset).
- Shaders
  - `M` en un nodo de Shader: Activa/desactiva el nodo!
  - En shading, cambia la unión de salida principal entre nodos pulsándolos con `CTRL` + `SHIFT` + `L`🖱
  - Añadir/insistir en uso del nodo de Shader "ambient occlusion" para añadir detalles (con noise texture, otras texturas en mix, etc): https://www.youtube.com/watch?v=42K8Hc3fbtA
  - Nodo "Mussgrave", "Noise" o Grandient" Texture para usarlo como mapa automático de Factor en "mix" de texturas (con Text. Coordinate y UV controlas la pos.).
  - Mezclar texturas usando máscara: https://i.ibb.co/Y0TDm0G/mezclar-texturas-con-mascara.png
  - `CTRL` + `SHIFT` + 🖱: Conecta el nodo actual al Material Output.
- Otros
  - `ALT` + `P` → _Clear parent and keep transformation_: Elimina el manejador en objetos importados.
  - Si mueves pulsando `CTRL`, el objeto se pega a los cuadrados de la rejilla (grid).
  - Hacer suelo sencillo: Divisiones + Displacement, "New texture" -> Cloud.
  - Pulsar `G` para mover y luego `B` para seleccionar un punto "base" (cara, vértice...): ahora puedes mover en un plano de forma sencilla ([video](https://www.youtube.com/watch?v=UKFNTKIoad8)).
  - `SHIFT` + `R`: Repite la última acción.

### Videos con procedimientos:
- Shaders/texturas
  - Añadir decals pintando con textura: https://www.youtube.com/watch?v=ilaD-V8R1gI
  - Uso de displacement para generar decoraciones/patrones: https://www.youtube.com/watch?v=iv4ka8uax6A
  - Evitar repetición excesiva en texturas tileadas (interesante uso de voronoi y UV): https://www.youtube.com/watch?v=o0Mc8fjSAA0
  - En 4.3: `Gabor Texture` (como sustituto de voronoi).
  - Uso sencillo de varios UV maps en un shader en un solo objeto: https://www.youtube.com/watch?v=JArsx558uCw
  - ⭐ Técnicas básicas con texturas/shaders (variación de tiles, suciedad, displacement fácil): https://www.youtube.com/watch?v=MOb8_uumaFw
  - Cosas aleatorias en Shaders con nodos (_Object info ➝ Random y Color Ramp_): https://www.youtube.com/watch?v=h-TUsG9-hTA
  - Con una sola imagen/textura, hacer PBR con nodos: https://www.youtube.com/watch?v=fJgO1hJsXdQ
  - https://www.youtube.com/watch?v=y9_dnFhIgrA
    1. Usar nodo `Voronoi Texture` para romper el tiling (repetición).
    2. Usar nodo `Bevel` en "Normal" para unión en bordes.
    3. Nodo `Camera Data` para utilizar como factor de mezcla en función de distancia de la cámara ([otro uso](https://www.youtube.com/watch?v=JcK9nu4UO7w)).
    4. Nodo `Ambient Oclussion`.
    5. Utilizar `Sheen` de BSDF para añadir detalle de polvo.
  - https://youtu.be/BkjyyNPQp8E?si=DzUimjKUmABwgHxs&t=209: Con la misma textura, añade cambios de color/manchas.
  - https://www.youtube.com/watch?v=aUnpMrAYzGs: Otro video de técnicas de shaders/texturizado comunes.
- Modelado
  - Generar personajes con MakeHuman con poses de mixamo: https://www.youtube.com/watch?v=a6Jd6rBDk-0
  - Molduras sencillas y rápidas con perfiles: https://www.youtube.com/watch?v=96hKdsLmvK0
  - Telas rápidas: https://www.youtube.com/watch?v=cR4HPZvDwH8 (también brush sculp de telas)
- Otros
  - Uso de "lattice" en lugar de shrinkwrap (_Using the Lattice to deform high-poly meshes_): https://youtu.be/Kw-RRyAXumc?si=R6WgqEbA6ygCg6Ba&t=335
  - Uso de ivygen: https://www.youtube.com/watch?v=MVVeQD59T5g  
  - Utilizar HDRi como entorno 3D: https://www.youtube.com/watch?v=rrZiSwXoBVA
  - Algunos trucos generales: https://www.youtube.com/watch?v=bhJFQAXyLpg
  - La palabra clave `#frame` en cajas de valores se sustituye por el frame de animación, también con operadores matemáticos (`#frame/24`) ([visto aquí](https://www.youtube.com/watch?v=sxWJqMJdL04))
  - Agua realista (con Modifier ➝ Ocean, Light Path, Caustics con Area Light, Principled Volume, etc): https://www.youtube.com/watch?v=sxWJqMJdL04
  - Efecto de polvo sencillo: https://x.com/IlyasseL_/status/1835441822295875751
  - Generar modelado con brushes: https://www.youtube.com/watch?v=plgT8g7e8uo
  - Truco para hacer árboles con imágenes fijas PNG: https://www.youtube.com/watch?v=PybkJD2kr_8
  - https://www.youtube.com/watch?v=R_cn8Eoup4o
    1. Usar `Emission` en un cubo para añadir niebla/partículas.
    2. Truco para masas de árboles con 2 pngs.
  - https://www.youtube.com/watch?v=qekENc5-8aw
    1. Usar imágenes en iluminación.
    2. Truco para mejorar HDR en iluminación de skytexture de Blender.
    3. Usar `Noise Texture` para reducir repetición de texturas.
    4. Modificador `Multiresolution` te permite controlar las subdivisiones mejor.
  - Dynamic LOD / Nanite: https://www.youtube.com/watch?v=Lc2KB8tIZaM
  - `SHIFT` + `W`: "Doblar" geometría seleccioanda (https://www.tiktok.com/@aeonnect/video/7345413627404487941).
  - Generar 3D desde imagen 2D con depth map: https://www.youtube.com/watch?v=RhfskbbljiQ
  - Generar 3D desde imagen 2D con depth map generado por IA: https://www.youtube.com/watch?v=cSalVDqfo4c
  - Otro para generar 3D desde imagen, por ejemplo un fondo con una foto: https://www.youtube.com/shorts/K4KgTe4mZu8
  - Cielos, shaders por defecto y HDRIi: https://www.youtube.com/watch?v=6JW88Xtol7A

### Otros enlaces:
- Blender Shortcuts: https://hollisbrown.github.io/blendershortcuts