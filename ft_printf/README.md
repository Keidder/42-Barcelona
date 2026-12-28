*Este proyecto ha sido creado como parte del currículo de 42 por keidruiz.*

# ft_printf

## Descripción

**ft_printf** es una implementación propia de la función variádica `printf()` de la biblioteca estándar de C. El objetivo del proyecto es comprender cómo funcionan los argumentos variádicos y practicar la escritura de datos en la salida estándar, el análisis de cadenas de formato y la conversión de distintos tipos de datos a texto.

La función principal es:

```c
int ft_printf(const char *str, ...);
```

Recibe una cadena de formato y un número variable de argumentos. Recorre la cadena, imprime los caracteres normales directamente y, cuando encuentra un especificador de formato, obtiene el argumento correspondiente y lo convierte a su representación textual.

La implementación de este repositorio contempla los siguientes especificadores:

| Especificador | Tipo de dato | Descripción |
| --- | --- | --- |
| `%c` | `int` | Imprime un carácter. |
| `%s` | `char *` | Imprime una cadena de caracteres. |
| `%p` | `void *` | Imprime una dirección de memoria en hexadecimal. |
| `%d` | `int` | Imprime un entero con signo en base decimal. |
| `%i` | `int` | Imprime un entero con signo en base decimal. |
| `%u` | `unsigned int` | Imprime un entero sin signo en base decimal. |
| `%x` | `unsigned int` | Imprime un número hexadecimal en minúsculas. |
| `%X` | `unsigned int` | Imprime un número hexadecimal en mayúsculas. |
| `%%` | Ninguno | Imprime el carácter `%`. |

La función devuelve el número de caracteres que ha impreso, de acuerdo con el comportamiento esperado de `printf()`.

## Instrucciones

### Archivos del proyecto

- `ft_printf.c`: contiene la función principal `ft_printf()` y el tratamiento de los especificadores mediante argumentos variádicos.
- `ft_printf.h`: contiene las declaraciones de funciones y las cabeceras necesarias.
- `ft_basics.c`: contiene las funciones para imprimir caracteres, cadenas, enteros con signo y enteros sin signo.
- `ft_pointers.c`: contiene la conversión e impresión de direcciones de memoria en hexadecimal.
- `ft_hexadecimals.c`: contiene la conversión e impresión de números en hexadecimal, tanto en minúsculas como en mayúsculas.
- `Makefile`: automatiza la compilación de los archivos y la creación de la biblioteca estática.

### Compilación

El proyecto utiliza un Makefile para generar la biblioteca estática `libftprintf.a`.

Desde el directorio `ft_printf`, ejecuta:

```bash
make
```

Otros comandos disponibles:

```bash
make clean   # Elimina los archivos objeto (.o).
make fclean  # Elimina los archivos objeto y la biblioteca.
make re      # Limpia y vuelve a compilar el proyecto.
```

La compilación utiliza las opciones:

```bash
-Wall -Wextra -Werror
```

### Uso de la biblioteca

