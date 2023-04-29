# Que es una Wiki de GitHub y para que se utilizan

Todo repositorio de GitHub incluye la posibilidad de agregar una sección en la cual agregar documentación referida a dicho proyecto, ya sea una descripción general del mismo, como fue diseñado y cuales son sus fundamentos, su propósito o las partes destacables que lo componen.
En las mismas se puede utilizar markdown para dar formato a dicha documentación, agregar links, imagenes, referencias, etc.

## Memoria estática y dinámica, ¿cuáles son las características de cada una? ¿En qué casos se debe usar cada una?

Los términos _memoria estática_ y _memoria dinámica_ hacen referencia a 2 diferentes formas de administrar el uso de memoria durante el desarrollo de un proyecto/programa. Ambas estrategias son validas pero es útil saber cuando utilizar una o la otra.

El uso de memoria estática es mas veloz que la dinámica, la asignación de memoria se hace en tiempo de compilación, es decir que de antemano debemos conocer la cantidad de memoria que vamos a utilizar.

Por otro lado el uso de memoria dinámica es mas lenta, pero le brinda al desarrollador la posibilidad de poder controlar la asignación de memoria en tiempo de ejecución. A diferencia del uso de memoria estática, al hacer uso de reserva de memoria de forma dinámica nos obliga a realizar acciones que de lo contrario ser harían de forma autómatica por el programa, como ser la liberación de dicha memoria asignada en tiempo de ejecución.

Los datos guardados haciendo uso de memoria estática se asignan en el stack, mientras que los datos guardados mediante memoria dińamica son asignados en el heap.