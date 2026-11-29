# Proyecto 03 | Sintetizador Digital e Interfaz Interactiva en Max/MSP

Este repositorio contiene la documentación y el desarrollo completo del proyecto 3 para el **Taller de Interfaces**.

## Descripción del Proyecto

Desarrollo de un sintetizador de audio digital e interfaz interactiva en tiempo real diseñado en el entorno Max/MSP. El sistema combina controles gráficos y parámetros de síntesis sonora con retroalimentación visual, priorizando la claridad operativa y la usabilidad. Funciona mediante síntesis digital interna con osciladores dedicados, operando de forma autónoma sin requerir archivos o muestras de audio externas.

## Registro del Proyecto

### Demostración en Video

[Video YouTube | Sintetizador Virtual](https://youtu.be/L7ei7VBB9Hc)

### Registro del Proceso e Interfaz

| Modo Edición | Modo Presentación |
| :---: | :---: |
| <img src="fotos/modo_edicion.jpg" alt="Interfaz en modo edición" height="320"> | <img src="fotos/modo_presentacion.png" alt="Interfaz en modo presentación" height="320"> |

* **Modo Edición:** Vista del parche de trabajo en Max/MSP durante el desarrollo y cableado de objetos.
* **Modo Presentación:** Vista limpia de la interfaz orientada al uso interactivo y control en tiempo real.

### Guía de Uso de Controles

1. **Activar motor DSP (`ezdac~`):** Haz clic en el ícono del altavoz principal para encender el procesamiento de audio en tiempo real.
2. **Control de altura (`kslider` / `live.dial`):** Pulsa teclas en el teclado virtual para notas afinadas o gira el dial para barridos continuos (*glissando*).
3. **Regulación de salida (`live.gain~`):** Desliza el atenuador maestro para controlar la amplitud sonora y evitar saturación digital.
4. **Monitoreo visual (`scope~`):** Observa el osciloscopio gráfico para visualizar en vivo los cambios en la morfología de la onda.

## Estructura del Repositorio

* **`codigosintetizador/`** : Contiene el parche principal de Max/MSP (`Sintetizador.maxpat`).
* **`fotos/`** : Registro visual de la interfaz tanto en modo edición como en modo presentación (`fotos/modo_edición.jpg`) / (`fotos/modo_presentacion.png`).
* **`videofuncionamiento/`** : Carpeta que almacena el respaldo local del video de demostración.
* **`websintetizador/`**: Contiene la aplicación web principal ( index.html) y la interfaz visual de la experiencia.

## Tecnologías y Recursos

* **Entorno de Programación:** Max/MSP para el procesamiento de señales digitales (DSP) y síntesis en tiempo real.
* **Componentes y Controles:** Objetos de interfaz gráfica, teclado virtual MIDI, osciladores de control y visualización de ondas mediante `scope~`.
