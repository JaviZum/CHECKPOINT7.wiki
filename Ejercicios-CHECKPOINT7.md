### **CHECKPOINT 7**

#### **¿Qué diferencia a Javascript de cualquier otro lenguaje de programación?**

Es el único lenguaje de programación que nos permite programar directamente en el cliente web del navegador. Se dice que utiliza un lenguaje interpretado. Quiere decir esto que se va ejecutando el código a medida que se va introduciendo, sin necesidad de programas para compilar el código y hacerlo ejecutable.
No importa el sistema operativo que utilicemos, pues como hemos dicho, sus únicas necesidades son una conexión a internet y el propio navegador.

El navegador entiende directamente el código que le introducimos, sin importarnos el trabajar en windows, linux, mac, etc; entre sus características también están:

* -**Lenguaje de programación orientado a objetos**. Nos permite tratar cada objeto de forma “encapsulada”, permitiéndonos una mejor organización, tener código más ordenado y mayor facilidad para interpretarlo gracias a su sintáxis.

* -**Gran número de APis creadas** para funciones tan habituales como pagos seguros en pasarelas, motores de búsqueda, redes sociales, etc…

* -**Cantidad ingente de librerías y de frameworks**, que han ido enriqueciendo y haciendo más grande la figura de este lenguaje; facilitando el crear aplicaciones gracias a todo el trabajo de la comunidad programadora ha desarrollado previamente.

* -**Asincronía**. Ya que se ejecuta de manera secuencial, y para superar ese cuello de botella en cuanto a velocidad de ejecución, permite lanzar varios procesos a la vez, permitiendo que esta multitarea compense esa desventaja inicial de la ejecución de código línea a línea.

* -**Amigable con bases de datos** tanto SQL como no SQL.

# **¿Cuáles son algunos tipos de datos JS?**

* -**Numéricos**. Ya sean números enteros o decimales, todo lo relacionado con los números se alojarán en este tipo de datos.

 `let numero = 12345;`

 `var deci = 13.47;`

* -**Cadena**. Almacena caracteres en su interior; puede estar compuesto por caracteres o números, pero siempre dentro de una cadena de texto o string.

`let string = “hola que tal”;`

* -**Booleanos**. Sólo pueden albergar uno de los dos valores: Verdadero o Falso.
Si la función, variable, sentencia, condicional, etc se cumple es True, de lo contrario el valor es False.

```
let esDiaLaboral = true; //Se asigna el valor Verdadero a esDiaLaboral.
let tieneVacaciones = false; //Se asigna Falso a tieneVacaciones.

if (esDiaLaboral && !tieneVacaciones) { 
/*Si se cumple que es día laboral y que no es festivo, imprimirá en consola, de lo contrario entiende que son vacaciones, y nos muestra el mensaje ”Disfruta tus vacaciones!”.*/
console.log(“Debes ir a trabajar”);
} 
else { #“Debes ir a trabajar”
console.log(“¡Disfruta tus vacaciones!”);
}
```


* -**Nulos**. Pueden existir momentos en los cuales necesitamos que el valor asignado a una variable, sea nulo. Para ello contamos con este tipo de dato.

`let valorNulo = null;`

* -**Indefinidos**. Es un dato que nos va a dar habitualmente cuando llamamos a un contenido que todavía no ha sido asignado. En tal caso, la respuesta a la hora de consultar su valor sera “Undefined”.

```let x; //Creamos x, pero no le hemos asignado ningún valor.
console.log(x);
/*Salida: undefined. Al tratar de mostrar el valor de x en consola, nos indica que no se ha definido ningún valor para x.*/
```
* -**Objetos**. Son un grupo de datos o funciones encapsulados dentro de un conjunto. Este conjunto funciona como un todo, aunque a pesar de ello podemos extraer partes de ese objeto de forma individual. Es uno de los datos más versátiles de JavaScript.
De éste viene su calificativo de Programación Orientada a Objetos.
Como muestra, una aplicación que estoy creando de ligue para el barrio:

```
/*Defino el objeto persona, en el que añado su nombre, edad, y si esta casada o no.*/
let persona = {
nombre: ‘MariLoli’, 
edad: 30,
estadoMarital: false
};
```

* -**Funciones**. Un bloque de código, con sus variables, que al ser llamado se ejecuta y nos devuelve un resultado.

```
//Esta función nos sumará 2 números a y b, y nos devolverá la suma de ambos.
function sumar(a, b) { 
return a + b; 
}
```

* -**Símbolos**. Tipología de dato única e inmutable. Además a la hora de mostrar en pantalla van precedidos por el identificador Symbol, lo cual puede ser útil por ejemplo para establecer marcas en un código y utilizarlo para depurado del mismo.

```const id = Symbol(‘identificador único’); //Asignamos a id el nombre identificador único.
console.log(id); 
Output: Symbol(identificador único) /*Lo mostramos en pantalla. Nótese que antes del identificador nos muestra la etiqueta Symbol.*/
```


* -**Matrices**. Conjunto de una serie de datos, caracterizados por estar envueltos por sendos corchetes, separados por comas.

`let array = [“rojo”, “verde”, “azul”];`

No tiene porqué ser un conjunto de textos, sino que también podríamos verlo así:

`let array2 = [12, 36, 97];`

A tener en cuenta siempre que, debido a la flexibilidad del propio lenguaje Javascript, el dato  asignado puede variar con el tiempo, pasando de un string a un numérico, o un booleano.
Sirva el siguiente ejemplo como muestra:

```let x = “hola que hase”;
let x = 3.141592653;
let x = True;
```

