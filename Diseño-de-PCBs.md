# Introducción

En esta sesión, aprenderemos a diseñar nuestro primer **modelo de PCB** utilizando **Kicad**. Este es un software muy popular para el diseño de placas de circuito impreso (PCB) y tiene muchas funcionalidades útiles para proyectos de electrónica.

Antes de comenzar a diseñar, necesitamos descargar la aplicación. KiCad ofrece una versión **AppImage** que es sencilla de ejecutar en Linux. Una vez que tengamos la aplicación instalada, podemos empezar a diseñar nuestras placas de circuito.

![imagen](https://github.com/user-attachments/assets/5b1d6380-78cc-475d-9b2d-d81c8e02a41e)

## Instalación Kicad

Para poder usar KiCad en nuestro sistema, tenemos dos opciones.

### Opción 1: Instalación desde la terminal

Si prefieres instalar KiCad directamente desde los repositorios de tu distribución de Linux, puedes hacerlo ejecutando el siguiente comando en la terminal:
```bash
sudo apt install kicad
```

### Opción 2: Descargar archivo AppImage

Para obtener la última versión disponible, descarga el archivo **AppImage** desde la página oficial de KiCad. Sigue estos pasos:
1. Dirígete a la página oficial de [KiCad en SourceForge](https://sourceforge.net/projects/kicad-appimage/).
2. Descarga el archivo **AppImage**.
3. Da permisos de ejecución al archivo:
```bash
chmod +x <nombre_del_archivo.AppImage>
```
4. Ejecuta el archivo desde la terminal:
```bash
./<nombre_del_archivo.AppImage>
```

Esto te permitirá ejecutar la versión más reciente de KiCad sin necesidad de instalarla completamente en tu sistema.

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/PCBs/kicad.png" width="700" height="400">

## Tutorial Kicad

Una vez que KiCad esté instalado, podremos comenzar a diseñar nuestras **placas de circuito impreso (PCB)**. Esta es una habilidad esencial para montar la electrónica de cualquier proyecto, ya que nos permite organizar y conectar todos los componentes de manera efectiva.

A continuación, veremos un ejemplo básico del diseño de una placa para un circuito con **LEDs**. Este es solo un ejemplo inicial para familiarizarnos con las herramientas de KiCad y sus funciones.

En este diseño, hemos colocado los LEDs y los componentes básicos de un circuito. A medida que avancemos, aprenderemos a optimizar el diseño, agregar más componentes y generar los archivos necesarios para fabricar la PCB.

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/PCBs/meca_leds.png" width="700" height="400">
