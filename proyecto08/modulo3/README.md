# Proyecto 08 | Módulo 03 — Noche en el Museo 3D

Este repositorio contiene la documentación y el desarrollo del Módulo 03 del proyecto 08 para el **Taller de Interfaces** (por Isidora Belén Espinoza Lillo)[cite: 27].

## Descripción del Proyecto

"Aves, los últimos dinosaurios" es una experiencia interactiva en entorno 3D en tiempo real para la web desarrollada con A-Frame y Three.js que recrea la Gran Sala de un museo bajo una cúpula de cristalería y un candelabro clásico, permitiendo recorrer tres estaciones evolutivas con fichas explicativas y controles de desplazamiento accesibles.

* **Mecánica de interacción:** El usuario ingresa desde una portada a pantalla completa sin scroll, presiona **Entrar a la Sala** para acceder al entorno 3D y puede mirar en 360° arrastrando con el mouse o desplazarse por la sala usando los botones en pantalla, el teclado (`WASD`/flechas), el mouse o los discos interactivos del piso.
* **Funcionamiento y controles:** Incluye tarjeta lateral de ficha (`Entrada Gran Sala`, `1. Terópodo`, `2. Planeadora` y `3. Buceadora`) con rasgo evolutivo destacado, botones de selección de estación, pad de desplazamiento (`↑ Adelante`, `↓ Atrás`, `← Izq`, `Der →`), discos en el piso frente a cada espécimen y guías de uso en la esquina inferior derecha (incluida la indicación para abrir la dirección en el navegador del celular y vivir el entorno 3D de forma inmersiva).
* **Propósito y justificación:** Comunicar de forma visual e interactiva la continuidad evolutiva entre los dinosaurios terópodos y las aves actuales mediante una escena 3D navegable, iluminación cálida de sala nocturna y una interfaz HUD limpia a pantalla completa.

## Instrucciones de uso

1. **Abrir el prototipo:** Acceda a la aplicación web desplegada o abra la interfaz contenida en `webinteractiva/` (`index.html`) en un navegador moderno (o abra la dirección en el navegador de su celular para una experiencia 3D inmersiva).
2. **Ingresar a la sala:** Revise la portada inicial con el resumen de las tres estaciones y presione **Entrar a la Sala**.
3. **Desplazarse y mirar en 360°:** Arrastre con el mouse para mirar en 360° y desplácese por la alfombra o la sala usando los botones de desplazamiento, `WASD`/flechas, el mouse o haciendo clic en los discos del piso.
4. **Explorar las estaciones:** Seleccione **1. Terópodo**, **2. Planeadora**, **3. Buceadora** o **Entrada Gran Sala** (y haga clic en los discos del piso) para acercar la cámara y leer la ficha anatómica, aerodinámica o adaptativa correspondiente.

## Estructura del Repositorio

* `webinteractiva/`: Contiene la aplicación web interactiva (`index.html`), su portada de inicio, interfaz HUD, lógica de desplazamiento y cámaras en A-Frame / Three.js, y las tres estaciones en escena (`espacio-1`, `espacio-2` y `espacio-3`).
* `registrovideo/`: Carpeta que almacena el registro audiovisual de demostración (`registrovideomodulo3.mp4`) en formato horizontal 16:9, mostrando el funcionamiento del prototipo y la interacción en tiempo real.

## Tecnologías y Recursos

* **Entorno 3D y Navegación:** A-Frame (`1.6.0`) y Three.js (`a-scene`, `a-camera`, `look-controls`, `wasd-controls`, `a-cursor` y raycaster en `.waypoint`) para la Gran Sala, cúpula de cristalería, candelabro, alfombra, discos de piso y desplazamiento fluido.
* **Diseño Visual e Interfaz HUD:** HTML5, CSS3 y JavaScript con tipografías `Cinzel`, `Plus Jakarta Sans` y `Space Grotesk`, paleta nocturna en tonos cálidos, terracota y dorado, y diseño a pantalla completa sin scroll.
* **Registro Audiovisual y Despliegue:** Edición de video en Clipchamp (exportación en 16:9 / MP4) y publicación en repositorio Git (con implementación verificada en navegador).
