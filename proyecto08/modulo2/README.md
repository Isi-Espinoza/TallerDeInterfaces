# Proyecto 08 | Módulo 02 — Arrecife, Palmeras y Tortuga: WebAR por Marcador

Este repositorio contiene la documentación y el desarrollo del Módulo 02 del proyecto 08 para el **Taller de Interfaces** (por Isidora Belén Espinoza Lillo).

## Descripción del Proyecto

"Arrecife, Palmeras y Tortuga" es una experiencia de realidad aumentada en tiempo real para la web desarrollada con AR.js y Three.js que reconoce una fotografía de tortuga bebé en la arena para desplegar el modelo 3D de una tortuga marina nadando sobre un arrecife tropical con corales y palmeras, con alternativa de vista previa sin cámara.

- **Mecánica de interacción:** El usuario entra desde una portada de inicio que informa los permisos de cámara, presiona **Iniciar** para activar la vista AR y enfoca el marcador generado (`pattern-tortuga.patt`) con buena luz para desplegar y anclar la escena 3D en tiempo real.
- **Funcionamiento y controles:** Incluye indicador de estado de detección (con cambio de color verde al detectar el marcador), tarjeta desplegable de **Ficha** (*Entorno Tropical Marino*) activa al iniciar, botones agrupados para alternar **Simulación sin cámara** y **Pausar simulación** / **Reanudar simulación**, y guía inferior de uso.
- **Propósito y justificación:** Explorar la realidad aumentada basada en marcadores de imagen en el navegador web, combinando reconocimiento visual en vivo con modelado 3D procedural y una interfaz HUD limpia y responsiva.

## Instrucciones de uso

1. **Abrir el prototipo:** Acceda a la aplicación web desplegada o abra la interfaz contenida en `webinteractiva/` (`index.html`) en un navegador moderno.
2. **Revisar portada e iniciar:** Lea la descripción del proyecto y el aviso sobre permisos de cámara, y presione **Iniciar** para que el navegador solicite acceso a la cámara.
3. **Detectar el marcador:** Otorgue permisos de cámara y muestre el marcador de la fotografía (`pattern-tortuga.patt`) con buena iluminación para activar el arrecife, las palmeras y la tortuga en 3D.
4. **Interactuar con la interfaz:** Use **Ficha** para mostrar u ocultar la descripción del entorno tropical, **Simulación sin cámara** para visualizar el modelo 3D directamente sin usar la cámara, y **Pausar simulación** / **Reanudar simulación** para detener o reanudar el movimiento.

## Estructura del Repositorio

- `webinteractiva/` : Contiene la aplicación web interactiva (`index.html`), su portada de inicio, interfaz HUD, lógica de detección por marcador con AR.js y escena 3D con A-Frame y Three.js (junto con `pattern-tortuga.patt`).
- `registrovideo/` : Carpeta que almacena el registro audiovisual de demostración (`registrovideomodulo2.mp4`) en formato horizontal 16:9, mostrando el funcionamiento del prototipo y la interacción en tiempo real.

## Tecnologías y Recursos

- **Realidad Aumentada y Detección de Marcadores:** A-Frame y AR.js (`detectionMode: mono` y marcador de patrón `pattern-tortuga.patt`) para el rastreo en tiempo real desde la cámara web, con respaldo de visualización sin cámara.
- **Gráficos 3D y Entorno Web:** HTML5, CSS3, JavaScript y Three.js (`tortuga-tropical`) para el modelado y animación de la tortuga marina, el arrecife con corales y las palmeras tropicales, junto con una interfaz HUD a pantalla completa.
- **Registro Audiovisual y Despliegue:** Edición de video en Clipchamp (exportación en 16:9 / MP4) y publicación en repositorio Git (con implementación web verificada en navegador).
