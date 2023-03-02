En esta sección se detallaran los pasos necesarios para poder ejecutar el juego a partir de los archivos disponibles en el repositorio de código.

## Requisitos previos

Para poder comenzar, se necesitará navegar al repositorio de GitHub donde se encuentra disponible el código fuente: https://github.com/DiegoForgan/7599-TrabajoProfesional-JuegoRoguelike. Se asume que no se cuenta con una instalación previa de Unity.

1. Contar con cuenta en [Unity](https://unity.com/). Se puede usar la licencia gratuita.
2. Descargar e instalar la aplicación **Unity Hub**.

## Build

El build podrá ser generado para sistemas operativos Windows, macOS o Linux. Se debe realizar siempre desde el sistema operativo deseado, es decir para generar un build para Linux, se deberán seguir estos pasos desde un SSOO Linux.

1. Clonar el repositorio de código citado al comienzo de la página.
2. Abrir **Unity Hub** e iniciar sesión.
3. Hacer click en Open, y navegar al repositorio. Seleccionar la carpeta `First Try Roguelike`.
4. Hacer click en el signo de advertencia:
    1. Elegir instalar editor, seleccionar la <ins>misma</ins> versión que figura reportada.
    2. Agregar a la instalación el paquete "build support" para el sistema operativo deseado.
5. Abrir el proyecto en **Unity Editor**.
6. Navegar al menú "File -> Build Settings".
7. Verificar las opciones, y hacer click en "Build"
8. Elegir la carpeta de destino, y tipear el nombre del ejecutable (sugerimos usar "Escape from NODNOL").

Cumplidos estos pasos, el sistema generará el ejecutable, una carpeta para los casos Windows y Linux, y un AppBundle para el caso de macOS.

## Ejecución

Para ejecutar el juego simplemente se debe hacer doble click en el ejecutable. No existe un requerimiento fuerte de Hardware para correrlo, tomamos los oficiales de **Unity Player** para su versión _desktop_. Los binarios de la versión _preview_ pueden descargarse del [release](https://github.com/DiegoForgan/7599-TrabajoProfesional-JuegoRoguelike/releases/tag/v0.9.1a) correspondiente en GitHub.

System [requirements](https://docs.unity3d.com/Manual/system-requirements.html#desktop):

| | _Windows_ | _macOS_ | _Linux_ |
| -- | -- | -- | -- |
| **Operating system** | Windows 7 (SP1+), Windows 10 and Windows 11 | High Sierra 10.13+ | Ubuntu 20.04, Ubuntu 18.04, and CentOS 7 |
| **CPU** | x86, x64 architecture with SSE2 instruction set support | Apple Silicon, x64 architecture with SSE2 | x64 architecture with SSE2 instruction set support |
| **Graphics** | DX10, DX11, DX12 capable | Metal capable Intel and AMD GPUs | OpenGL 3.2+, Vulkan capable |

For all operating systems, the Unity Player is supported on workstations, laptop or tablet form factors, running without emulation, container or compatibility layer.

