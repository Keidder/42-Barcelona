*Este proyecto ha sido creado como parte del currículo de 42 por keidruiz.*

# Get Next Line

## Descripción

**Get Next Line** es un proyecto del currículo de 42 cuyo objetivo es desarrollar una función en C capaz de leer y devolver una línea cada vez desde un descriptor de archivo (*file descriptor*).

La función principal es:

```c
char *get_next_line(int fd);
```

En cada llamada, devuelve la siguiente línea disponible, incluyendo el carácter de salto de línea (\\n) cuando está presente. Cuando no quedan más datos que leer, o se produce un error de lectura, devuelve `NULL`.

El proyecto permite trabajar con descriptores de archivos y profundizar en conceptos fundamentales de C, como:

- Variables estáticas y persistencia de datos entre llamadas.
- Lectura de archivos mediante `read()`.
- Gestión dinámica de memoria con `malloc()` y `free()`.
- Manipulación y concatenación de cadenas.
- Gestión del final de archivo (*EOF*).

## Instrucciones

### Archivos

**Parte obligatoria**

- `get_next_line.c`: contiene la función principal y las funciones auxiliares que gestionan la lectura, extracción de la línea y conservación del contenido restante.
- `get_next_line.h`: contiene las declaraciones, cabeceras y la definición predeterminada de `BUFFER_SIZE`.
- `get_next_line_utils.c`: contiene las funciones auxiliares para reservar memoria, inicializarla, medir cadenas, concatenarlas y buscar caracteres.

**Parte bonus**

- `get_next_line_bonus.c`
- `get_next_line_bonus.h`
- `get_next_line_utils_bonus.c`

### Compilación

El tamaño del buffer puede definirse durante la compilación mediante `-D BUFFER_SIZE=n`. Si no se especifica, el proyecto utiliza el valor predeterminado definido en el archivo de cabecera: `42`.

Ejemplo de compilación de la parte obligatoria:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl
```

Para ejecutar el programa:

```bash
./gnl
```

El archivo `main.c` del ejemplo es un archivo de pruebas propio y debe proporcionar la función `main()` que abra un archivo y llame a `get_next_line()`.

Para compilar la parte bonus, se deben utilizar los archivos bonus en lugar de los archivos obligatorios:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c main.c -o gnl
```

### Ejemplo de uso

```c
int fd;
char *line;

fd = open("example.txt", O_RDONLY);
if (fd == -1)
    return (1);
line = get_next_line(fd);
while (line != NULL)
{
    printf("%s", line);
    free(line);
    line = get_next_line(fd);
}
close(fd);
```

Cada llamada devuelve una línea nueva. Es responsabilidad del programa que utiliza la función liberar la memoria de cada línea devuelta y cerrar el descriptor cuando termine de utilizarlo.

## Algoritmo

La solución se basa en conservar el contenido leído que todavía no se ha devuelto, utilizando una variable estática. De esta manera, los datos pendientes permanecen disponibles entre llamadas consecutivas a `get_next_line()`.

El proceso se divide en las siguientes etapas:

1. **Validación del descriptor y del buffer:** se comprueba que el descriptor no sea negativo y que `BUFFER_SIZE` sea mayor que cero.
2. **Lectura del archivo:** `read_file()` reserva un buffer temporal y utiliza `read()` para leer bloques de hasta `BUFFER_SIZE` bytes. Los bloques se concatenan al contenido pendiente mediante `ft_free()` y `ft_strjoin()`. La lectura se detiene cuando encuentra un salto de línea o cuando llega al final del archivo.
3. **Extracción de la línea:** `ft_line()` recorre el contenido acumulado hasta encontrar `\\n` o el final de la cadena. Reserva memoria para la línea y copia los caracteres, incluyendo el salto de línea si existe.
4. **Conservación del contenido restante:** `ft_next()` localiza el primer salto de línea y guarda en una nueva cadena todo lo que aparece después. El buffer anterior se libera.
5. **Siguiente llamada:** el contenido restante se utiliza como punto de partida para continuar la lectura, evitando devolver otra vez los mismos caracteres.

### Justificación del algoritmo

La variable estática permite mantener el estado de lectura entre llamadas sin utilizar variables globales. La separación del proceso en lectura, extracción y conservación facilita identificar la responsabilidad de cada función.

Leer por bloques permite que el funcionamiento no dependa de que una línea tenga una longitud fija. Además, conservar el contenido que queda después del primer salto de línea permite devolver una sola línea por llamada, incluso cuando una lectura contiene parte de varias líneas.

En la parte bonus, el estado pendiente se guarda en un array estático indexado por el descriptor de archivo. Así, cada descriptor mantiene su propio contenido pendiente y se pueden alternar llamadas a distintos archivos sin mezclar sus líneas.

## Parte bonus

La implementación bonus amplía la solución para gestionar varios descriptores de archivo simultáneamente.

En lugar de utilizar una única cadena estática, utiliza un array estático indexado por el descriptor. Esto permite mantener el estado independiente de cada archivo y alternar llamadas a `get_next_line()` con distintos descriptores.

Los archivos bonus utilizan el sufijo `_bonus`, tal como exige el subject.

## Recursos

- [read() - Linux manual page](https://man7.org/linux/man-pages/man2/read.2.html): documentación de la función utilizada para leer datos desde un descriptor.
- [open() - Linux manual page](https://man7.org/linux/man-pages/man2/open.2.html): documentación para abrir archivos y obtener un descriptor.
- [malloc() - Linux manual page](https://man7.org/linux/man-pages/man3/malloc.3.html): referencia sobre reserva dinámica de memoria.
- [free() - Linux manual page](https://man7.org/linux/man-pages/man3/free.3.html): referencia sobre liberación de memoria.
- [The Open Group - POSIX](https://pubs.opengroup.org/onlinepubs/9699919799/): especificaciones de funciones y conceptos del entorno POSIX.

### Uso de inteligencia artificial

Se ha utilizado ChatGPT como apoyo para estructurar y redactar este README, organizar la explicación del algoritmo y documentar las instrucciones de compilación y los recursos relacionados con el proyecto. La descripción del funcionamiento se ha elaborado tomando como referencia los archivos fuente de esta entrega.
