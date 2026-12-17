# PEC3: Visionando el futuro con las gafas de Manovich

**Ensayo sobre dos casos de hibridación en el videojuego: *Cuphead* y *Dave the Diver***

| | |
|---|---|
| **Autor** | Máximo Martínez Bosch |
| **Asignatura** | Cultura Digital · Grado en Multimedia (UOC) |
| **Fecha** | Diciembre de 2026 |
| **Casos** | *Cuphead* (Studio MDHR, 2017) y *Dave the Diver* (MINTROCKET, 2023) |

**Índice**

1. [Planteamiento: multimedia frente a hibridación](#1-planteamiento-multimedia-frente-a-hibridación)
2. [Caso 1: *Cuphead*, el papel y la maqueta dentro del software](#2-caso-1-cuphead-el-papel-y-la-maqueta-dentro-del-software)
3. [Caso 2: *Dave the Diver*, píxeles que bucean en un mundo 3D](#3-caso-2-dave-the-diver-píxeles-que-bucean-en-un-mundo-3d)
4. [Conclusión: dos capítulos para una segunda edición](#4-conclusión-dos-capítulos-para-una-segunda-edición)
5. [Referencias](#5-referencias)
6. [Uso de la inteligencia artificial](#6-uso-de-la-inteligencia-artificial)

---

## 1. Planteamiento: multimedia frente a hibridación

En *El software toma el mando*, Lev Manovich distingue dos maneras en que el software combina medios. En la **multimedia**, varios medios comparten un mismo documento pero cada uno conserva su identidad: un texto, una foto y un vídeo puestos uno al lado del otro. En la **hibridación**, en cambio, los lenguajes y las técnicas de distintos medios se funden y dan lugar a algo nuevo que ya no es ninguno de ellos (Manovich, 2013). Para explicarlo, Manovich habla de **remezclabilidad profunda**: no se mezclan solo los contenidos, sino las técnicas, los métodos de trabajo y las formas de representar de cada medio, porque en el software todos acaban siendo datos y operaciones que se pueden combinar.

Se podría decir que cualquier videojuego ya es una hibridación, porque reúne música, sonido, programación, animación e interfaz. Pero eso es lo que define al medio. Visto con las gafas de Manovich, se parece más a la multimedia: muchos medios trabajando juntos en un mismo producto. Lo que me interesa de los dos casos que he elegido es otra cosa. Los dos **juntan dos métodos artísticos que normalmente no se mezclan**. Cuando se hace un videojuego, lo habitual es que todo tenga el mismo estilo visual. En *Cuphead* y en *Dave the Diver* no es así, y precisamente de esa mezcla sale su identidad.

Me interesan también por una razón personal: estoy desarrollando mi propio videojuego en Unity, el mismo motor con el que se hicieron los dos, así que conozco desde dentro cómo se montan estas piezas.

---

## 2. Caso 1: *Cuphead*, el papel y la maqueta dentro del software

![Combate contra Djimmi el Grande en el nivel Pyramid Peril de Cuphead](img/cuphead_djimmi.jpg)
*Combate contra Djimmi el Grande (nivel «Pyramid Peril»). Captura promocional de Steam © Studio MDHR.*

*Cuphead* es un juego de acción en 2D inspirado en los dibujos animados de los años treinta. Lo que lo hace especial es cómo está hecho: **toda la animación está dibujada a mano, en papel y lápiz**, fotograma a fotograma, como en los estudios de animación de aquella época. Una vez animado, cada dibujo se escanea y se pasa al ordenador. Allí los fotogramas se ordenan en ***sprite sheets***, imágenes que reúnen todos los fotogramas de una animación, para organizarlas mejor y optimizar memoria y espacio. Después se montan en Unity, que es donde se convierten en un juego. Es importante señalar que el software no se usó para dibujar, sino para **reunir y hacer jugable** todo lo que se hizo a mano.

A ese dibujo a mano se le suma otra técnica artesanal: **las maquetas**. Además de los fondos pintados en acuarela, algunos niveles usan maquetas reales construidas a mano (Russell, s. f.). El ejemplo que más recuerdo es el combate contra **Djimmi el Grande**, el genio de la lámpara del nivel «Pyramid Peril». Es una fase en la que el personaje va en avión y el nivel avanza en bucle, así que al fondo se ven unas **pirámides que van girando**. Según la wiki del juego, esas pirámides son maquetas en miniatura, y probablemente son un homenaje a los fondos con maquetas que los estudios Fleischer usaban en los cortos de Popeye (Cuphead Wiki, s. f.).

¿Por qué no hacerlo todo en digital? Creo que porque les encanta el arte. El videojuego es una de las formas artísticas más grandes que existen, precisamente porque puede juntar muchos medios, y no existía un juego que combinara animación hecha a mano, banda sonora de jazz y esa estética. Lo que buscaban era hacer algo que no existía.

**¿Multimedia o hibridación?** La mezcla está tan bien hecha que mucha gente no sabía que esos fondos eran maquetas. Los animadores de los años treinta ya dibujaban los fondos con mucho detalle porque eran estáticos y no había que animarlos. *Cuphead* aprovecha la misma lógica, pero cambia el dibujo por una maqueta física y le añade filtros y efectos (*shaders*) para que encaje en su mundo 2D. Aun así, si te fijas, se nota que no es dibujo. Y ahí está la clave: el resultado **parece 2D aunque esté hecho en 3D real**, y forma parte del mundo del juego sin que te saque de él. La maqueta, el lápiz y el motor de juego no están uno al lado del otro: se funden. Es un caso claro de **remezclabilidad profunda**, porque se mezclan las técnicas de cada medio: la animación tradicional, el modelismo y el software interactivo. Y de esa mezcla sale una **nueva estética híbrida** que no es ni dibujo animado ni maqueta ni videojuego clásico.

![Combate contra Beppi el Payaso en Cuphead](img/cuphead_beppi.jpg)
*Beppi el Payaso: animación dibujada a mano sobre fondo pintado. Captura promocional de Steam © Studio MDHR.*

---

## 3. Caso 2: *Dave the Diver*, píxeles que bucean en un mundo 3D

![Dave buceando en un arrecife 3D](img/dave_arrecife.jpg)
*Dave, en pixel art, buceando en un arrecife modelado en 3D. Captura promocional de Steam © MINTROCKET.*

*Dave the Diver* mezcla dos géneros: de día buceas y pescas en un agujero azul que cambia en cada inmersión, y de noche llevas un restaurante de sushi. Pero lo que me interesa es cómo se ve. El juego **fusiona el 2D con el 3D** y crea un estilo que podríamos llamar 2.5D. Dave, los peces pequeños, los personajes y sus animaciones están hechos **puramente en pixel art**. En cambio, el fondo, el relieve marino, las estructuras y todo lo que representa el mundo son **modelos 3D *low poly*** con texturas de estilo pixelado.

Según su director, Jaeho Hwang, empezaron poniendo objetos 3D en el fondo porque así el mundo se veía más profundo y más único. Más tarde hicieron también en 3D las criaturas marinas grandes, y lo más difícil fue enfrentar a un Dave en 2D con tiburones en 3D (GamingBible, 2023). Tiene sentido: los **jefes** son tan grandes y sus acciones afectan tanto al entorno que en 3D funcionan mejor. Uno de sus desarrolladores lo resume diciendo que buscaban la acción arcade del 2D con la sensación de espacio del 3D (Unity Technologies, s. f.).

![Criatura gigante en 3D frente a Dave en 2D](img/dave_criatura3d.jpg)
*Una criatura gigante modelada en 3D frente a Dave en 2D. Captura promocional de Steam © MINTROCKET.*

¿Por qué hacerlo así? Creo que sobre todo por estética. Se podría haber hecho un gran juego solo con *sprites* y un *tilemap*. Pero la cámara está en **perspectiva**, no en ortográfica, que es la que no muestra profundidad. Así, el efecto ***parallax***, en el que lo lejano se mueve más despacio que lo cercano, sale solo, gracias a que el escenario es un modelo 3D. En un juego 2D puro habría que fingirlo montando varias capas a distintas velocidades. Mientras tanto, los personajes y los animales, al ser 2D y estar todos en la misma capa, no necesitan esa profundidad: se leen con la claridad de un juego clásico.

**¿Multimedia o hibridación?** Se nota que son dos cosas distintas: el personaje es 2D y el fondo es 3D. Pero no rompe la experiencia. Al ser *low poly*, con texturas pixeladas y bien integrado, **le da al mundo más vida y profundidad**. Es otra vez **remezclabilidad profunda**: el lenguaje del pixel art y el del modelado 3D se combinan dentro del mismo espacio y la misma cámara. El resultado es paradójico. Técnicamente es un juego 3D, pero no uno de libre movimiento: **la cámara no se puede girar** y siempre mira en la misma dirección, como en un juego 2D. No es ni una cosa ni la otra, y eso es justo una **nueva estética híbrida**.

Hay que matizar que no todo el juego es híbrido. El restaurante está hecho mayoritariamente en 2D, aunque al fondo sigue apareciendo el 3D y el *parallax* funciona cuando la cámara te sigue. Los minijuegos y muchas animaciones son 2D puro, del mejor pixel art que he visto, pero ahí no hay hibridación. No lo he jugado, aunque me gustaría; lo conozco por vídeos y análisis, y en conjunto, con la gestión del restaurante, la historia y sus mecánicas, está muy pulido y es muy creativo.

![El restaurante de sushi de Dave the Diver](img/dave_restaurante.jpg)
*El restaurante, mayoritariamente en 2D. Captura promocional de Steam © MINTROCKET.*

---

## 4. Conclusión: dos capítulos para una segunda edición

Si Manovich reescribiera hoy *El software toma el mando*, *Cuphead* y *Dave the Diver* tendrían sitio en el capítulo de la hibridación. Ninguno de los dos se limita a poner medios uno al lado del otro, que sería multimedia: los funden hasta que el resultado ya no es ninguno de ellos. *Cuphead* parece 2D, pero detrás de algunos niveles hay maquetas reales que se integran en el juego. *Dave the Diver* es un mundo 3D que se juega como uno 2D, con *sprites* de pixel art que viven en un espacio con perspectiva. En los dos casos el software es el lugar donde se encuentran técnicas de medios muy distintos: el papel y el lápiz, la maqueta, el pixel art y el modelado 3D. Eso es la **remezclabilidad profunda** de la que habla Manovich, y de ella sale una **nueva estética híbrida**.

Además, amplían lo que él describía. Sus ejemplos venían sobre todo del diseño y los gráficos animados. Aquí la hibridación llega a técnicas artesanales y a estéticas del pasado, como la animación de los años treinta o el pixel art, y lo hace en productos que juega mucha gente, no solo en obras de vanguardia.

---

## 5. Referencias

- Manovich, L. (2013). *El software toma el mando*. Editorial UOC.
- Cuphead Wiki. (s. f.). *Djimmi The Great*. Fandom. https://cuphead.fandom.com/wiki/Djimmi_The_Great
- Russell, C. (s. f.). *Cuphead backgrounds* [Portafolio]. https://caitrussell.com/ch-bgs.html
- GamingBible. (2023, 3 de noviembre). *Dave the Diver game director interview*. https://www.gamingbible.com/features/dave-the-diver-game-director-interview-338705-20231103
- Unity Technologies. (s. f.). *Dave the Diver* [Caso de estudio]. https://unity.com/resources/dave-diver
- Software Engineering Daily. (2024, 9 de abril). *Developing Dave the Diver with Jaeho Hwang and Minsuk Cha*. https://softwareengineeringdaily.com/2024/04/09/developing-dave-the-diver-with-jaeho-hwang-and-minsuk-cha
- Studio MDHR. (2017). *Cuphead* [Videojuego]. https://store.steampowered.com/app/268910/Cuphead/
- MINTROCKET. (2023). *Dave the Diver* [Videojuego]. https://store.steampowered.com/app/1868140/DAVE_THE_DIVER/
- Anthropic. (2026). *Claude* (versión Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai. Uso detallado en el apartado 6.

---

## 6. Uso de la inteligencia artificial

En este trabajo he usado **Claude** (Anthropic, versión Opus 5.5) el 17 de diciembre de 2026, como pide la guía de la Biblioteca de la UOC sobre cómo citar la IA. Las ideas, la elección de los casos, el análisis y las opiniones son míos: los expliqué de viva voz respondiendo a preguntas sobre cada juego. La IA se usó para:

- **Transcribir y redactar** mis explicaciones orales en un texto ordenado y corregido, incluida la conclusión, que se redactó a partir de mis respuestas y que revisé y aprobé.
- **Documentación**: buscar y comprobar fuentes (por ejemplo, el nombre del jefe y del nivel de *Cuphead*, o las declaraciones del director de *Dave the Diver*) y seleccionar las imágenes.
- **Maquetación** en Markdown y preparación del repositorio.

El detalle está en [USO_IA.md](USO_IA.md).

---

**Licencia**: el texto de este ensayo se publica bajo licencia [Creative Commons Atribución-CompartirIgual 4.0 (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.es). Las imágenes son capturas promocionales de las páginas oficiales de Steam, propiedad de Studio MDHR y MINTROCKET, y se incluyen como cita con fines educativos; no están cubiertas por esa licencia.
