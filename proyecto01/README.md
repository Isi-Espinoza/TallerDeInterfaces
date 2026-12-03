# Proyecto 01 | Lámina de Interfaz & Simulador — Cafetera Frigidaire

Este repositorio contiene la documentación y el desarrollo completo del proyecto 01 de análisis de interfaz y simulación para el **Taller de Interfaces**.

## Descripción del Proyecto

"Lámina de Interfaz & Simulador — Cafetera Frigidaire" es una experiencia interactiva para la web centrada en el desglose técnico de interfaz (HMI) y la simulación operativa de una cafetera Frigidaire (Dosis Directa / Espresso Compacta).

* **Análisis de interfaz (Inputs y Outputs):** Desglosa los componentes de entrada (depósito de agua graduado, botonera de control de 3 botones, palanca de seguro/bloqueo, portafiltro extraíble y cable de alimentación eléctrica) y los sistemas de salida (sonido del motor/bomba, retroiluminación LED, extracción de café líquido y aroma y vapor caliente) conectándolos mediante líneas SVG dinámicas sobre un diagrama vectorial central de la cafetera.
* **Simulación interactiva:** Permite probar el comportamiento operativo del equipo mediante red eléctrica de 220V, encendido con botón Power, control de nivel de agua (0–500 ml), enclavamientos de portafiltro y palanca de bloqueo, calentamiento de caldera hacia 92°C, extracción de carga corta (Short, 40 ml) y carga larga (Long, 110 ml), retroalimentación sonora de bomba mediante Web Audio API y vaciado de taza.
* **Exportación y lectura técnica:** Incluye una franja de clasificación de tipologías de conexión, una secuencia interactiva de uso de 6 pasos y exportación en alta resolución a PNG (`html2canvas`) de la lámina completa.

## Estructura del Repositorio

* `laminainterfaz/` : Contiene la aplicación web principal (`index.html`) con la lámina técnica, el diagrama SVG con conectores dinámicos y el simulador interactivo.
* `laminapng/` : Carpeta destinada a almacenar las exportaciones y capturas en imagen (`.png`) de la lámina técnica.

## Tecnologías y Recursos

* **Lenguajes y entorno:** HTML5, CSS3 y JavaScript para la interfaz de una sola vista, lógica de simulación y trazado dinámico de conexiones SVG.
* **Síntesis y exportación:** Web Audio API para la simulación acústica de la bomba y `html2canvas` para la exportación en PNG de la lámina completa.