Para utilizar `ft_printf()` en otro programa, incluye el header y enlaza la biblioteca:

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Hola, %s. Tienes %d mensajes.\n", "Keidder", 42);
    return (0);
}
```

Compila el programa desde el directorio del proyecto:

```bash
cc -Wall -Wextra -Werror main.c -L. -lftprintf -I. -o test
```

Y ejecútalo:

```bash
./test
```

El archivo `main.c` es un ejemplo de pruebas y no forma parte de la biblioteca estática.

## Algoritmo

La implementación utiliza un recorrido secuencial de la cadena de formato y las herramientas de argumentos variádicos de C, disponibles en `<stdarg.h>`.

El funcionamiento se divide en las siguientes etapas:

1. **Inicialización:** `ft_printf()` inicializa un índice para recorrer la cadena, un contador de caracteres impresos y una lista de argumentos con `va_start()`.
2. **Recorrido de la cadena:** se analiza cada carácter de la cadena de formato. Si el carácter no es `%`, se imprime directamente mediante `ft_putchar()` y se actualiza el contador.
3. **Detección de especificadores:** cuando aparece `%`, se consulta el carácter siguiente y se delega su tratamiento a `ft_args()`.
4. **Obtención del argumento:** `ft_args()` utiliza `va_arg()` para recuperar el argumento con el tipo correspondiente al especificador. Por ejemplo, `%d` y `%i` recuperan un `int`, mientras que `%u`, `%x` y `%X` recuperan un `unsigned int`.
5. **Conversión e impresión:** según el especificador, se llama a la función auxiliar correspondiente:
   - `ft_putchar()` imprime un carácter.
   - `ft_putstr()` imprime una cadena y contempla el caso de un puntero de cadena nulo mediante `(null)`.
   - `ft_print_number()` gestiona enteros con signo, incluido el valor mínimo de un `int`.
   - `ft_print_u()` imprime enteros sin signo en base decimal.
   - `ft_print_pointer()` convierte una dirección a hexadecimal y añade el prefijo `0x` para direcciones no nulas. En esta implementación, un puntero nulo se representa como `(nil)`.
   - `ft_print_hexadecimal()` convierte números a base 16 y selecciona letras minúsculas o mayúsculas según el especificador.
6. **Finalización:** cada función auxiliar devuelve el tamaño asociado a su salida y `ft_printf()` acumula esos valores. Al terminar el recorrido, se llama a `va_end()` para cerrar el procesamiento de los argumentos variádicos y se devuelve el contador.

### Justificación del algoritmo

El recorrido carácter por carácter permite distinguir de forma sencilla el texto literal de los especificadores de formato. Separar el análisis de la cadena y la conversión de cada tipo de dato hace que el código sea modular: cada función auxiliar se ocupa de una tarea concreta.

El uso de `va_list`, `va_start()`, `va_arg()` y `va_end()` permite procesar una cantidad variable de argumentos sin conocer de antemano cuántos recibirá la función.

Para las conversiones numéricas se utiliza división y módulo. En hexadecimal, dividir entre 16 permite obtener los dígitos de la representación en base 16; la implementación utiliza recursividad para imprimirlos en el orden correcto, desde el dígito más significativo hasta el menos significativo. La conversión de punteros sigue el mismo principio, trabajando con un valor de tipo `unsigned long`.

Esta organización evita depender de la función original `printf()` para realizar las conversiones que implementa el proyecto y permite practicar los fundamentos de las funciones variádicas, la recursividad y las bases numéricas.

## Pruebas

El repositorio contiene un archivo `main.c` utilizado para probar la implementación y comparar sus resultados con los de la función `printf()` original.

Las pruebas incluidas contemplan:

- Caracteres y cadenas.
- Punteros y punteros nulos.
- Enteros positivos y negativos.
- Enteros sin signo.
- Números hexadecimales en minúsculas y mayúsculas.
- Comparación del número de caracteres devueltos.

Para ejecutar estas pruebas, compila la biblioteca y enlaza el archivo de pruebas:

```bash
make
cc -Wall -Wextra -Werror main.c -L. -lftprintf -I. -o test
./test
```

## Recursos

- [printf(3) - Linux manual page](https://man7.org/linux/man-pages/man3/printf.3.html): referencia del comportamiento de la función original y sus especificadores de formato.
- [stdarg.h - C variable arguments](https://en.cppreference.com/w/c/variadic): documentación sobre listas de argumentos variádicos en C.
- [va_start()](https://en.cppreference.com/w/c/variadic/va_start): inicialización de una lista de argumentos.
- [va_arg()](https://en.cppreference.com/w/c/variadic/va_arg): recuperación de argumentos variádicos.
- [va_end()](https://en.cppreference.com/w/c/variadic/va_end): finalización del uso de una lista de argumentos.
- [write(2) - Linux manual page](https://man7.org/linux/man-pages/man2/write.2.html): documentación de la llamada al sistema utilizada para escribir en la salida estándar.
- [GNU Make](https://www.gnu.org/software/make/manual/): referencia para la automatización de la compilación mediante Makefiles.

### Uso de inteligencia artificial

Se ha utilizado ChatGPT como apoyo para estructurar y redactar este README, organizar la explicación del algoritmo y documentar las instrucciones de compilación, los especificadores implementados y los recursos de consulta. La descripción técnica se ha elaborado tomando como referencia los archivos fuente y el Makefile de este repositorio.
