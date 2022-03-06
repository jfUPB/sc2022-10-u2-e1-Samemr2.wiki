
***
Para empezar con el código del getArray empiezo con la instanciación de una arreglo de caracteres (_char_) y le doy 10 espacios en la memoria y de una variable tipo _int_, sin inicializar ninguna de las dos, después detecto si se escribe algo en la consola, utilizando una función _fgets_ y si su resultado es diferente de nulo (_NULL_) entonces se empieza pasando el arreglo de caracteres que había instanciado, el tamaño de este arreglo y de donde van a provenir los inputs que en este caso será _stdin_ que seria la consola, al pasarse este filtro las instrucciones que se haran internamente será que al arreglo de caracteres le restaremos el input del enter, restándolo con 1, luego se instancia internamente una variable _int_ para detectar los items que se transformaron exitosamente, para transformar se utilizo la función _sscanf_ , a este se le pasan los siguientes valores: el arreglo de caracteres (que será donde estará almacenado lo que se escribió en consola), el formato (_int_) y el resultado en valor que fue la variable _int_ que se instancio en un inicio.

si hay un item (_successItems_) esta en 1, (se transformo correctamente) vamos a pasar a las siguientes instrucciones: primero se coge el tamaño del arreglo que se esta enviando a la función gerArray y le vamos a poner el valor que se almaceno en la variable val que fue la que se transformo del arreglo de caracteres ingresado por el usuario en consola, luego vamos a coger el arreglo que se nos envio, se accede a la propiedad _pdata_ y se le abre un espacio en la memoria que será equivalente al tamaño que tiene * el tamaño del tipo de variable enteros, ya habiendo asignado el tamaño y el espacio de memoria que va a tener _pdata_ se hace un ciclo _for_ en el que vamos a ir iterando por cada uno de los posibles espacios que va a tener este arreglo y vamos a detectar inputs de teclado como lo detectamos antes con una función _fgets_ y se hará uso del mismo arreglo de caracteres que teníamos, se vuelve a restar el enter y se vuelve a instanciar internamente una variable entero que va a detectar.

si se transformo efectivamente el valor que ingreso, si un valor se transformo correctamente, se ubica en el espacio de _pdata_ sumado el índice _i_ el valor que haya ingresado el usuario.

***
Ahora para arrayCommon nos dan tres arreglos, el _arrIn1_, el _arrIn2_ y el _arrOut_ en este se deberán coger los dos arreglos que se instanciarony compararlos, en caso de encontrar items similares y en caso de que no se repitan agregarlo al arreglo del resultado.

En un principio se instanciaran varias variables de enteros, empezamos con _size_ y la inicializamos en 1, _len 1_, _len2_ y _counter_ que seria el contador y lo inicializamos en 0, luego se instancian _i_ y _j_ los cuales serán los índices de iteración en los ciclos _for_, los cuales se inicializaran en el ciclo, y luego se inicializa un _pointer_ entero en nulo (_NULL_). Luego para poder irle sumando 1 al tamaño de el arreglo del resultado, inicializamos ese tamaño en 0 y se le da un espacio de memoria a el pointer de entero donde se almacenaran temporalmente los datos que van a ir en el arreglo del resultado, este será de 69 * el tamaño de una variable entero, utilizando la función _malloc_ (_value_).

Para solucionar errores sabiendo que si no damos un valor a cada espacio que va a tener el pointer (pondría números aleatorios), así que para evitarlo se hace un ciclo _for_ en el que se va a recorrer todos los espacios del el valor del pointer y se le pondrá un valor de -1 a cada uno.

Realizados los pasos anteriores se hará un ciclo _for_ que tendrá otro _for_ interno en el se va a recorrer primero el arreglo 1 con el índice _i_ y en el otro el arreglo 2 con el índice _j_, ya habiendo recorrido ese espacio de cada uno de los arreglos, se igualara el valor que es el momento en _len1_ y en _len2_, luego se comparara si _len1_ es igual a _len2_, también haciendo una verificación de que no se repita utilizando una variable _int_ denominada _check_ inicializada en 0, internamente se recorrerá el pointer que ya se había instanciado al inicio para revisar si ya contiene el valor que es similar, en caso de que si, se termina el ciclo _for_ y se pone el _check_ en -1, para no asignar este valor, si no se encuentra ninguno igual el _check_ va a permanecer en 0 y si el _check_ es igual a 0 se va a agregar 1 al espacio del arreglo del resultado y se le va a dar el valor a uno de los slots del pointer que se había inicializado (_value_), también se le agregara 1 al contador de números semejantes que hay.

Después de eso se le dará un espacio de memoria al arreglo del resultado dependiendo del tamaño que se logro formar (ya que se suma cada vez que hay un valor valido) y se multiplica por el tamaño de un entero en la función _malloc_, finalmente ya teniendo un espacio de memoria y los valores validos se va a recorrer el arreglo del resultado y se asignara cada valor con respecto al pointer que se había inicializado internamente (value). 

GG.

***





