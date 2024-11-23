# Introducción

En las siguientes sesiones trabajaremos con un nuevo programa llamado Inkscape, que sirve para hacer diseños 2D. Aprenderemos a definir gráficos vectoriales en 2D con el formato SVG.

<img src="https://github.com/user-attachments/assets/d47d34ab-f2a6-4eee-8536-9425f5f161bf" width="750" height="600">

![imagen](https://github.com/user-attachments/assets/d47d34ab-f2a6-4eee-8536-9425f5f161bf)

## Probando los ejemplos de SVG, con VSCode y el navegador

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

# Instalación de Inkscape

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

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/inkscape.png" width="800" height="500">

## Primeros diseños

En esta clase hemos estado practicando hacer dibujos 2D con Inkscape.

Uno de los ejemplos que hemos trabajado en clase es un robot hecho con rectángulos:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/robot.png" width="450" height="600">

Podemos jugar con el color, el contorno, el tamaño y la posición, entre otros.

La siguiente obra se titula *Atardecer en Manhattan*:

![Atardecer en Manhattan](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/atardecer.png)

Este diseño lo he hecho con bloques y formas definidas por defecto en la aplicación.

# Técnicas de diseño 2D

Existen diferentes técnicas de dibujo en 2D como:
* Dibujo con precisión
* Geometría constructiva
* Calcado vectorial de imágenes

A continuación, se puede ver una imagen de una garra o pinza que está inspirada en los dedos pulgar e índice de una mano.

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/esquema_garra.png" width="700" height="500">

Podemos observar que las articulaciones están hechas con circunferencias que he unido con rectángulos y líneas.

Para realizar el calcado de cualquier imagen, debemos importarla en el programa y trazar líneas rectas y curvas por el contorno de la imagen.

