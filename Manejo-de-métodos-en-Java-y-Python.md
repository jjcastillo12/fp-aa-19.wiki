# Métodos en Java
##### Un método en Java es un conjunto de instrucciones definidas dentro de una clase, que realizan una determinada tarea y a las que podemos invocar mediante un nombre.
##### El primer componente corresponde al modificador de acceso, que puede ser public o private, éste es opcional, si no ponemos nada, se asume el modificador de acceso por defecto, el segundo componente es el modificador que puede ser final o static (o ambas), también es opcional. Recordemos que un método o función siempre retorna algo, por lo tanto es obligatorio declararle un tipo (el tercer componente de la sintaxis anterior), puede ser entero (int), booleano (boolean), o cualquiera que consideremos, inclusive tipos complejos, luego debemos darle un nombre a dicha función, para poder identificarla y llamarla (invocarla) durante la ejecución, después al interior de paréntesis, podemos poner los argumentos o parámetros. Luego de la definición de la "firma" del método, se define su funcionamiento entre llaves; todo lo que esté dentro de las llaves es parte del cuerpo del método y éste se ejecuta hasta llegar a una instrucción return.
Pasos para implementar un método:
1. Describir lo que el método debe hacer
2. Determinar las entradas del método
3. Determinar los tipos de las entradas
4. Determinar el tipo del valor retornado
5. Escribir las instrucciones que forman el cuerpo del método
6. Prueba del método: diseñar distintos casos de prueba
![](https://github.com/jjcastillo12/fp-aa-19/blob/master/metodos/metodoJava.jpg)
# Métodos en Python
##### El mecanismo de clases de Python agrega clases al lenguaje con un mínimo de nuevas sintaxis y semánticas.
##### A menudo, el primer argumento de un método se llama self (uno mismo). Esto no es nada más que una convención: el nombre self no significa nada en especial para Python, sin embargo, si no sigues la convención tu código puede resultar menos legible a otros programadores de Python. 
##### Los métodos pueden llamar a otros métodos de la instancia usando el argumento self:
##### Los métodos pueden hacer referencia a nombres globales de la misma manera que lo hacen las funciones comunes. El alcance global asociado a un método es el módulo que contiene la definición de la clase. (La clase misma nunca se usa como un alcance global.) Si bien es raro encontrar una buena razón para usar datos globales en un método, hay muchos usos legítimos del alcance global: por lo menos, las funciones y módulos importados en el alcance global pueden usarse por los métodos, al igual que las funciones y clases definidas en él. Habitualmente, la clase que contiene el método está definida en este alcance global. Todo valor es un objeto, y por lo tanto tiene una clase (también llamado su tipo). Ésta se almacena como objeto.__class__.
![](https://github.com/jjcastillo12/fp-aa-19/blob/master/metodos/MetodoPython.png)

#Bibliografía
* https://www.programarya.com/Cursos/Java/Funciones
* http://codigoprogramacion.com/cursos/java/87-curso-javautilizando-metodos-en-java.html#.XQv5yYhKjIV
* http://docs.python.org.ar/tutorial/2/classes.html
* http://docs.python.org.ar/tutorial/3/classes.html