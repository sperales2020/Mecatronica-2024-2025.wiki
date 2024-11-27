# Introducción

Hemos aprendido una nueva aplicación llamada Icestudio, que sirve para dibujar nuestros circuitos y sintetizarlos en la FPGA de forma clara.

Podemos trabajar desde los laboratorios con esta herramienta.

Y hemos comprobado que los tests pasan.

![imagen](https://github.com/user-attachments/assets/db809501-2e54-436d-9b85-7b560c33c645)

# Instalación de Icestudio

Si quieres tener Icestudio en tu ordenador puedes instalarlo desde el archivo AppImage.

Los pasos son los siguientes:
1. Descarga el archivo AppImage de la página oficial de [IceStudio](https://github.com/FPGAwars/IceStudio/releases).
2. Da los permisos de ejecución.
```
chmod +x icestudio-<version>-x86_64.AppImage
```
3. Ejecuta IceStudio
```
./icestudio-<version>-x86_64.AppImage
```

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/icestudio/icestudio.png" width="800" height="600">

# Domadores de bits

Hemos trabajado con la aplicación Icestudio y hemos aprendido a encender diferentes leds con la FPGA.

El fichero '01. One LED.ice' se corresponde con el encendido de un LED:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/icestudio/ejemplo1.png" width="800" height="600">

El fichero '02. Two LEDs.ice' se corresponde con el encendido de un LED:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/icestudio/ejemplo2.png" width="800" height="600">

# Señales y tiempo

Antes de ponernos a probar con icestudio, debemos tener claro los siguientes conceptos.

## Reloj del sistema

Los circuitos digitales tienen un reloj interno que marca la velocidad máxima a las que ocurren las cosas dentro de este. Además, nos permite medir el tiempo. El reloj divide el tiempo en ciclos, que es el tiempo que transcurre entre subidas de flancos.

![imagen](https://github.com/user-attachments/assets/fee4b7af-9495-4591-8301-f48acbd7d8c3)

Y un pulso es el tiempo que una señal está activa en un tiempo.

## Contadores



# Control digital de motores

:construction: En proceso!

# Procesadores en FPGA

:construction: En proceso!
