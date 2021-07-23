- Un **array** o matriz almacena una cantidad fija de elementos que son todos del mismo tipo. Es una colección de datos que es almacenada en una ubicación fija de la memoria. Imagina un estantería con libros.

### Estructura:

### Declaración e inicialización en C#:

La declaración sigue esta estructura:

```c#
tipoDato [] nombre;
```

Por ejemplo:

```c#
string [] alumnos;
```

Para la inicialización:

```c#
tipoDato [] nombre = new tipoDato [numeroEntradas];
```

```c#
string [] alumnos =  new int [5];
```

Para este último caso, hemos creado e inicializado una matriz de tipo string que contine cinco valores de alumnos.

### Asignar variables a un array:

```c#
nombreArray [índice] = valor;
```

Por ejemplo:

```c#
alumno [0] = "José";
alumno [1] = "Antonio";
```

Hay que tener en cuenta que el índice siempre empieza por 0.