
***
Para empezar con el código del getArray empiezo con la instanciación de una arreglo de caracteres (_char_) y le doy 10 espacios en la memoria y de una variable tipo _int_, sin inicializar ninguna de las dos, después detecto si se escribe algo en la consola, utilizando una función _fgets_ y si su resultado es diferente de nulo (_NULL_) entonces se empieza pasando el arreglo de caracteres que había instanciado, el tamaño de este arreglo y de donde van a provenir los inputs que en este caso será _stdin_ que seria la consola, al pasarse este filtro las instrucciones que se haran internamente será que al arreglo de caracteres le restaremos el input del enter, restándolo con 1, luego se instancia internamente una variable _int_ para detectar los items que se transformaron exitosamente, para transformar se utilizo la función _sscanf_ , a este se le pasan los siguientes valores: el arreglo de caracteres (que será donde estará almacenado lo que se escribió en consola), el formato (_int_) y el resultado en valor que fue la variable _int_ que se instancio en un inicio.

si hay un item (_successItems_) esta en 1, (se transformo correctamente) vamos a pasar a las siguientes instrucciones: primero se coge el tamaño del arreglo que se esta enviando a la función gerArray y le vamos a poner el valor que se almaceno en la variable val que fue la que se transformo del arreglo de caracteres ingresado por el usuario en consola, luego vamos a coger el arreglo que se nos envio, se accede a la propiedad _pdata_ y se le abre un espacio en la memoria que será equivalente al tamaño que tiene * el tamaño del tipo de variable enteros, ya habiendo asignado el tamaño y el espacio de memoria que va a tener _pdata_ se hace un ciclo _for_ en el que vamos a ir iterando por cada uno de los posibles espacios que va a tener este arreglo y vamos a detectar inputs de teclado como lo detectamos antes con una función _fgets_ y se hará uso del mismo arreglo de caracteres que teníamos, se vuelve a restar el enter y se vuelve a instanciar internamente una variable entero que va a detectar.

si se transformo efectivamente el valor que ingreso, si un valor se transformo correctamente, se ubica en el espacio de _pdata_ sumado el indice _i_ el valor que haya ingresado el usuario.

***