A continuación se muestra en una imagen de la significativa variedad de tipología de datos que acepta el lenguaje de programación JavaScript.
![Tipología datos JS](https://www.aprenderaprogramar.com/images/stories/Cursos/CU011/CU01112E_1.png)

# **¿Cuáles son las tres funciones de String en JS?**

Las funciones de String se refiere a todas aquellas funciones o métodos que están relacionados con la modificación de cadenas de caracteres en la programación.
Así, existirán funciones que nos permitan conocer la longitud de la cadena de caracteres, añadir texto, repetirlo, tomar parte de ese texto, dividirlo, modificarlo en general en todos sus aspectos.

Existen innumerables funciones de string que se dedican a estas tareas, pero aquí señalaremos las principales.
Un listado de todas ellas se puede chequear en el siguiente enlace:
[Enlace listado funciones string](https://www.w3schools.com/jsref/jsref_obj_string.asp)

En el enunciado habla de las 3 funciones de JavaScript; hay muchísimos métodos relacionados con String; a continuación acompaña un resumen de las variantes más utilizadas:

- length: Cuenta los caracteres que conforman el string, y nos da el número total de ellos.
Muy útil para innumerables tareas, como pudiera ser en un editor de texto conocer el número total de caracteres.

```const cadena = “Hola mundo”;
console.log(cadena.length); /*Nos dará el número total de caracteres (incluidos espacios en blanco) que conforman la constante cadena. (10)*/
```

- charAt: Nos devuelve el caracter que está en una posición determinada dentro de la cadena de caracteres a la que hagamos referencia. Hay que tener en cuenta que la posición 0 nos indica el primer caracter de la cadena.

```const cadena = “Hola mundo”;
console.log(cadena.charAt(1)); /*Nos va a devolver el caracter “o”, que es el que ocupa la posición 1 en el string “Hola mundo”..*/
```

- indexOf: Nos devuelve la posición en la que se encuentra la cadena que le hemos introducido y que estamos buscando. Útil en editores de texto para buscar un contenido determinado.

```const cadena = “Hola mundo”;
console.log(cadena.indexOf(“mundo”)); /*Buscamos la cadena mundo. A través de este recurso nos indica que mundo figura en la posición 5. Siempre hay que tener en cuenta que partimos del índice 0.*/
```

- **substring**: Nos devolverá el resto de la cadena a partir de una posición que le indiquemos.

```const cadena = “Hola mundo”;
console.log(cadena.substring(5)); /*Nos devuelve el string que alberga cadena a partir de la posición 5. “mundo”.*/
```

- slice: Un método muy versátil y potente. Nos devuelve la cadena de caracteres a partir del punto que le indiquemos. También podríamos indicarle un punto de inicio y un punto final para que nos muestre el texto que hay en ese intervalo. Podemos también jugar con puntos finales negativos, indicándole así al recurso que iniciará el conteo por el final; se acompaña ejemplo..

```const cadena = “Hola mundo”;
console.log(cadena.slice(5)); /*Nos muestra el contenido de la const cadena a partir de la posición 5. “mundo”.*/
```

```const cadena = “Hola mundo”;
console.log(cadena.slice(2, -2)); /*Nos muestra el contenido de la cadena comprendido entre la posición inicial 2, y la posición final -2. “la mun”. Hay que tener en cuenta que el índice -1 corresponde siempre con el último carácter de la cadena.*/
```
- to UpperCase: Convierte toda la cadena a mayúsculas.

```const cadena = “Hola mundo”;
console.log(cadena.toUpperCase()); //Nos dará como resultado “HOLA MUNDO”.
```

- toLowerCase: Convierte toda la cadena a minúsculas.

```const cadena = “Hola mundo”;
console.log(cadena.toLowerCase()); //Nos convierte cadena a minúsculas. “hola mundo”.
```

- trim: Le limpia la paja a un texto, eliminando todos los espacios vacíos que no tengan sentido en la cadena de caracteres.

```const cadena = “ Hola mundo “;
console.log(cadena.trim()); /*Elimina los espacios vacíos previos a Hola así como también los espacios vacíos tras mundo. “Hola mundo”*/
```

- replace: Sustituye una cadena de caracteres por otra que le indiquemos.

```const cadena = “Hola mundo”;
console.log(cadena.replace(“mundo”, “amigo”)); /*Cambiamos “mundo” por “amigo”. La cadena resultante que nos dará la consola será: ”Hola amigo”.*/
```

- split: Divide el contenido de cadena, utilizando como divisor el caracter que le incluyamos en el argumento (colocado entre comillas y paréntesis). Podría ser útil para separar frases separadas por puntos, segregar clave-objeto de diccionarios, etc.

```const cadena = “Hola,mundo”;
console.log(cadena.split(“,”)); /*Le adjuntamos el separador “,” y a partir de ahí, nos dividirá el texto cada vez que encuentre una coma. Así, el resultado será: [“Hola”, “mundo”]*/
```

# **¿Qué es un condicional?**

Un condicional es una herramienta que nos permite la programación, para elegir/seleccionar entre diferentes opciones según se cumplan una serie de condiciones que nosotros habremos de indicar.

Si se cumplen las condiciones que le indiquemos, se podrá ejecutar una serie de comandos/sentencias que nosotros programaremos; si no se cumplen, el código seguirá probando los condicionales, hasta encontrar uno que satisfaga la condición y ejecute el código que albergue.

Existe una serie limitada de condicionales, aunque basicamente todos comparten la misma estructura de sintáxis, como la que se acompaña en el siguiente código.

```
if (condición) {
    // Código a ejecutar si la condición es verdadera.
} 
else if {
    // En caso de que la primera condición haya sido False, código a ejecutar si la condición es verdadera.
} 
else {
    // Código a ejecutar si ninguna de las condiciones previas se ha cumplido.
}
```
La expresión **if** evalúa la condición especificada entre paréntesis. 
Si la condición es verdadera (**True**), se ejecuta el bloque de código dentro del primer conjunto de llaves { }.
Si la condición es falsa (**False**), el bloque de código dentro del **else** (si está presente) se ejecutará.
Puedes tener múltiples condicionales anidados utilizando **else if**.

Un complemento que lleva aparejado el uso de los condiciones son los comparadores. Éstos son unas partículas que nos permiten afinar las comparaciones a fin de que el cumplimiento de los condicionales sean lo más precisos posibles. Figuran normalmente en el inicio de la estructura del 
condicional, y debido a su número aportaré un ejemplo de algunos, mostrando su funcionamiento:

+ Igualdad (==): Compara si dos valores son iguales, convirtiendo los tipos de datos según sea necesario.

```
let x = 10;
if (x == 10) {
    console.log("x es igual a 10");
}
```

+ Igualdad estricta (===): Compara si dos valores son iguales sin realizar conversión de tipos. Los valores deben tener el mismo tipo de dato y el mismo valor.

```
let x = 10;
if (x === 10) {
    console.log("x es igual a 10");
}
```
+ Distinto (!=): Compara si dos valores no son iguales, convirtiendo los tipos de datos según sea necesario.

```
let x = 10;
if (x != 5) {
    console.log("x no es igual a 5");
}
```

+ Distinto estricto (!==): Compara si dos valores no son iguales sin realizar conversión de tipos. Los valores deben tener el mismo tipo de dato o el mismo valor.

```
let x = 10;
if (x !== "10") {
    console.log("x no es igual a '10'");
}
```

+ Mayor que (>): Compara si un valor es mayor que otro.

```
let x = 10;
if (x > 5) {
    console.log("x es mayor que 5");
}
```

+ Menor que (<): Compara si un valor es menor que otro.

```
let x = 10;
if (x < 15) {
    console.log("x es menor que 15");
}
```

+ Mayor o igual que (>=): Compara si un valor es mayor o igual que otro.
```
let x = 10;
if (x >= 10) {
    console.log("x es mayor o igual que 10");
}
```

+ Menor o igual que (<=): Compara si un valor es menor o igual que otro.
```
let x = 10;
if (x <= 20) {
    console.log("x es menor o igual que 20");
}
```
+ Operador concatenador: Reseñar también un operador que funciona como una particula para concatenar condiciones. Gracias a él se puede hacer una serie de varias comparaciones en la misma linea, y siempre que no sean demasiadas el código se leerá/interpretará de forma asequible.

```
let decena = 10;
let cinco = 5;
let veintena = 20;

if (decena > cinco && decena < veintena) {
    console.log("decena está entre cinco y veintena");
} else {
    console.log("decena no está entre cinco y veintena");
}
```
En este caso el condicional **if** tendrá que cumplir que decena sea mayor que cinco Y también que decena esa menor que veintena. En el caso de que así sea, podrá ejecutar la línea de código propia del if, mostrando en pantalla ""decena está entre cinco y veintena".

En caso de que no se cumpla, se ejecutará **else**, con el mensaje "decena no está entre cinco y veintena".


Dentro de la casuística de la programación de los condicionales, puede haber diferentes versiones de código. Un listado de los mismos se presenta a continuación:

- **Condición simple**: Como hemos visto antes en la estructura del código condicional, tras haber asignado un valor a una variable, vamos a compararla con la condición primera (if). En el caso de que edad sea mayor o igual a 18, nos devolverá el mensaje "Eres mayor de edad".
Si esa primera comparación no se cumple, saltará al siguiente condicional (else).
La interpretación de else es "en el caso de que no se cumpla (True) la anterior condición, ejecuta el código que aparece dentro de else"; que sería devolver el mensaje "Eres menor de edad".

```
let edad = 18;

if (edad >= 18) {
    console.log("Eres mayor de edad");
} else {
    console.log("Eres menor de edad");
}
```

- **Condición con múltiples casos**: Se utilizan todos los condicionales (**if, else, else if**) en un mismo ejemplo. Consultamos acerca de la variable hora; en el primer condicional (if) se compara la hora con las 12, en caso de que hora sea menor, nos da el mensaje "Buenos días".
Si no se cumple esa primera premisa, salta a la siguiente (else if), si hora es menor que 18 nos ejecutará el mensaje "Buenas tardes".
Finalmente, en el caso de que ninguna de las condiciones previas se hayan cumplido, se interpretará else como "Ya que no se han cumplido las anteriores" imprime "Buenas noches".

```
let hora = 14;

if (hora < 12) {
    console.log("Buenos días");
} else if (hora < 18) {
    console.log("Buenas tardes");
} else {
    console.log("Buenas noches");
}
```
- **Condición con operador ternario**: Toda la estructura condicional complementada en la misma línea. Se recomienda su uso en sintáxis sincellas, pues de lo contrario tiene a complicarse su interpretación, dejando de ser una ventaja su implementación.
Se acompaña una descripción más exhaustiva en este mismo ejercicio en una pregunta dedicada a los operadores ternarios.

```
let esDiaLaboral = true;
let mensaje = esDiaLaboral ? "Debes ir a trabajar" : "Puedes descansar en casa";
console.log(mensaje);
```

- **Condición con múltiples condiciones**: Usamos los diferentes tipos de condicionales en el mismo código. If (si se cumple tal condición), else if (en el caso de que no se haya cumplido la primera condición, y se cumpla en esta línea de código) y else (en el caso de que ninguna de las condiciones previas se haya cumplido, ejecuta el código que sigue).

```
let dia = "Lunes";

if (dia === "Lunes" || dia === "Martes") {
    console.log("Es el inicio de la semana");
} else if (dia === "Viernes") {
    console.log("Es casi fin de semana");
} else {
    console.log("Es un día normal");
}
```

Se plantea a continuación otro ejemplo de código en el que se implementan los 3 tipos diferentes de condicionales. Adjunto la explicación al mismo de forma separada, para que aparezca más limpio el código y sea más facil interpretarlo:

```
/*Establecemos un valor para el concepto edad.
Primer condicional. Si (if) la edad es mejor de 18, ejecutará el código que acompaña seguidamente, e imprimirá “Eres una persona menor de edad (niñ@ o joven)”.
En caso de que no se cumpla la anterior condición, saltará a esta línea (else if) . Si se cumple que edad está comprendida entre 18 y 65 años, se ejecutará el código que le sigue, imprimiendo en pantalla “Eres una persona de mediana de edad (Adulta)”
Si ninguna de los condicionales anteriores se cumplen, este último (else) ejecutará el código que tenga inmediatamente después de él. Por ello imprimirá: “Eres una persona mayor”.*/

let edad = 86; 

if (edad < 18) { 
console.log(“Eres una persona menor de edad (niñ@ o joven)”); 
}

else if (edad >= 18 && edad < 65) { 
console.log(“Eres una persona de mediana de edad (Adulta)”); 
} 

else {
console.log(“Eres una persona mayor”);
} 
```

# **Qué es un operador ternario?**

Es una forma especial de declarar un condicional, en el cual están incluidas tanto la condición, como las opciones de que ésta sea verdadera o falsa con sus respectivas ejecuciones de código en cada una de ellas.

La estructura es:
```
variable [a > b] ? “a es mayor que b” : “b es mayor que a”;
``` 

Un ejemplo sería este:

```const edad = 20;
const mensaje = edad >= 18 ? “Eres mayor de edad” : “Eres menor de edad”;
/*La constante mensaje tomará el valor que resulte de evaluar si edad es mayor o igual a 20. 
En este caso, mensaje almacenará “Eres mayor de edad”*/
console.log(mensaje); 
// Muestra “Eres mayor de edad”
```

Tiene la ventaja que, en una sola línea y de un vistazo, se puede interpretar la labor que hace, ahorrándo código, resultando sumamente legible, conciso y útil.

Se pueden concatenar más condicionales, pero a medida que vayamos alargando la sentencia, iremos restando la legibilidad de la misma. Otro ejemplo:

```let edad = 8;
var mensaje = edad>=20 ? “Tienes 20 ó más años” : (edad >=10 ? “Tienes entre 19 y 10 años” : “Tienes menos de 10 años”);
/*Hace una primera evaluación de la edad, como 8 < 20, pasa al siguiente condicional, pero como no se cumple 8 <=10, pasa a asignar a mensaje el texto “Tienes menos de 10 años”.*/
console.log(mensaje); //Muestra el mensaje “Tienes menos de 10 años”
```
 
# **¿Cuál es la diferencia entre una declaración de función y una expresión de función?**

- Expresión de función: Se le llama expresión de función cuando definimos una función como una asignación de una variable, un argumento de función o como parte de una expresión más amplia.

```
const resta = function(a, b) { 
//Esta expresión de función viene definida por estar siendo asignada a la constante resta.
return a - b; 
};
```
- Declaracion de función: Siempre que se inicia la creación de la función con function seguida de un nombre y unos argumentos. Significará además que la función creada podrá ser invocada incluso antes de que se defina en el código, algo que con una expresión de función nos generaría un error.

```
function suma(a, b) { 
/*Se cumple que creamos la función con function, seguida de un nombre, y unos argumentos. que nos devolverá en este caso ambos argumentos sumados.*/
return a + b; 
} 
```
Las diferencias son esencialmente:

-La estructura de la sintáxis diferente:
Declaración de función: Function nombre (argumentos)
Expresión de función: Definición variable/constante = argumento de función / expresiones necesarias, etc. Siempre situada después del simbolo =.

-Como trata la ejecución del programa la forma preferente a la declaración de función (sin ni siquiera haber sido definida), respecto a la expresión de función.

# **¿Qué es la palabra clave “this” en JS?**

Para entender bien this hay que tener en cuenta el contexto en el cual se está utilizando; un concepto que hasta ahora no le habíamos dado la importancia que merece, pues éste es imprescindible para entender bien a this.

Hay un término, denominado ámbito global que hace referencia al lugar donde se está ejecutando el código en ese momento.
En el contexto del navegador, el ámbito global es la propia ventana del navegador (window).

Teniendo en cuenta esto, si estamos ejecutando código en un navegador, y llamamos a this -fuera de una función- el resultado que vamos a tener es la propia ventana (window).

Este ejemplo ilustraría lo que estamos comentando:

```
/*Estamos introduciendo código en el navegador en el contexto de ámbito global, sin ejecutar ningún tipo de función, y haciendo referencia a this.*/

console.log(this === window); 
/*Nos da como resultado True, haciendo ver que this, 
en ese entorno, equivale/es igual a la propia ventana/navegador en el que estamos trabajando.*/
```

This es un camaleón cuyo color/significado/valor va a depender siempre del entorno que le rodee en el momento en que se le llama.

Los siguientes ejemplos tratan de aclarar los distintos valores y comportamientos que va a tener, según el escenario/contexto en el que se le invoque.

- Método de objeto: This se refiere al propio objeto en el que se está ejecutando el método.

```const objeto = {
nombre: “Juan”,
saludar: function() {
console.log(“Hola, mi nombre es “ + this.nombre);
}
};

objeto.saludar(); // Esto imprimirá “Hola, mi nombre es Juan”
```
- Función constructora: This se refiere a la instancia del objeto que se está creando.

```function Persona(nombre) {
this.nombre = nombre;
this.saludar = function() {
console.log(“Hola, mi nombre es “ + this.nombre);
};
}

const juan = new Persona(“Juan”);
juan.saludar(); // Esto imprimirá “Hola, mi nombre es Juan”
```
- Función flecha dentro de un objeto: This se refiere al this del contexto en el que se define la función flecha, no al objeto en si.

```const objeto = {
nombre: “Juan”,
saludar: () => {
console.log(“Hola, mi nombre es “ + this.nombre);
}
};

objeto.saludar(); // Esto imprimirá “Hola, mi nombre es undefined”.
```
<div title="MDH:PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgdGV4dC1hbGlnbjogY2VudGVy OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsg bWFyZ2luLWJvdHRvbTogMHB0OyI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTQuNXB0OyBmb250 LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFj a2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250 LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5v bmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+Q0hF Q0tQT0lOVCA8L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTMuNXB0OyBmb250LWZhbWls eTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3Vu ZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxl OiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZl cnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+Nzwvc3Bhbj48 L3A+PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgdGV4dC1hbGlnbjogY2Vu dGVyOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBw dDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PGJyPjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUt aGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdp bi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PGJyPjwvcD48cCBkaXI9Imx0ciIgc3R5 bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0 MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PHNwYW4gc3R5bGU9ImZv bnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29s b3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBm b250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFs OyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUt c3BhY2U6IHByZS13cmFwOyI+wr9RdcOpIGRpZmVyZW5jaWEgYSBKYXZhc2NyaXB0IGRlIGN1YWxx dWllciBvdHJvIGxlbmd1YWplIGRlIHByb2dyYW1hY2nDs24/PC9zcGFuPjwvcD48cCBkaXI9Imx0 ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAy NDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PGJyPjwvcD48 cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiBy Z2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+ PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwg c2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4 MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNDAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQt dmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBi YXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+RXMgZWwgw7puaWNvIGxlbmd1YWplIGRl IHByb2dyYW1hY2nDs24gcXVlIG5vcyBwZXJtaXRlIHByb2dyYW1hciBkaXJlY3RhbWVudGUgZW4g ZWwgY2xpZW50ZSB3ZWIgZGVsIG5hdmVnYWRvci4gU2UgZGljZSBxdWUgdXRpbGl6YSB1biBsZW5n dWFqZSBpbnRlcnByZXRhZG8uIFF1aWVyZSBkZWNpciBlc3RvIHF1ZSBzZSB2YSBlamVjdXRhbmRv IGVsIGPDs2RpZ28gYSBtZWRpZGEgcXVlIHNlIHZhIGludHJvZHVjaWVuZG8sIHNpbiBuZWNlc2lk YWQgZGUgcHJvZ3JhbWFzIHBhcmEgY29tcGlsYXIgZWwgY8OzZGlnbyB5IGhhY2VybG8gZWplY3V0 YWJsZS48L3NwYW4+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJh Y2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJn aW4tYm90dG9tOiAwcHQ7Ij48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFt aWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3Jv dW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5 bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsg dmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij5ObyBpbXBv cnRhIGVsIHNpc3RlbWEgb3BlcmF0aXZvIHF1ZSB1dGlsaWNlbW9zLCBwdWVzIGNvbW8gaGVtb3Mg ZGljaG8sIHN1cyDDum5pY2FzIG5lY2VzaWRhZGVzIHNvbiB1bmEgY29uZXhpw7NuIGEgaW50ZXJu ZXQgeSBlbCBwcm9waW8gbmF2ZWdhZG9yLjwvc3Bhbj48L3A+PHAgZGlyPSJsdHIiIHN0eWxlPSJs aW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwgMjQwLCAyNDApOyBt YXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxicj48L3A+PHAgZGlyPSJsdHIi IHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwgMjQw LCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxzcGFuIHN0eWxl PSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7 IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgz KTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5v cm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdo aXRlLXNwYWNlOiBwcmUtd3JhcDsiPkVsIG5hdmVnYWRvciBlbnRpZW5kZSBkaXJlY3RhbWVudGUg ZWwgY8OzZGlnbyBxdWUgbGUgaW50cm9kdWNpbW9zLCBzaW4gaW1wb3J0YXJub3MgZWwgdHJhYmFq YXIgZW4gd2luZG93cywgbGludXgsIG1hYywgZXRjOyBlbnRyZSBzdXMgY2FyYWN0ZXLDrXN0aWNh cyB0YW1iacOpbiBlc3TDoW46PC9zcGFuPjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVp Z2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10 b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PGJyPjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9 ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7 IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PHNwYW4gc3R5bGU9ImZvbnQt c2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6 IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250 LXdlaWdodDogNDAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0 ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3Bh Y2U6IHByZS13cmFwOyI+LUxlbmd1YWplIGRlIHByb2dyYW1hY2nDs24gb3JpZW50YWRvIGEgb2Jq ZXRvcy4gTm9zIHBlcm1pdGUgdHJhdGFyIGNhZGEgb2JqZXRvIGRlIGZvcm1hIOKAnGVuY2Fwc3Vs YWRh4oCdLCBwZXJtaXRpw6luZG9ub3MgdW5hIG1lam9yIG9yZ2FuaXphY2nDs24sIDxzcGFuIHpl dW00YzQ9IlBSXzEwOV8wIiBkYXRhLWRkbndhYj0iUFJfMTA5XzAiIGFyaWEtaW52YWxpZD0iZ3Jh bW1hciIgY2xhc3M9IkxtIG5nIj50ZW5lciBjw7NkaWdvPC9zcGFuPiBtw6FzIG9yZGVuYWRvIHkg bWF5b3IgZmFjaWxpZGFkIHBhcmEgaW50ZXJwcmV0YXJsbyBncmFjaWFzIGEgc3UgPHNwYW4gemV1 bTRjND0iUFJfMTEwXzAiIGRhdGEtZGRud2FiPSJQUl8xMTBfMCIgYXJpYS1pbnZhbGlkPSJzcGVs bGluZyIgY2xhc3M9IkxJIG5nIj5zaW50w6F4aXM8L3NwYW4+Ljwvc3Bhbj48L3A+PHAgZGlyPSJs dHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwg MjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxicj48L3A+ PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjog cmdiKDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsi PjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQs IHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigx ODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250 LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjog YmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPi1HcmFuIG7Dum1lcm8gZGUgPHNwYW4g emV1bTRjND0iUFJfMTExXzAiIGRhdGEtZGRud2FiPSJQUl8xMTFfMCIgYXJpYS1pbnZhbGlkPSJn cmFtbWFyIiBjbGFzcz0iTG0gbmciPkFQaXM8L3NwYW4+IGNyZWFkYXMgcGFyYSBmdW5jaW9uZXMg dGFuIGhhYml0dWFsZXMgY29tbyBwYWdvcyBzZWd1cm9zIGVuIHBhc2FyZWxhcywgbW90b3JlcyBk ZSBiw7pzcXVlZGEsIHJlZGVzIHNvY2lhbGVzLCBldGPigKY8L3NwYW4+PC9wPjxwIGRpcj0ibHRy IiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0 MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9wPjxw IGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJn YigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48 c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBz YW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgz LCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12 YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJh c2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij4tQ2FudGlkYWQgaW5nZW50ZSBkZSBsaWJy ZXLDrWFzIHkgZGUgZnJhbWV3b3JrcywgcXVlIGhhbiBpZG8gZW5yaXF1ZWNpZW5kbyB5IGhhY2ll bmRvIG3DoXMgZ3JhbmRlIGxhIGZpZ3VyYSBkZSBlc3RlIGxlbmd1YWplOyBmYWNpbGl0YW5kbyBl bCBjcmVhciBhcGxpY2FjaW9uZXMgZ3JhY2lhcyBhIHRvZG8gZWwgdHJhYmFqbyBkZSBsYSBjb211 bmlkYWQgPHNwYW4gemV1bTRjND0iUFJfMTEyXzAiIGRhdGEtZGRud2FiPSJQUl8xMTJfMCIgYXJp YS1pbnZhbGlkPSJncmFtbWFyIiBjbGFzcz0iTG0gbmciPnByb2dyYW1hZG9yYSBoYSBkZXNhcnJv bGxhZG88L3NwYW4+IHByZXZpYW1lbnRlLjwvc3Bhbj48L3A+PHAgZGlyPSJsdHIiIHN0eWxlPSJs aW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwgMjQwLCAyNDApOyBt YXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxicj48L3A+PHAgZGlyPSJsdHIi IHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwgMjQw LCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxzcGFuIHN0eWxl PSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7 IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgz KTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5v cm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdo aXRlLXNwYWNlOiBwcmUtd3JhcDsiPi1Bc2luY3JvbsOtYS4gWWEgcXVlIHNlIGVqZWN1dGEgZGUg bWFuZXJhIHNlY3VlbmNpYWwsIHkgcGFyYSBzdXBlcmFyIGVzZSBjdWVsbG8gZGUgYm90ZWxsYSBl biBjdWFudG8gYSB2ZWxvY2lkYWQgZGUgZWplY3VjacOzbiwgcGVybWl0ZSBsYW56YXIgdmFyaW9z IHByb2Nlc29zIGEgbGEgdmV6LCBwZXJtaXRpZW5kbyBxdWUgZXN0YSBtdWx0aXRhcmVhIGNvbXBl bnNlJm5ic3A7IGVzYSBkZXN2ZW50YWphIGluaWNpYWwgZGUgbGEgZWplY3VjacOzbiBkZSBjw7Nk aWdvIGzDrW5lYSBhIGzDrW5lYS48L3NwYW4+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1o ZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2lu LXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHls ZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQw KTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48c3BhbiBzdHlsZT0iZm9u dC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xv cjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZv bnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7 IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1z cGFjZTogcHJlLXdyYXA7Ij4tQW1pZ2FibGUgY29uIGJhc2VzIGRlIGRhdG9zIHRhbnRvIFNRTCBj b21vIG5vIFNRTC48L3NwYW4+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEu Mzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0 OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1o ZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2lu LXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHls ZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQw KTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9wPjxwIGRpcj0i bHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAs IDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9w PjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6 IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7 Ij48YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91 bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90 dG9tOiAwcHQ7Ij48YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7 IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBt YXJnaW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWln aHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRv cDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0i bGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsg bWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9wPjxwIGRpcj0ibHRy IiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0 MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9wPjxw IGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJn YigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48 YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQt Y29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9t OiAwcHQ7Ij48YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJh Y2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJn aW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6 IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDog MHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGlu ZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFy Z2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48c3BhbiBzdHlsZT0iZm9udC1zaXpl OiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdi KDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2Vp Z2h0OiA3MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQt ZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTog cHJlLXdyYXA7Ij7Cv0N1w6FsZXMgc29uIGFsZ3Vub3MgdGlwb3MgZGUgZGF0b3MgSlM/PC9zcGFu PjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNv bG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTog MHB0OyI+PGJyPjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNr Z3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2lu LWJvdHRvbTogMHB0OyI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWls eTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3Vu ZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxl OiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZl cnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+LU51bcOpcmlj b3MuIDwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBN b250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNv bG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5v cm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGlj YWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij5ZYSBzZWFuIG7Dum1l cm9zIGVudGVyb3MgbyBkZWNpbWFsZXMsIHRvZG8gbG8gcmVsYWNpb25hZG8gY29uIGxvcyBuw7pt ZXJvcyBzZSBhbG9qYXLDoW4gZW4gZXN0ZSB0aXBvIGRlIGRhdG9zLjwvc3Bhbj48L3A+PHAgZGly PSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0 MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxicj48 L3A+PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xv cjogcmdiKDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBw dDsiPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDEwLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJy YXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJn YigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBm b250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGln bjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPmxldCA8c3BhbiB6ZXVtNGM0PSJQ Ul8xMTNfMCIgZGF0YS1kZG53YWI9IlBSXzExM18wIiBhcmlhLWludmFsaWQ9ImdyYW1tYXIiIGNs YXNzPSJMbSBuZyI+bnVtZXJvPC9zcGFuPiA9IDEyMzQ1Ozwvc3Bhbj48L3A+PHAgZGlyPSJsdHIi IHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwgMjQw LCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxzcGFuIHN0eWxl PSJmb250LXNpemU6IDEwLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7 IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgz KTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5v cm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdo aXRlLXNwYWNlOiBwcmUtd3JhcDsiPnZhciBkZWNpID0gMTMsNDc7PC9zcGFuPjwvcD48cCBkaXI9 Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQw LCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PGJyPjwv cD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9y OiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0 OyI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJh dCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdi KDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZv bnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWdu OiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+LUNhZGVuYS4gPC9zcGFuPjxzcGFu IHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMt c2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4 MywgMTgzKTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlh bnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxp bmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPkFsbWFjZW5hIGNhcmFjdGVyZXMgZW4gc3UgaW50 ZXJpb3I7IHB1ZWRlIGVzdGFyIGNvbXB1ZXN0byBwb3IgY2FyYWN0ZXJlcyBvIG7Dum1lcm9zLCBw ZXJvIHNpZW1wcmUgZGVudHJvIGRlIHVuYSBjYWRlbmEgZGUgdGV4dG8gbyA8L3NwYW4+PHNwYW4g c3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1z ZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgz LCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFu dDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGlu ZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+c3RyaW5nPC9zcGFuPjxzcGFuIHN0eWxlPSJmb250 LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9y OiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9u dC13ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsg dGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNw YWNlOiBwcmUtd3JhcDsiPi48L3NwYW4+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWln aHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRv cDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMC41 cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAs IDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3 MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3Jh dGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdy YXA7Ij5sZXQgc3RyaW5nID0g4oCcaG9sYSBxdWUgdGFs4oCdOzwvc3Bhbj48L3A+PHAgZGlyPSJs dHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwg MjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxicj48L3A+ PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjog cmdiKDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsi PjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQs IHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigx ODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250 LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjog YmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPi1Cb29sZWFub3MuPC9zcGFuPjxzcGFu IHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMt c2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4 MywgMTgzKTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlh bnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxp bmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPlPDs2xvIHB1ZWRlbiBhbGJlcmdhciB1bm8gZGUg bG9zIGRvcyB2YWxvcmVzOiA8L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBm b250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsg YmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBm b250LXN0eWxlOiBpdGFsaWM7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246 IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+ VmVyZGFkZXJvIDwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFt aWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3Jv dW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5 bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsg dmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij5vIDwvc3Bh bj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0 LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2Io MTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZvbnQtc3R5bGU6IGl0YWxpYzsgZm9u dC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246 IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij5GYWxzbzwvc3Bhbj48c3BhbiBzdHls ZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlm OyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4 Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBu b3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3 aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij4uPC9zcGFuPjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9Imxp bmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1h cmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6 ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJn YigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdl aWdodDogNDAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0 LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6 IHByZS13cmFwOyI+U2kgbGEgZnVuY2nDs24sIHZhcmlhYmxlLCBzZW50ZW5jaWEsIGNvbmRpY2lv bmFsLCBldGMgc2UgY3VtcGxlIGVzIDwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41 cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAs IDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3 MDA7IGZvbnQtc3R5bGU6IGl0YWxpYzsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3Jh dGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdy YXA7Ij5UcnVlPC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1p bHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91 bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1zdHls ZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2 ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPiwgZGUgbG8g Y29udHJhcmlvIGVsIHZhbG9yIGVzIDwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41 cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAs IDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3 MDA7IGZvbnQtc3R5bGU6IGl0YWxpYzsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3Jh dGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdy YXA7Ij5GYWxzZTwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFt aWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3Jv dW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5 bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsg dmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij4uPC9zcGFu PjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNv bG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTog MHB0OyI+PGJyPjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNr Z3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2lu LWJvdHRvbTogMHB0OyI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWls eTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3Vu ZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxl OiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZl cnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+bGV0IGVzRGlh TGFib3JhbCA9IHRydWU7PC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9u dC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJh Y2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9u dC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBu b25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPjxz cGFuIGNsYXNzPSJnbWFpbC1BcHBsZS10YWItc3BhbiIgc3R5bGU9IndoaXRlLXNwYWNlOiBwcmU7 Ij4JPC9zcGFuPjwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFt aWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3Jv dW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5 bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsg dmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij4vL3NlIGFz aWduYSBlbCB2YWxvciBWZXJkYWRlcm8gYSBlc0RpYUxhYm9yYWw8L3NwYW4+PC9wPjxwIGRpcj0i bHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAs IDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48c3BhbiBz dHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNl cmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMs IDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50 OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5l OyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij5sZXQgPHNwYW4gemV1bTRjND0iUFJfMTE0XzAiIGRh dGEtZGRud2FiPSJQUl8xMTRfMCIgYXJpYS1pbnZhbGlkPSJzcGVsbGluZyIgY2xhc3M9IkxJIG5n Ij50aWVuZVZhY2FjaW9uZXM8L3NwYW4+ID0gZmFsc2U7Jm5ic3A7IDwvc3Bhbj48c3BhbiBzdHls ZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlm OyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4 Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBu b3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3 aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij4vL3NlIGFzaWduYSBGYWxzbyBhIDxzcGFuIHpldW00YzQ9 IlBSXzExNV8wIiBkYXRhLWRkbndhYj0iUFJfMTE1XzAiIGFyaWEtaW52YWxpZD0ic3BlbGxpbmci IGNsYXNzPSJMSSBuZyI+dGllbmVWYWNhY2lvbmVzPC9zcGFuPjwvc3Bhbj48L3A+PHAgZGlyPSJs dHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwg MjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxicj48L3A+ PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjog cmdiKDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsi PjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQs IHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigx ODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250 LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjog YmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPmlmIChlc0RpYUxhYm9yYWwgJmFtcDsm YW1wOyAhdGllbmVWYWNhY2lvbmVzKSB7ICZuYnNwOyA8L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQt c2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6 IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250 LXdlaWdodDogNDAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0 ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3Bh Y2U6IHByZS13cmFwOyI+Ly9TaSBzZSBjdW1wbGUgcXVlIGVzIGTDrWEgbGFib3JhbCB5PC9zcGFu PjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNv bG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTog MHB0OyI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNl cnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjog cmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7 IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFs aWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+Jm5ic3A7Jm5ic3A7Y29uc29s ZS5sb2coIkRlYmVzIGlyIGEgdHJhYmFqYXIiKTsmbmJzcDsgJm5ic3A7ICZuYnNwOyAmbmJzcDsg Jm5ic3A7IDwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5 OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5k LWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6 IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVy dGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij4vL3F1ZSBubyBl cyBmZXN0aXZvLCBpbXByaW1pcsOhIGVuIGNvbnNvbGE8L3NwYW4+PC9wPjxwIGRpcj0ibHRyIiBz dHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwg MjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48c3BhbiBzdHlsZT0i Zm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBj b2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7 IGZvbnQtd2VpZ2h0OiA3MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3Jt YWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0 ZS1zcGFjZTogcHJlLXdyYXA7Ij59IGVsc2Ugezwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXpl OiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdi KDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2Vp Z2h0OiA3MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQt ZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTog cHJlLXdyYXA7Ij48c3BhbiBjbGFzcz0iZ21haWwtQXBwbGUtdGFiLXNwYW4iIHN0eWxlPSJ3aGl0 ZS1zcGFjZTogcHJlOyI+CTwvc3Bhbj48L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEu NXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAw LCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDog NzAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29y YXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13 cmFwOyI+PHNwYW4gY2xhc3M9ImdtYWlsLUFwcGxlLXRhYi1zcGFuIiBzdHlsZT0id2hpdGUtc3Bh Y2U6IHByZTsiPgk8L3NwYW4+PC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsg Zm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7 IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsg Zm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9u OiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsi PjxzcGFuIGNsYXNzPSJnbWFpbC1BcHBsZS10YWItc3BhbiIgc3R5bGU9IndoaXRlLXNwYWNlOiBw cmU7Ij4JPC9zcGFuPjwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQt ZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNr Z3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZvbnQt c3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9u ZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij48c3Bh biBjbGFzcz0iZ21haWwtQXBwbGUtdGFiLXNwYW4iIHN0eWxlPSJ3aGl0ZS1zcGFjZTogcHJlOyI+ CTwvc3Bhbj48L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWls eTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3Vu ZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxl OiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZl cnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+PHNwYW4gY2xh c3M9ImdtYWlsLUFwcGxlLXRhYi1zcGFuIiBzdHlsZT0id2hpdGUtc3BhY2U6IHByZTsiPgk8L3Nw YW4+PC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1v bnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29s b3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9y bWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNh bC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPiAmbmJzcDsgJm5ic3A7 ICZuYnNwOyA8L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWls eTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3Vu ZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNDAwOyBmb250LXN0eWxl OiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZl cnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+Ly8g4oCcRGVi ZXMgaXIgYSB0cmFiYWphcuKAnTwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7 IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDAp OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7 IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlv bjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7 Ij48c3BhbiBjbGFzcz0iZ21haWwtQXBwbGUtdGFiLXNwYW4iIHN0eWxlPSJ3aGl0ZS1zcGFjZTog cHJlOyI+CTwvc3Bhbj48L3NwYW4+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6 IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDog MHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7 IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDAp OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7 IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlv bjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7 Ij4mbmJzcDsmbmJzcDtjb25zb2xlLmxvZygiwqFEaXNmcnV0YSB0dXMgdmFjYWNpb25lcyEiKTsg PC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRz ZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6 IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTogbm9ybWFs OyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1h bGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPi8vRGUgbG8gY29udHJhcmlv IGVudGllbmRlIHF1ZSBzb24gdmFjYS08L3NwYW4+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGlu ZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFy Z2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48c3BhbiBzdHlsZT0iZm9udC1zaXpl OiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdi KDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2Vp Z2h0OiA3MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQt ZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTog cHJlLXdyYXA7Ij59PC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1m YW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tn cm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1z dHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25l OyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPjxzcGFu IGNsYXNzPSJnbWFpbC1BcHBsZS10YWItc3BhbiIgc3R5bGU9IndoaXRlLXNwYWNlOiBwcmU7Ij4J PC9zcGFuPjwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5 OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5k LWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZvbnQtc3R5bGU6 IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVy dGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij48c3BhbiBjbGFz cz0iZ21haWwtQXBwbGUtdGFiLXNwYW4iIHN0eWxlPSJ3aGl0ZS1zcGFjZTogcHJlOyI+CTwvc3Bh bj48L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9u dHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xv cjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3Jt YWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2Fs LWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+PHNwYW4gY2xhc3M9Imdt YWlsLUFwcGxlLXRhYi1zcGFuIiBzdHlsZT0id2hpdGUtc3BhY2U6IHByZTsiPgk8L3NwYW4+PC9z cGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJy YXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJn YigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBm b250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGln bjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPjxzcGFuIGNsYXNzPSJnbWFpbC1B cHBsZS10YWItc3BhbiIgc3R5bGU9IndoaXRlLXNwYWNlOiBwcmU7Ij4JPC9zcGFuPjwvc3Bhbj48 c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBz YW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgz LCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12 YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJh c2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij48c3BhbiBjbGFzcz0iZ21haWwtQXBwbGUt dGFiLXNwYW4iIHN0eWxlPSJ3aGl0ZS1zcGFjZTogcHJlOyI+CTwvc3Bhbj48L3NwYW4+PHNwYW4g c3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1z ZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgz LCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFu dDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGlu ZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+PHNwYW4gY2xhc3M9ImdtYWlsLUFwcGxlLXRhYi1z cGFuIiBzdHlsZT0id2hpdGUtc3BhY2U6IHByZTsiPgk8L3NwYW4+PC9zcGFuPjxzcGFuIHN0eWxl PSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7 IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgz KTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5v cm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdo aXRlLXNwYWNlOiBwcmUtd3JhcDsiPjxzcGFuIGNsYXNzPSJnbWFpbC1BcHBsZS10YWItc3BhbiIg c3R5bGU9IndoaXRlLXNwYWNlOiBwcmU7Ij4JPC9zcGFuPjwvc3Bhbj48c3BhbiBzdHlsZT0iZm9u dC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xv cjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZv bnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7 IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1z cGFjZTogcHJlLXdyYXA7Ij4vL2Npb25lcywgeSBub3MgbXVlc3RyYSBlbCBtZW5zYWplPC9zcGFu PjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNv bG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTog MHB0OyI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNl cnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjog cmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7 IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFs aWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+PHNwYW4gY2xhc3M9ImdtYWls LUFwcGxlLXRhYi1zcGFuIiBzdHlsZT0id2hpdGUtc3BhY2U6IHByZTsiPgk8L3NwYW4+PC9zcGFu PjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQs IHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigx ODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250 LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjog YmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPjxzcGFuIGNsYXNzPSJnbWFpbC1BcHBs ZS10YWItc3BhbiIgc3R5bGU9IndoaXRlLXNwYWNlOiBwcmU7Ij4JPC9zcGFuPjwvc3Bhbj48c3Bh biBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5z LXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAx ODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJp YW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2Vs aW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij48c3BhbiBjbGFzcz0iZ21haWwtQXBwbGUtdGFi LXNwYW4iIHN0eWxlPSJ3aGl0ZS1zcGFjZTogcHJlOyI+CTwvc3Bhbj48L3NwYW4+PHNwYW4gc3R5 bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJp ZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAx ODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDog bm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsg d2hpdGUtc3BhY2U6IHByZS13cmFwOyI+PHNwYW4gY2xhc3M9ImdtYWlsLUFwcGxlLXRhYi1zcGFu IiBzdHlsZT0id2hpdGUtc3BhY2U6IHByZTsiPgk8L3NwYW4+PC9zcGFuPjxzcGFuIHN0eWxlPSJm b250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNv bG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsg Zm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1h bDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRl LXNwYWNlOiBwcmUtd3JhcDsiPjxzcGFuIGNsYXNzPSJnbWFpbC1BcHBsZS10YWItc3BhbiIgc3R5 bGU9IndoaXRlLXNwYWNlOiBwcmU7Ij4JPC9zcGFuPjwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1z aXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjog cmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQt d2VpZ2h0OiA3MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRl eHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFj ZTogcHJlLXdyYXA7Ij48c3BhbiBjbGFzcz0iZ21haWwtQXBwbGUtdGFiLXNwYW4iIHN0eWxlPSJ3 aGl0ZS1zcGFjZTogcHJlOyI+CTwvc3Bhbj48L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTog MTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigw LCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdo dDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRl Y29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHBy ZS13cmFwOyI+PHNwYW4gY2xhc3M9ImdtYWlsLUFwcGxlLXRhYi1zcGFuIiBzdHlsZT0id2hpdGUt c3BhY2U6IHByZTsiPgk8L3NwYW4+PC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVw dDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwg MCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDQw MDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0 aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3Jh cDsiPi8v4oCdRGlzZnJ1dGEgdHVzIHZhY2FjaW9uZXMh4oCdPC9zcGFuPjwvcD48cCBkaXI9Imx0 ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAy NDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PGJyPjwvcD48 cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiBy Z2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+ PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwg c2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4 MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQt dmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBi YXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+LU51bG9zLjwvc3Bhbj48c3BhbiBzdHls ZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlm OyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4 Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBu b3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3 aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij4gUHVlZGVuIGV4aXN0aXIgbW9tZW50b3MgZW4gbG9zIGN1 YWxlcyBuZWNlc2l0YW1vcyBxdWUgZWwgdmFsb3IgYXNpZ25hZG8gYSB1bmEgdmFyaWFibGUsIHNl YSBudWxvLiBQYXJhIGVsbG8gY29udGFtb3MgY29uIGVzdGUgdGlwbyBkZSBkYXRvLjwvc3Bhbj48 L3A+PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xv cjogcmdiKDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBw dDsiPjxicj48L3A+PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dy b3VuZC1jb2xvcjogcmdiKDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1i b3R0b206IDBwdDsiPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDEwLjVwdDsgZm9udC1mYW1pbHk6 IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQt Y29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTog bm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0 aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPmxldCA8c3BhbiB6 ZXVtNGM0PSJQUl8xMTZfMCIgZGF0YS1kZG53YWI9IlBSXzExNl8wIiBhcmlhLWludmFsaWQ9InNw ZWxsaW5nIiBjbGFzcz0iTEkgbmciPnZhbG9yTnVsbzwvc3Bhbj4gPSBudWxsOzwvc3Bhbj48L3A+ PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjog cmdiKDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsi Pjxicj48L3A+PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3Vu ZC1jb2xvcjogcmdiKDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0 b206IDBwdDsiPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1v bnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29s b3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9y bWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNh bC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPi1JbmRlZmluaWRvcy4g PC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRz ZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6 IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTogbm9ybWFs OyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1h bGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPkVzIHVuIGRhdG8gcXVlIG5v cyB2YSBhIGRhciBoYWJpdHVhbG1lbnRlIGN1YW5kbyBsbGFtYW1vcyBhIHVuIGNvbnRlbmlkbyBx dWUgdG9kYXbDrWEgbm8gaGEgc2lkbyBhc2lnbmFkby4gRW4gdGFsIGNhc28sIGxhIHJlc3B1ZXN0 YSBhIGxhIGhvcmEgZGUgY29uc3VsdGFyIHN1IHZhbG9yIDxzcGFuIHpldW00YzQ9IlBSXzExN18w IiBkYXRhLWRkbndhYj0iUFJfMTE3XzAiIGFyaWEtaW52YWxpZD0iZ3JhbW1hciIgY2xhc3M9Ikxt IG5nIj5zZXJhPC9zcGFuPiA8L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBm b250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsg YmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBm b250LXN0eWxlOiBpdGFsaWM7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246 IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+ 4oCcVW5kZWZpbmVk4oCdLjwvc3Bhbj48L3A+PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdo dDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9w OiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxicj48L3A+PHAgZGlyPSJsdHIiIHN0eWxlPSJs aW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwgMjQwLCAyNDApOyBt YXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxzcGFuIHN0eWxlPSJmb250LXNp emU6IDEwLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiBy Z2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13 ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4 dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNl OiBwcmUtd3JhcDsiPmxldCB4OyZuYnNwOyA8L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTog MTAuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigw LCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdo dDogNDAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRl Y29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHBy ZS13cmFwOyI+Ly9DcmVhbW9zIHgsIHBlcm8gbm8gbGUgaGVtb3MgYXNpZ25hZG8gbmluZ8O6biB2 YWxvci48L3NwYW4+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJh Y2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJn aW4tYm90dG9tOiAwcHQ7Ij48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMC41cHQ7IGZvbnQtZmFt aWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3Jv dW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZvbnQtc3R5 bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsg dmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij5jb25zb2xl LmxvZyh4KTsgLy8gT3V0cHV0OiB1bmRlZmluZWQgPC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNp emU6IDEwLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiBy Z2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13 ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4 dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNl OiBwcmUtd3JhcDsiPi8vQWwgdHJhdGFyIGRlIG1vc3RyYXIgZWwgdmFsb3IgZGUgeCBlbiBjb25z b2xhLCBub3M8L3NwYW4+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7 IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBt YXJnaW4tYm90dG9tOiAwcHQ7Ij48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMC41cHQ7IGZvbnQt ZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNr Z3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZvbnQt c3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9u ZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij48c3Bh biBjbGFzcz0iZ21haWwtQXBwbGUtdGFiLXNwYW4iIHN0eWxlPSJ3aGl0ZS1zcGFjZTogcHJlOyI+ CTwvc3Bhbj48L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTAuNXB0OyBmb250LWZhbWls eTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3Vu ZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxl OiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZl cnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+PHNwYW4gY2xh c3M9ImdtYWlsLUFwcGxlLXRhYi1zcGFuIiBzdHlsZT0id2hpdGUtc3BhY2U6IHByZTsiPgk8L3Nw YW4+PC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDEwLjVwdDsgZm9udC1mYW1pbHk6IE1v bnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29s b3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9y bWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNh bC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPjxzcGFuIGNsYXNzPSJn bWFpbC1BcHBsZS10YWItc3BhbiIgc3R5bGU9IndoaXRlLXNwYWNlOiBwcmU7Ij4JPC9zcGFuPjwv c3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMC41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2Vy cmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiBy Z2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsg Zm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxp Z246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij48c3BhbiBjbGFzcz0iZ21haWwt QXBwbGUtdGFiLXNwYW4iIHN0eWxlPSJ3aGl0ZS1zcGFjZTogcHJlOyI+CTwvc3Bhbj48L3NwYW4+ PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTAuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwg c2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4 MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQt dmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBi YXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+PHNwYW4gY2xhc3M9ImdtYWlsLUFwcGxl LXRhYi1zcGFuIiBzdHlsZT0id2hpdGUtc3BhY2U6IHByZTsiPgk8L3NwYW4+PC9zcGFuPjxzcGFu IHN0eWxlPSJmb250LXNpemU6IDEwLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMt c2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4 MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlh bnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxp bmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPjxzcGFuIGNsYXNzPSJnbWFpbC1BcHBsZS10YWIt c3BhbiIgc3R5bGU9IndoaXRlLXNwYWNlOiBwcmU7Ij4JPC9zcGFuPjwvc3Bhbj48c3BhbiBzdHls ZT0iZm9udC1zaXplOiAxMC41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlm OyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4 Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBu b3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3 aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij4vL2luZGljYSBxdWUgbm8gc2UgaGEgZGVmaW5pZG8gbmlu Z8O6biB2YWxvciBwYXJhIHguPC9zcGFuPjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVp Z2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10 b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PGJyPjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9 ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7 IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PGJyPjwvcD48cCBkaXI9Imx0 ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAy NDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PGJyPjwvcD48 cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiBy Z2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+ PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwg c2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4 MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQt dmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBi YXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+LU9iamV0b3MuIDwvc3Bhbj48c3BhbiBz dHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNl cmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMs IDE4Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50 OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5l OyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij5Tb24gdW4gZ3J1cG8gZGUgZGF0b3MgbyBmdW5jaW9u ZXMgZW5jYXBzdWxhZG9zIGRlbnRybyBkZSB1biBjb25qdW50by4gRXN0ZSBjb25qdW50byBmdW5j aW9uYSBjb21vIHVuIHRvZG8sIGF1bnF1ZSBhIHBlc2FyIGRlIGVsbG8gcG9kZW1vcyBleHRyYWVy IHBhcnRlcyBkZSBlc2Ugb2JqZXRvIGRlIGZvcm1hIGluZGl2aWR1YWwuIEVzIHVubyBkZSBsb3Mg ZGF0b3MgbcOhcyB2ZXJzw6F0aWxlcyBkZSBKYXZhU2NyaXB0LiZuYnNwOzwvc3Bhbj48L3A+PHAg ZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdi KDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxz cGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNh bnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMs IDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZh cmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFz ZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPkRlIMOpc3RlIHZpZW5lIHN1IGNhbGlmaWNh dGl2byBkZSBQcm9ncmFtYWNpw7NuIE9yaWVudGFkYSBhIE9iamV0b3MuPC9zcGFuPjwvcD48cCBk aXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2Io MjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PHNw YW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fu cy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4Mywg MTgzLCAxODMpOyBmb250LXdlaWdodDogNDAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFy aWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNl bGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+Q29tbyBtdWVzdHJhLCB1bmEgYXBsaWNhY2nD s24gcXVlIGVzdG95IGNyZWFuZG8gZGUgbGlndWUgcGFyYSBlbCBiYXJyaW86PC9zcGFuPjwvcD48 cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiBy Z2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+ PGJyPjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5k LWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRv bTogMHB0OyI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTAuNXB0OyBmb250LWZhbWlseTogTW9u dHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xv cjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3Jt YWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2Fs LWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+bGV0IHBlcnNvbmEgPSB7 PC9zcGFuPjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3Jv dW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJv dHRvbTogMHB0OyI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTAuNXB0OyBmb250LWZhbWlseTog TW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1j b2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBu b3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRp Y2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+Jm5ic3A7Jm5ic3A7 bm9tYnJlOiAnPHNwYW4gemV1bTRjND0iUFJfMTE4XzAiIGRhdGEtZGRud2FiPSJQUl8xMThfMCIg YXJpYS1pbnZhbGlkPSJncmFtbWFyIiBjbGFzcz0iTG0gbmciPk1hcmlMb2xpPC9zcGFuPicsICZu YnNwOyAmbmJzcDsgPC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDEwLjVwdDsgZm9udC1m YW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tn cm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1z dHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25l OyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPi8vPHNw YW4gemV1bTRjND0iUFJfMTE5XzAiIGRhdGEtZGRud2FiPSJQUl8xMTlfMCIgYXJpYS1pbnZhbGlk PSJncmFtbWFyIiBjbGFzcz0iTG0gbmciPkRlZmlubzwvc3Bhbj4gZWwgb2JqZXRvIHBlcnNvbmEs IGVuIGVsIHF1ZSA8c3BhbiB6ZXVtNGM0PSJQUl8xMjBfMCIgZGF0YS1kZG53YWI9IlBSXzEyMF8w IiBhcmlhLWludmFsaWQ9ImdyYW1tYXIiIGNsYXNzPSJMbSBuZyI+YcOxYWRvPC9zcGFuPiBzdSBu b21icmUsIGVkYWQsPC9zcGFuPjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAx LjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBw dDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTAuNXB0OyBm b250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsg YmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBm b250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246 IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+ Jm5ic3A7Jm5ic3A7ZWRhZDogMzAsPC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDEwLjVw dDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwg MCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcw MDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0 aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3Jh cDsiPjxzcGFuIGNsYXNzPSJnbWFpbC1BcHBsZS10YWItc3BhbiIgc3R5bGU9IndoaXRlLXNwYWNl OiBwcmU7Ij4JPC9zcGFuPjwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMC41cHQ7IGZv bnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBi YWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZv bnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjog bm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij48 c3BhbiBjbGFzcz0iZ21haWwtQXBwbGUtdGFiLXNwYW4iIHN0eWxlPSJ3aGl0ZS1zcGFjZTogcHJl OyI+CTwvc3Bhbj48L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTAuNXB0OyBmb250LWZh bWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dy b3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0 eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7 IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+PHNwYW4g Y2xhc3M9ImdtYWlsLUFwcGxlLXRhYi1zcGFuIiBzdHlsZT0id2hpdGUtc3BhY2U6IHByZTsiPgk8 L3NwYW4+PC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDEwLjVwdDsgZm9udC1mYW1pbHk6 IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQt Y29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTog bm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0 aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPi8veSBzaSA8c3Bh biB6ZXVtNGM0PSJQUl8xMjFfMCIgZGF0YS1kZG53YWI9IlBSXzEyMV8wIiBhcmlhLWludmFsaWQ9 ImdyYW1tYXIiIGNsYXNzPSJMbSBuZyI+ZXN0YTwvc3Bhbj4gY2FzYWRhIG8gbm8uJm5ic3A7PC9z cGFuPjwvcD48cCBkaXI9Imx0ciIgc3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5k LWNvbG9yOiByZ2IoMjQwLCAyNDAsIDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRv bTogMHB0OyI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTAuNXB0OyBmb250LWZhbWlseTogTW9u dHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xv cjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3Jt YWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2Fs LWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+Jm5ic3A7Jm5ic3A7PHNw YW4gemV1bTRjND0iUFJfMTIyXzAiIGRhdGEtZGRud2FiPSJQUl8xMjJfMCIgYXJpYS1pbnZhbGlk PSJzcGVsbGluZyIgY2xhc3M9IkxJIG5nIj5lc3RhZG9NYXJpdGFsPC9zcGFuPjogZmFsc2U8L3Nw YW4+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQt Y29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9t OiAwcHQ7Ij48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMC41cHQ7IGZvbnQtZmFtaWx5OiBNb250 c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9y OiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZvbnQtc3R5bGU6IG5vcm1h bDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwt YWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij59Ozwvc3Bhbj48L3A+PHAg ZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdi KDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxi cj48L3A+PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1j b2xvcjogcmdiKDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206 IDBwdDsiPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRz ZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6 IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFs OyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1h bGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPi1GdW5jaW9uZXMuIDwvc3Bh bj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0 LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2Io MTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9u dC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246 IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij5VbiBibG9xdWUgZGUgY8OzZGlnbywg Y29uIHN1cyB2YXJpYWJsZXMsIHF1ZSBhbCBzZXIgbGxhbWFkbyBzZSBlamVjdXRhIHkgbm9zIGRl dnVlbHZlIHVuIHJlc3VsdGFkby48L3NwYW4+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1o ZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2lu LXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHls ZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQw KTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48c3BhbiBzdHlsZT0iZm9u dC1zaXplOiAxMC41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xv cjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZv bnQtd2VpZ2h0OiA3MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7 IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1z cGFjZTogcHJlLXdyYXA7Ij5mdW5jdGlvbiBzdW1hcihhLCBiKSB7PC9zcGFuPjxzcGFuIHN0eWxl PSJmb250LXNpemU6IDEwLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7 IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgz KTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5v cm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdo aXRlLXNwYWNlOiBwcmUtd3JhcDsiPiAvL0VzdGEgZnVuY2nDs24gbm9zIHN1bWFyw6EgMiBuw7pt ZXJvcyBhIHkgYiwgeSBub3MgZGV2b2x2ZXLDoTwvc3Bhbj48L3A+PHAgZGlyPSJsdHIiIHN0eWxl PSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwgMjQwLCAyNDAp OyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxzcGFuIHN0eWxlPSJmb250 LXNpemU6IDEwLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9y OiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9u dC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsg dGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNw YWNlOiBwcmUtd3JhcDsiPiZuYnNwOyZuYnNwO3JldHVybiBhICsgYjs8L3NwYW4+PHNwYW4gc3R5 bGU9ImZvbnQtc2l6ZTogMTAuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJp ZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAx ODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDog bm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsg d2hpdGUtc3BhY2U6IHByZS13cmFwOyI+PHNwYW4gY2xhc3M9ImdtYWlsLUFwcGxlLXRhYi1zcGFu IiBzdHlsZT0id2hpdGUtc3BhY2U6IHByZTsiPgk8L3NwYW4+PC9zcGFuPjxzcGFuIHN0eWxlPSJm b250LXNpemU6IDEwLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNv bG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsg Zm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1h bDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRl LXNwYWNlOiBwcmUtd3JhcDsiPjxzcGFuIGNsYXNzPSJnbWFpbC1BcHBsZS10YWItc3BhbiIgc3R5 bGU9IndoaXRlLXNwYWNlOiBwcmU7Ij4JPC9zcGFuPjwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1z aXplOiAxMC41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjog cmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQt d2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRl eHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFj ZTogcHJlLXdyYXA7Ij4vL2xhIHN1bWEgZGUgYW1ib3MuPC9zcGFuPjwvcD48cCBkaXI9Imx0ciIg c3R5bGU9ImxpbmUtaGVpZ2h0OiAxLjM4OyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMjQwLCAyNDAs IDI0MCk7IG1hcmdpbi10b3A6IDBwdDsgbWFyZ2luLWJvdHRvbTogMHB0OyI+PHNwYW4gc3R5bGU9 ImZvbnQtc2l6ZTogMTAuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsg Y29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMp OyBmb250LXdlaWdodDogNzAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9y bWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hp dGUtc3BhY2U6IHByZS13cmFwOyI+fTwvc3Bhbj48L3A+PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5l LWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwgMjQwLCAyNDApOyBtYXJn aW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxicj48L3A+PHAgZGlyPSJsdHIiIHN0 eWxlPSJsaW5lLWhlaWdodDogMS4zODsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwgMjQwLCAy NDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1hcmdpbi1ib3R0b206IDBwdDsiPjxzcGFuIHN0eWxlPSJm b250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNv bG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsg Zm9udC13ZWlnaHQ6IDcwMDsgZm9udC1zdHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1h bDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRl LXNwYWNlOiBwcmUtd3JhcDsiPi1Tw61tYm9sb3MuIDwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1z aXplOiAxMS41cHQ7IGZvbnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjog cmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQt d2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRl eHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFj ZTogcHJlLXdyYXA7Ij5UaXBvbG9nw61hIGRlIDxzcGFuIHpldW00YzQ9IlBSXzEyM18wIiBkYXRh LWRkbndhYj0iUFJfMTIzXzAiIGFyaWEtaW52YWxpZD0iZ3JhbW1hciIgY2xhc3M9IkxtIG5nIj5k YXRvPC9zcGFuPiA8L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBmb250LWZh bWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dy b3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0 eWxlOiBpdGFsaWM7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7 IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+w7puaWNh IGUgaW5tdXRhYmxlLjwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMS41cHQ7IGZvbnQt ZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNr Z3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQt c3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9u ZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij4gQWRl bcOhcyBhIGxhIGhvcmEgZGUgbW9zdHJhciBlbiBwYW50YWxsYSB2YW4gcHJlY2VkaWRvcyBwb3Ig ZWwgaWRlbnRpZmljYWRvciA8L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTEuNXB0OyBm b250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsg YmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBm b250LXN0eWxlOiBpdGFsaWM7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246 IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+ U3ltYm9sPC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDExLjVwdDsgZm9udC1mYW1pbHk6 IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQt Y29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDQwMDsgZm9udC1zdHlsZTog bm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25lOyB2ZXJ0 aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPiwgbG8gY3VhbCBw dWVkZSBzZXIgw7p0aWwgcG9yIGVqZW1wbG8gcGFyYSBlc3RhYmxlY2VyIG1hcmNhcyBlbiB1biBj w7NkaWdvIHkgdXRpbGl6YXJsbyBwYXJhIGRlcHVyYWRvIGRlbCBtaXNtby48L3NwYW4+PC9wPjxw IGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQtY29sb3I6IHJn YigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48 YnI+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEuMzg7IGJhY2tncm91bmQt Y29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0OyBtYXJnaW4tYm90dG9t OiAwcHQ7Ij48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMC41cHQ7IGZvbnQtZmFtaWx5OiBNb250 c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9y OiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZvbnQtc3R5bGU6IG5vcm1h bDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwt YWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij5jb25zdCBpZCA9IFN5bWJv bCgnaWRlbnRpZmljYWRvciDDum5pY28nKTs8L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTog MTAuNXB0OyBmb250LWZhbWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigw LCAwLCAwKTsgYmFja2dyb3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdo dDogNDAwOyBmb250LXN0eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRl Y29yYXRpb246IG5vbmU7IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHBy ZS13cmFwOyI+Jm5ic3A7IC8vQXNpZ25hbW9zIGEgaWQgZWwgbm9tYnJlIGlkZW50aWZpY2Fkb3Ig w7puaWNvLjwvc3Bhbj48L3A+PHAgZGlyPSJsdHIiIHN0eWxlPSJsaW5lLWhlaWdodDogMS4zODsg YmFja2dyb3VuZC1jb2xvcjogcmdiKDI0MCwgMjQwLCAyNDApOyBtYXJnaW4tdG9wOiAwcHQ7IG1h cmdpbi1ib3R0b206IDBwdDsiPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDEwLjVwdDsgZm9udC1m YW1pbHk6IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tn cm91bmQtY29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDcwMDsgZm9udC1z dHlsZTogbm9ybWFsOyBmb250LXZhcmlhbnQ6IG5vcm1hbDsgdGV4dC1kZWNvcmF0aW9uOiBub25l OyB2ZXJ0aWNhbC1hbGlnbjogYmFzZWxpbmU7IHdoaXRlLXNwYWNlOiBwcmUtd3JhcDsiPmNvbnNv bGUubG9nKGlkKTsgLy8gT3V0cHV0OiBTeW1ib2woaWRlbnRpZmljYWRvciDDum5pY28pJm5ic3A7 IDwvc3Bhbj48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMC41cHQ7IGZvbnQtZmFtaWx5OiBNb250 c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBiYWNrZ3JvdW5kLWNvbG9y OiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA0MDA7IGZvbnQtc3R5bGU6IG5vcm1h bDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjogbm9uZTsgdmVydGljYWwt YWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij4vL0xvIG1vc3RyYW1vcyBl biBwYW50YWxsYS48L3NwYW4+PC9wPjxwIGRpcj0ibHRyIiBzdHlsZT0ibGluZS1oZWlnaHQ6IDEu Mzg7IGJhY2tncm91bmQtY29sb3I6IHJnYigyNDAsIDI0MCwgMjQwKTsgbWFyZ2luLXRvcDogMHB0 OyBtYXJnaW4tYm90dG9tOiAwcHQ7Ij48c3BhbiBzdHlsZT0iZm9udC1zaXplOiAxMC41cHQ7IGZv bnQtZmFtaWx5OiBNb250c2VycmF0LCBzYW5zLXNlcmlmOyBjb2xvcjogcmdiKDAsIDAsIDApOyBi YWNrZ3JvdW5kLWNvbG9yOiByZ2IoMTgzLCAxODMsIDE4Myk7IGZvbnQtd2VpZ2h0OiA3MDA7IGZv bnQtc3R5bGU6IG5vcm1hbDsgZm9udC12YXJpYW50OiBub3JtYWw7IHRleHQtZGVjb3JhdGlvbjog bm9uZTsgdmVydGljYWwtYWxpZ246IGJhc2VsaW5lOyB3aGl0ZS1zcGFjZTogcHJlLXdyYXA7Ij48 c3BhbiBjbGFzcz0iZ21haWwtQXBwbGUtdGFiLXNwYW4iIHN0eWxlPSJ3aGl0ZS1zcGFjZTogcHJl OyI+CTwvc3Bhbj48L3NwYW4+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZTogMTAuNXB0OyBmb250LWZh bWlseTogTW9udHNlcnJhdCwgc2Fucy1zZXJpZjsgY29sb3I6IHJnYigwLCAwLCAwKTsgYmFja2dy b3VuZC1jb2xvcjogcmdiKDE4MywgMTgzLCAxODMpOyBmb250LXdlaWdodDogNzAwOyBmb250LXN0 eWxlOiBub3JtYWw7IGZvbnQtdmFyaWFudDogbm9ybWFsOyB0ZXh0LWRlY29yYXRpb246IG5vbmU7 IHZlcnRpY2FsLWFsaWduOiBiYXNlbGluZTsgd2hpdGUtc3BhY2U6IHByZS13cmFwOyI+PHNwYW4g Y2xhc3M9ImdtYWlsLUFwcGxlLXRhYi1zcGFuIiBzdHlsZT0id2hpdGUtc3BhY2U6IHByZTsiPgk8 L3NwYW4+PC9zcGFuPjxzcGFuIHN0eWxlPSJmb250LXNpemU6IDEwLjVwdDsgZm9udC1mYW1pbHk6 IE1vbnRzZXJyYXQsIHNhbnMtc2VyaWY7IGNvbG9yOiByZ2IoMCwgMCwgMCk7IGJhY2tncm91bmQt Y29sb3I6IHJnYigxODMsIDE4MywgMTgzKTsgZm9udC13ZWlnaHQ6IDc