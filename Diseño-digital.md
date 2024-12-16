# Introducción

Hemos aprendido una nueva aplicación llamada Icestudio, que sirve para dibujar nuestros circuitos y sintetizarlos en la FPGA de forma clara.

Podemos trabajar desde los laboratorios con esta herramienta.

Y hemos comprobado que los tests pasan.

![imagen](https://github.com/user-attachments/assets/db809501-2e54-436d-9b85-7b560c33c645)

## Instalación de Icestudio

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

## Domadores de bits

Hemos trabajado con la aplicación Icestudio y hemos aprendido a encender diferentes leds con la FPGA.

El fichero '01. One LED.ice' se corresponde con el encendido de un LED:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/icestudio/ejemplo1.png" width="800" height="600">

El fichero '02. Two LEDs.ice' se corresponde con el encendido de un LED:

<img src="https://github.com/sperales2020/Mecatronica-2024-2025/blob/main/icestudio/ejemplo2.png" width="800" height="600">

## Señales y tiempo

Hemos visto que existen diferentes formas de medir el tiempo dentro de un circuito. He hecho un resumen de las más importantes.

### Reloj del sistema

Los circuitos digitales tienen un reloj interno que marca la velocidad máxima a las que ocurren las cosas dentro de este. Además, nos permite medir el tiempo. El reloj divide el tiempo en ciclos, que es el tiempo que transcurre entre subidas de flancos.

![imagen](https://github.com/user-attachments/assets/fee4b7af-9495-4591-8301-f48acbd7d8c3)

Y un pulso es el tiempo que una señal está activa en un tiempo.

### Contadores

Los contadores son una variable que se incrementa después de que ocurra un evento.

![Captura desde 2024-11-27 11-24-03](https://github.com/user-attachments/assets/c4881d80-4eef-46ab-98fc-55c5b3320263)

Existen distintos tipos de contadores:
- **Contador de módulo M**
- **Contador del sistema**

Las principales diferencias son las siguientes:

| Características | Contador de Módulo M | Contador del sistema |
|-------|------|------|
|  Nº de estados |   Nº fijo de estados antes de reiniciarse   |   Puede tener un nº variable de estados  |
|  Aplicación   |   Generar secuencias o contar ciclos específicos  |   Control o gestión de eventos  |
|  Flexibilidad   |   Menos flexible  |   Más flexible  |

> [!NOTE]
> No es necesario disponer de un analizador lógico externo para medir nuestro contador, podemos crear nuestro propio sistema de medición con un LEDoscopio.

### Generador de frecuencia

> [!IMPORTANT]
> Para controlar nuestros necesitamos componentes que nos permitan obtener una señal digital de una frecuencia determinada. Para ello, implementamos generadores de frecuencia.

Un ejemplo de uso común es la emisión de un tono de audio, como por ejemplo la nota DO.

Los pasos a seguir para conseguir esto son los siguientes:
1. Determinar la frecuencia de la nota DO.
2. Calcular el divisor.
3. Ajustar el divisor.
4. Configurar el Biestable T (divisor de frecuencia).
5. Emitir la señal.

El esquema en Icestudio tendrá la siguiente forma:
![Captura desde 2024-11-27 12-04-30](https://github.com/user-attachments/assets/441e2759-7540-400c-acfa-6e37b4553491)

## Control digital de motores

Para controlar servomotores utilizaremos un generador de señal PWM.

Debemos tener en cuenta que el ancho del pulso es controlado por la posición que toma el servo. Para controlar servos a X posiciones, donde X es un número natural, utilizamos una cadena de multiplexores para seleccionar las X posiciones.

Esto que acabo de comentar podemos verlo en la siguiente imagen:
![Captura desde 2024-11-27 12-19-17](https://github.com/user-attachments/assets/fc90d90d-7e04-43ed-88ba-62aa797aefc4)

## Procesadores en FPGA

Para crear nuestros propios periféricos podemos meter un programa en lenguaje ensamblador, RICS-V, en una FPGA.

### RISC-V

RISC-V es una arquitectura de conjunto de instrucciones (ISA) de hardware libre basado en un diseño de tipo RISC (conjunto de instrucciones reducido).

![imagen](https://github.com/user-attachments/assets/f7275f87-6817-4e42-bfa0-ab8b5d7b35b9)

