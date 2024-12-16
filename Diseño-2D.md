# Introducción

En estas sesiones exploraremos **Inkscape**, un programa potente para crear diseños gráficos en 2D. Aprenderemos a trabajar con gráficos vectoriales en formato **SVG**, una tecnología ampliamente utilizada para crear gráficos escalables y de alta calidad.

![imagen](https://github.com/user-attachments/assets/8f4d4ca8-4208-4423-a95a-829f27681669)

## Probando los ejemplos de SVG en VSCode y el navegador

A continuación, encontrarás varios ejemplos de figuras 2D hechas con SVG. Los archivos están disponibles en la carpeta de *resources/figures* de este repositorio.

### Ejemplo de figuras:

- **Rectángulo azul**

![Rectángulo azul](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/rectangulo-azul.svg)

- **Rectángulo redondeado naranja**

![Rectángulo redondeado](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/rectangulo-redondeado.svg)

- **Elipse verde**

![Elipse verde](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/elipse-verde.svg)

- **Círculo rojo**

![Círculo rojo](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/circulo-rojo.svg)

- **Triángulo amarillo**

![Triángulo amarillo](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/triangulo-amarillo.svg)

- **Combinación líneas y texto**

![Varias líneas](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/varias-lineas.svg)

- **Movimiento de una partícula**

![Movimiento partícula](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/movimiento-particula.svg)

## Instalación de Inkscape

**Inkscape** es una herramienta de diseño en 2D que soporta gráficos vectoriales en el formato **SVG**, el cual es ideal para crear ilustraciones técnicas y artísticas. Para instalarlo sigue estos pasos:

1. **Descargar Inkscape:** Dirígete al siguiente [enlace](https://inkscape.org/release/inkscape-1.4/?latest=1).
2. **Instalación en Linux:** Para ejecutar el archivo AppImage en Linux, primero da permisos de ejecución al fichero:
```bash
chmod +x <AppImage file>
```

Luego, navega hasta la carpeta donde se encuentra el archivo y ejecútalo desde la terminal:
```bash
cd <AppImage dir>
./<AppImage file>
```

Si al ejecutar el programa recibes el siguiente error:
```lua
dlopen(): error loading libfuse.so.2
AppImages require FUSE to run.
```

Resuélvelo ejecutando:
```bash
sudo apt install libfuse2
./<AppImage file> --appimage-extract
./squashfs-root/AppRun
```

¡Listo! Ahora puedes empezar a usar Inkscape para tus diseños.

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/inkscape.png" width="800" height="500">

## Primeros diseños con Inkscape

Durante la clase hemos estado creando diseños sencillos en 2D. A continuación, te muestro algunos ejemplos.

- **Robot hecho con rectángulos**

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/robot.png" width="450" height="600">

Este diseño es un ejemplo básico donde combinamos rectángulos de diferentes tamaños y colores.

- **Atardecer en Manhattan**

![Atardecer en Manhattan](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/atardecer.png)

Este diseño lo he hecho utilizando bloques y formas geométricas disponibles en la aplicación. La combinación de colores y capas crea un efecto visual muy chulo.

## Técnicas de diseño 2D

Existen varias técnicas y métodos que nos permiten crear ilustraciones precisas y creativas. Algunas de ellas son:
- **Dibujo con precisión**
- **Geometría constructiva**
- **Calcado vectorial de imágenes**

### Ejemplo de dibujo con geometría constructiva

A continuación, se puede ver una imagen de una garra inspirada en los dedos de una mano:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/svg-files/esquema_garra.png" width="700" height="500">

Podemos observar que las articulaciones de la garra se crearon con circunferencias conectadas por rectángulos y líneas.

### Calcado vectorial

Una técnica interesante en Inkscape es el **calcado vectorial**. Para realizar esta técnica, se importa una imagen en el programa y luego se trazan líneas rectas y curvas por el contorno de la imagen, transformándola en una ilustración vectorial editable.

