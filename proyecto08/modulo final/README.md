# Proyecto 08 | Módulo Final — El Redescubrimiento del Carménère

Este repositorio contiene la documentación y el desarrollo del Módulo Final del proyecto 08 para el **Taller de Interfaces**.

## Descripción del Proyecto

"El Redescubrimiento del Carménère" es una experiencia web interactiva en tiempo real que narra la llegada, confusión histórica con el *Merlot*, reconocimiento ampelográfico de 1994 y presencia territorial actual de la cepa en Chile, combinando escenas 3D, cápsulas informativas, mapa de valles y control gestual con alternativa de ratón o pantalla táctil.

* **Mecánica de interacción:** El usuario desplaza el puntero con el dedo índice o el cursor, activa cápsulas, hitos o fichas mediante pellizco estable (o clic) y cambia entre etapas del recorrido deslizando la palma o usando controles directos.
* **Funcionamiento y controles:** Permite avanzar por cuatro hitos —tres etapas narrativas con escenas 3D interactivas y cápsulas desplegables (*Origen y Llegada*, *El Enigma en la Viña* y *El Redescubrimiento*), más un cuarto hito territorial (*Viñas en Chile*)— y explorar fichas de 12 viñas en 6 valles de las regiones V a VII (suelo, perfil varietal, aporte al valle, clima, manejo en viñedo, lectura en copa y dato clave).
* **Propósito y justificación:** Acercar el patrimonio vitivinícola chileno y la historia real del *Carménère* mediante una interfaz visual sobria y multimodal que articula memoria histórica, representación 3D y lectura geográfica.

## Instrucciones de uso

1. **Abrir el prototipo:** Acceda a la aplicación web desplegada o abra la interfaz contenida en `webinteractiva/` (`index.html`) en un navegador moderno.
2. **Seleccione el modo de control:** En el modal inicial, elija **Iniciar Cámara** (otorgando permisos de cámara web para el seguimiento con MediaPipe Hands) o utilice el cursor / pantalla táctil si prefiere operar de forma directa.
3. **Recorrer los hitos y escenas 3D:** Navegue por las etapas cronológicas desde *~1850–1851* y *Siglo XIX–XX / 1990* hasta el *24 de noviembre de 1994*, interactuando con las escenas 3D y desplegando las cápsulas informativas de cada hito.
4. **Explorar el territorio vitivinícola:** En el hito de *Viñas en Chile*, seleccione un valle o viña en el mapa (Aconcagua, Maipo, Cachapoal, Colchagua, Curicó y Maule) mediante pellizco o clic para revisar su ficha técnica y territorial.

## Estructura del Repositorio

* `webinteractiva/`: Contiene la aplicación web interactiva (`index.html`), sus escenas 3D, el mapa territorial de valles y viñas, la interfaz, el modal de permisos/modo de control y la lógica de gestos.
* `registrovideo/`: Carpeta que almacena el registro audiovisual de demostración (`registrovideomodulofinal.mp4`) en formato horizontal 16:9, mostrando a pantalla completa la navegación gestual con la mano y el recorrido por los hitos en tiempo real.
* `lamina/`: Contiene la lámina informativa de síntesis del proyecto (`lamina-proyecto.html`) con su estructura cronológica, interacción, recorrido territorial y sistema visual.

## Tecnologías y Recursos

* **Visión por Computadora e Interacción:** MediaPipe Hands para la detección y seguimiento en tiempo real de los puntos de referencia de la mano desde la cámara web, con respaldo de interacción por ratón y pantalla táctil.
* **Gráficos 3D y Entorno Web:** HTML5, CSS3, JavaScript y Three.js para el renderizado de escenas 3D, transiciones entre hitos, cápsulas interactivas y mapa territorial en el navegador.
* **Registro Audiovisual, Lámina y Despliegue:** Grabación de pantalla a pantalla completa y edición de video en Clipchamp (exportación en 16:9 / MP4), composición de lámina informativa en HTML/CSS (con tipografías *Cormorant Garamond* y *Plus Jakarta Sans* y paleta burdeos/vino con acentos oro arena y champaña) y publicación en repositorio Git.
