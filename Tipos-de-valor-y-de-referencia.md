Los tipos se pueden clasificar en dos categorías en función de cómo ocupan su espacio en la memoria.

Tipo de valor: cuando es declarado y se le asigna un valor, éste se almacena en su propio espacio de memoria. Usa una cantidad de espacio para almacenar el valor y lo hace en su propia RAM.

Ejemplos: int, float, long, double, char, bool, decimal, etc (tipos de valor simples).

Tipo de referencia: en lugar de almacenar el valor directamente en la memoria principal, almacena una referencia que apunta a la ubicación real de los datos almacenados. La variable almacena una referencia y no el dato concreto directamente.

Ejemplo: string, class, array, etc. Son tipos de datos más complejos y que necesitan mucho más espacio de almacenamiento. Se utiliza para ahorrar recursos y que nuestro programa sea mucho más rápido.

Cuando copiamos un tipo de dato que es tipo de referencia, únicamente se copiará la dirección donde se pueden encontrar los datos en la memoria. De este modo, tendremos dos variables apuntando a los mismos datos.