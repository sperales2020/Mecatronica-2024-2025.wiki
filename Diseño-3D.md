# Introducción

En las siguientes sesiones aprenderemos a diseñar en **3D** utilizando la herramienta **FreeCAD**.

FreeCAD es una aplicación muy útil para diseñar prototipos de proyectos y definir las cotas de cada pieza. Este enfoque nos permite crear piezas de manera fiable y asegurarnos de que encajan correctamente al ensamblarlas.

![imagen](https://github.com/user-attachments/assets/3c8b2907-5c0c-4780-9f9c-e32272540beb)

## Instalación de FreeCAD

Para comenzar a usar **FreeCAD**, primero sería recomendable actualizar el sistema.

1. **Actualizar el sistema:**
```bash
sudo apt update
```

2. **Instalar FreeCAD:**
```bash
sudo apt install freecad
```

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/freecad/freecad.png" width="850" height="550">

## Primeros diseños

Como toma de contacto con el programa, he creado una pieza de LEGO:

![Pieza lego](https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/freecad/pieza_lego.png)

Para este diseño he utilizado un cubo y un cilindro. Este ejercicio nos permite familiarizarnos con las herramientas básicas de modelado en 3D y comprender cómo manipular objetos simples en FreeCAD.

## Croquis y planos

En esta parte del curso, nos centramos en el diseño de un croquis y los planos de nuestro proyecto final. Para ello, he utilizado las herramientas y técnicas aprendidas hasta el momento.

### Proceso:

1. **Modelo 2D en Inkscape:** ;i grupo y yo comenzamos creando un croquis en 2D de la máquina expendedora utilizando **Inkscape**. Este modelo incluyó las diferentes vistas de la máquina.

2. **Conversión a 3D en FreeCAD:** Posteriormente, pasamos el diseño 2D a **FreeCAD** para convertirlo a 3D utilizando las herramientas de modelado 3D del programa.

3. **Definición de cotas:** Finalmente, definimos las cotas para asegurar que as piezas tengan las dimensiones correctas y encajen adecuadamente.

Todo este procedimiento está detallado en la wiki de nuestro proyecto [Mecatronica-Proyecto](https://github.com/Elisajmj/Mecatronica-Proyecto/wiki).

## Ensamblajes

Una de las funciones más poderosas de FreeCAD es la capacidad de crear ensamblajes entre las piezas diseñadas. Para ello, debemos selecionar las piezas y aplicar restricciones que permitan que encajen correctamente unas con otras.

### Ejemplo de ensamblaje:

A continuación, se puede ver un ensamblaje de un mástil neumático (que es un ejemplo de mástil con los que comercializa la empresa en la que estoy de prácticas), en el que se han aplicado las restricciones necesarias para alinear las piezas:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/freecad/mastil.png" width="850" height="550">

Este proceso de ensamblaje es funamental para asegurarnos de que todas las piezas diseñadas se ajusten y funcionen correctamente al ingresarse en el proyecto final.
