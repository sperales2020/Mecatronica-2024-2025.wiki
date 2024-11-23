# Diario
👋 Bienvenido a mi bitácora

<div align="left">
<img width=600px src="https://github.com/user-attachments/assets/b4414298-94ab-4f0c-8bce-238f5ceff950" alt="explode"></a>
</div>

## Índice
* [Organización de mi Bitácora](#organización)
* [Miércoles 11 de septiembre: GitHub-VSCode y Markdown-GitHub Wiki](#miércoles-11-de-septiembre)
* [Lunes 16 de septiembre: Diseño 2D e Inkscape](#lunes-16-de-septiembre)
* [Miércoles 18 de septiembre: Dibujando con Inkscape](#miércoles-18-de-septiembre)
* [Lunes 23 de septiembre: Técnicas de diseño 2D](#lunes-23-de-septiembre)
* [Miércoles 25 de septiembre: Dibujando con Inkscape](#miércoles-25-de-septiembre)
* [Lunes 30 de septiembre: FreeCAD](#lunes-30-de-septiembre)
* [Miércoles 2 de octubre: Croquis](#miércoles-2-de-octubre)
* [Lunes 7 de octubre: Dibujo 2D planos](#lunes-7-de-octubre)
* [Miércoles 9 de octubre: Ensamblajes](#miércoles-9-de-octubre)
* [Lunes 14 de octubre: Garras mecánicas simples](#lunes-14-de-octubre)
* [Miércoles 16 de octubre: Ensamblajes](#miércoles-16-de-octubre)
* [Lunes 21 de octubre: Garras paralelas](#lunes-21-de-octubre)
* [Miércoles 23 de octubre: PCBs (Placas de Circuito Impreso)](#miércoles-23-de-octubre)
* [Lunes 28 de octubre: Tutorial de Kicad](#lunes-28-de-octubre)
* [Miércoles 30 de octubre: Diseño digital. FPGAs Libres](#miércoles-30-de-octubre)
* [Lunes 4 de noviembre: Diseño digital II](#lunes-4-de-noviembre)
* [Miércoles 6 de noviembre: Diseño digital III](#miércoles-6-de-noviembre)
* [Lunes 11 de noviembre: Diseño digital IV](#lunes-11-de-noviembre)
* [Miércoles 17 de noviembre: Procesadores en FPGA: RISC V](#miércoles-17-de-noviembre)

## Organización
<details>
  <summary>Despliégame</summary>
  <p>Mi bitácora funcionará como un diario en el que contaré lo que hemos aprendido en cada sesión y resaltaré las ideas principales de cada parte. También compartiré los problemas que me surjan y cómo los he solucionado por si alguien tiene la misma duda y para no volver a caer en lo mismo.</p>
  <p>Espero que sirva de ayuda tanto para mi como para mis compañeros.</p>
  </summary>
</details>

## Miércoles 11 de septiembre

Hoy hemos aprendido las siguientes cosas:
* Utilizar GitHub desde VSCode
* Manejar Markdown para mejorar nuestra Wiki

### Trabajar con GitHub desde VSCode
Lo primero que debemos hacer es **clonar nuestro repositorio** en VSCode desde GitHub y luego abrirlo en VSCode.

Para hacer commits es muy sencillo, solo debemos pinchar en el icono de la parte izquierda (**SOURCE CONTROL**), que tiene una notificación indicando los cambios realizados, y escribimos un comentario indicando los cambios realizados (**commit**).

Finalmente le damos al botón superior del **check** y **sincronizamos** en la parte inferior izquierda con nuestro repositorio remoto.

Así de fácil! 👌 

> [!IMPORTANT]
> No subas documentos con tus datos personales a Git porque los puede ver todo el mundo, y aunque lo borres se queda grabado en el historial.

### Aprender Markdown para mejorar la Wiki de nuestros repositorios
Markdown es un lenguaje muy sencillo y hay varias páginas en internet que te enseñan lo básico para manejarte con este lenguaje.

Haz click [aquí](https://docs.github.com/es/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#lists) por si no sabes como poner algo en Markdown.

> [!NOTE]
> Si quieres hacer tu Wiki con Markdown, asegúrate de que, cuando edites la Wiki, el modo de edición indique *Markdown*.

#### Afianza lo aprendido

- [x] Crea tu CV y edítalo utilizando lo aprendido con Markdown.


## Lunes 16 de septiembre

Hoy hemos aprendido lo siguiente:
* Definir gráficos vectoriales en 2D con el formato SVG
* Instalación del programa Inkscape

### Probando los ejemplos de SVG, con VSCode y el navegador

Estos son algunos ejemplos de figuras 2D hechas con SVG. Los ficheros los puedes encontrar en la carpeta de *resources/figures* de este repo.

**Rectángulo azul**

![Rectángulo azul](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/rectangulo-azul.svg)

**Rectángulo redondeado naranja**

![Rectángulo redondeado](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/rectangulo-redondeado.svg)

**Elipse verde**

![Elipse verde](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/elipse-verde.svg)

**Círculo rojo**

![Círculo rojo](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/circulo-rojo.svg)

**Triángulo amarillo**

![Triángulo amarillo](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/triangulo-amarillo.svg)

**Combinación líneas y texto**

![Varias líneas](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/varias-lineas.svg)

**Movimiento de una partícula**

![Movimiento partícula](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/movimiento-particula.svg)

### Instalación y toma de contacto con el programa Inkscape

Inkscape es un programa para hacer dibujos artísticos en 2D pero nos permite hacer algunas cosas técnicas también. Su formato nativo es el SVG. Para instalarlo pincha en este [enlace](https://inkscape.org/release/inkscape-1.4/?latest=1).

Para ejecutarlo primero da permisos de ejecución al fichero AppImage. Luego navega hasta la carpeta donde esté el fichero y ejecútalo desde la terminal.
```
chmod +x <AppImage file>
cd <AppImage dir>
./<AppImage file>
```

Si te funciona, ya puedes empezar a manejarte con la aplicación. En mi caso, me salió el siguiente error cuando intenté ejecutar el programa:
```
dlopen(): error loading libfuse.so.2

AppImages require FUSE to run. 
You might still be able to extract the contents of this AppImage 
if you run it with the --appimage-extract option. 
See https://github.com/AppImage/AppImageKit/wiki/FUSE 
for more information
```

Para resolverlo ejecuta los siguientes comandos en una terminal:
```
sudo apt install libfuse2
./<AppImage file> --appimage-extract
./squashfs-root/AppRun
```

¡Y ya lo tienes listo! Ahora solo tienes que familiarizarte con el programa y empezar a dibujar.

## Miércoles 18 de septiembre

En esta clase hemos estado practicando hacer dibujos 2D con Inkscape.

Uno de los ejemplos que hemos trabajado en clase es un robot hecho con rectángulos:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/robot.png" width="450" height="600">

## Lunes 23 de septiembre

Hemos aprendido diferentes técnicas de dibujo en 2D como:
* Dibujo con precisión
* Geometría constructiva
* Calcado vectorial de imágenes

Y lo hemos puesto en práctica utilizando el programa Inkscape:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/esquema_garra.png" width="700" height="500">

## Miércoles 25 de septiembre

Hemos seguido dibujando en Inkscape.

La siguiente obra se titula *Atardecer en Manhattan*, hecho por una servidora.

![Atardecer en Manhattan](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/atardecer.png)

## Lunes 30 de septiembre

Hoy hemos aprendido a hacer diseños en 3D con la herramienta FreeCAD.

Hemos hecho una primera toma de contacto para entender como funciona la aplicación.

Yo he hecho una pieza de lego:

![Pieza lego](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/freecad/pieza_lego.png)

## Miércoles 2 de octubre

Hemos trabajado con Inkscape para aprender a hacer un croquis de nuestro proyecto y así visualizar la forma final que tendría.

Mi grupo y yo vamos a hacer una máquina expendedora y así sería una vez constrida:

![Croquis proyecto](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/maquina_expendedora.png)

## Lunes 7 de octubre

Hoy hemos estado trabajando en los planos 2D de nuestro proyecto.

![Planos 2D Máquina Expendedora](https://github.com/user-attachments/assets/e582053d-e3d8-4741-888e-e79ffa033983)

## Miércoles 9 de octubre

Hemos aprendido a crear ensamblajes con FreeCAD.

El primer ejemplo que hemos heho es una mesa del Ikea:

![Mesa ikea](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/freecad/mesa_ikea.png)

## Lunes 14 de octubre

Estamos trabajando con garras mecánicas simples en FreeCAD.

Primero debemos crear nuestro diseño de garra 2D en Inkscape. Para ello podemos calcar una imagen o construir nuestra garra utilizando círculos y cuadrados y luego calcar el borde de estos. Yo he optado por la segunda opción como se puede ver en la siguiente imagen:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/garra_mecanica.svg" width="1000" height="1000">

Y luego ya podemos importarlo en FreeCAD y partir de esta base para crear nuestra garra mecánica simple.

## Miércoles 16 de octubre

Hoy hemos visto cómo hacer que nuestras garras mecánicas sean simétricas.

## Lunes 21 de octubre

Hemos aprendido como hacer que nuestras garras sean paralelas en FreeCAD.

## Miércoles 23 de octubre

Para diseñar nuestro primer modelode PCB, hemos empezado por descargarnos la aplicación Kicad. Debemos descargar APPimage antes de arrancar la aplicación. Una vez lo tengamos podemos empezar a diseñar.

## Lunes 28 de octubre

Hoy hemos aprendido a hacer nuestras placas de circuitos para montar la electrónica de nuestro proyecto con la herramienta Kicad, que instalamos la anterior sesión.

Este es un ejemplo con LEDs:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/PCBs/meca_leds.png" width="700" height="400">

## Miércoles 30 de octubre

Hemos aprendido una nueva aplicación llamada Icestudio, que sirve para dibujar nuestros circuitos y sintetizarlos en la FPGA de forma clara.

Podemos trabajar desde los laboratorios con esta herramienta.

Y hemos comprobado que los tests pasan.

## Lunes 4 de noviembre

Hemos trabajado con la aplicación Icestudio y hemos aprendido a encender diferentes leds con la FPGA.

El fichero '01. One LED.ice' se corresponde con el encendido de un LED:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/icestudio/ejemplo1.png" width="800" height="600">

El fichero '02. Two LEDs.ice' se corresponde con el encendido de un LED:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/icestudio/ejemplo2.png" width="800" height="600">

## Miércoles 6 de noviembre

:construction: ¡En proceso!

## Lunes 11 de noviembre

:construction: ¡En proceso!

## Miércoles 17 de noviembre

:construction: ¡En proceso!
