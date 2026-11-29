# Hidro-Resonador | Interfaz Sonora Tangible y Circuito Keyboard Hack

Este repositorio contiene la documentación, la lámina de presentación y el desarrollo del proyecto **Hidro-Resonador** para **Diseño de Interfaces (U2)**.

## Descripción del Proyecto

"Hidro-Resonador" es un prototipo de interfaz sonora tangible inspirado en las experiencias interactivas del Museo Interactivo Mirador (MIM), donde el contacto físico y la conductividad del agua salada reemplazan los pulsadores mecánicos convencionales para activar síntesis de audio en tiempo real.

* **Mecánica e interacción bimanual:** El usuario sostiene una esfera de papel aluminio como nodo común/masa con una mano y sumerge la yema de los dedos en cuencos con agua salada con la otra. El cuerpo humano cierra el circuito de una placa controladora extraída de un teclado USB desarmado (*Keyboard Hack*), enviando eventos de teclado (`keydown`) a la computadora.
* **Respuesta sonora y visual:** Cada canal activa una frecuencia armónica distinta en tiempo real —Cuenco 1 en `DO` (`261.63 Hz`, Pin `S1-R2` / `Shift`) y Cuenco 2 en `MI` (`329.63 Hz`, Pin `S3-R5` / `F9-F10`)— acompañada de retroalimentación visual con ondas expansivas e iluminación en tono terracota sobre la interfaz oscura.
* **Enfoque de diseño:** Explorar la relación entre materia fluida, tacto y sonido algorítmico dentro de una estética oscura (`#020617`) con acentos terracota (`#b06c43` y `#e28b54`).

## Estructura del Repositorio

* `index.html` : Contiene la aplicación web interactiva, su estética oscura con acentos terracota y la síntesis sonora en tiempo real.
* `lamina.html` : Lámina de presentación en formato panorámico (`16:9`) lista para visualizar o exportar a PDF con el concepto y el diagrama técnico de la arquitectura.
* `Lámina Botón Interactivo.png` : Imagen de la lámina de presentación del proyecto.
* `miniatura-video.png` : Captura de referencia utilizada como miniatura para el registro audiovisual de demostración.
* `fondo.jpg` : Imagen de textura de fondo utilizada en la interfaz y en la lámina.
* `fotosproceso/` : Carpeta con el registro fotográfico del proceso de armado, hackeo de teclado y pruebas del prototipo.

## Tecnologías y Recursos

* **Hardware y prototipado:** Placa encoder de teclado USB intervenida (*Keyboard Hack*), cables puente, esfera de papel aluminio y cuencos con solución de agua salada.
* **Lenguajes y entorno:** HTML5, CSS3 y JavaScript para la interfaz web, maquetación de la lámina y lógica de interacción.
* **Diseño sonoro:** Síntesis de audio algorítmica en tiempo real mediante osciladores de onda triangular (`OscillatorNode` / `GainNode` con envolvente de `1.2s`), sin depender de archivos de audio externos (`.mp3` o `.wav`).
