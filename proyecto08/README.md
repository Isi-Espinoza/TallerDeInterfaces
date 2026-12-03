# Proyecto 08 | Experiencias Interactivas

Este repositorio contiene la documentación general y el desarrollo integral del proyecto 08 para el **Taller de Interfaces**, articulando tres módulos formativos y un módulo final en torno a la **interacción en tiempo real**, los **gráficos 3D** en la web y la **comunicación visual**.

## Descripción del Proyecto

El Proyecto 08 reúne cuatro experiencias web interactivas desarrolladas para el navegador que exploran distintas modalidades de interacción espacial y visual: control gestual con cámara web y ratón en un sistema orbital, realidad aumentada basada en marcador con respaldo sin cámara, recorrido en una Gran Sala museográfica 3D y un cierre narrativo y territorial dedicado al *Carménère* en Chile.

* **Mecánica de interacción:** Cada módulo propone formas de exploración adaptadas a su escena y contenido, combinando seguimiento gestual mediante cámara web (con alternativa de cursor, ratón o pantalla táctil), detección de marcador de patrón, desplazamiento por la sala y selección directa de hitos, estaciones o fichas.
* **Funcionamiento y controles:** Integra los cuatro subproyectos independientes —**Módulo 01: Interacción Natural** (*Planeta Orbital*), **Módulo 02: WebAR por Marcador** (*Arrecife, Palmeras y Tortuga*), **Módulo 03: Noche en el Museo 3D** (*Aves, los últimos dinosaurios*) y **Módulo Final** (*El Redescubrimiento del Carménère*)—, cada uno con su interfaz HUD, controles específicos y registro audiovisual o lámina de síntesis.
* **Propósito y justificación:** Experimentar y consolidar competencias del Taller de Interfaces en interfaces naturales de usuario (NUI), WebAR, entornos 3D navegables y narrativas interactivas, articulando código en tiempo real, diseño visual sobrio y documentación estructurada.

## Instrucciones de uso

1. **Explorar las carpetas de módulos:** Ingrese a la carpeta `proyecto08/` y seleccione el módulo que desee revisar (`módulo1/`, `módulo2/`, `módulo3/` o `módulo final/`) junto con su respectivo `README.md`.
2. **Abrir las aplicaciones web:** Acceda a la versión desplegada o abra el archivo `index.html` dentro de la carpeta `webinteractiva/` de cada módulo en un navegador web moderno (o ábralo en el navegador del celular cuando corresponda para vivir el entorno 3D de forma inmersiva).
3. **Configurar permisos o modos de control:** En los módulos que utilizan cámara web (`módulo1` y `módulo final`), elija iniciar la cámara otorgando permisos o utilice el modo de ratón / cursor / pantalla táctil; en `módulo2`, active la cámara y enfoque `pattern-tortuga.patt` o use la vista sin cámara; en `módulo3`, ingrese desde la portada y desplácese por la sala.
4. **Revisar documentación y registros:** Consulte el `README.md` de cada subproyecto para conocer sus controles detallados, y revise los videos de demostración en `registrovideo/` o la lámina informativa (`lamina/`) del módulo final.

## Estructura del Repositorio

* `módulo1/`: Subproyecto de interacción natural (*Planeta Orbital*) con su aplicación en `webinteractiva/`, registro de video en `registrovideo/` y documentación propia.
* `módulo2/`: Subproyecto de realidad aumentada por marcador (*Arrecife, Palmeras y Tortuga*) con su aplicación y patrón en `webinteractiva/`, registro de video en `registrovideo/` y documentación propia.
* `módulo3/`: Subproyecto de entorno 3D museográfico (*Aves, los últimos dinosaurios*) con su aplicación en `webinteractiva/`, registro de video en `registrovideo/` y documentación propia.
* `módulo final/`: Subproyecto final (*El Redescubrimiento del Carménère*) con su aplicación interactiva en `webinteractiva/`, lámina informativa en `lamina/`, registro de video en `registrovideo/`, documentación propia y su `README.md` correspondiente.

## Tecnologías y Recursos

* **Gráficos 3D, WebAR y Visión por Computadora:** HTML5, CSS3, JavaScript, Three.js, A-Frame, AR.js (con marcador `pattern-tortuga.patt`) y MediaPipe Hands, con respaldos de interacción por ratón, cursor, teclado o vista sin cámara.
* **Diseño de Interfaz y Visualización:** Interfaces HUD a pantalla completa, escenas 3D interactivas, mapas territoriales, fichas informativas y composiciones visuales con paletas temáticas y tipografías web.
* **Producción Audiovisual y Control de Versiones:** Edición de registros de demostración en Clipchamp (16:9 / MP4) y organización del código y documentación en Git / GitHub.
