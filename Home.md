**Ejercicios CHECKPOINT7.**


**¿Qué diferencia a Javascript de cualquier otro lenguaje de programación?**


Es el único lenguaje de programación que nos permite programar directamente en el cliente web del navegador. Se dice que utiliza un lenguaje interpretado. Quiere decir esto que se va ejecutando el código a medida que se va introduciendo, sin necesidad de programas para compilar el código y hacerlo ejecutable.
No importa el sistema operativo que utilicemos, pues como hemos dicho, sus únicas necesidades son una conexión a internet y el propio navegador.


El navegador entiende directamente el código que le introducimos, sin importarnos el trabajar en windows, linux, mac, etc; entre sus características también están:


-Lenguaje de programación orientado a objetos. Nos permite tratar cada objeto de forma “encapsulada”, permitiéndonos una mejor organización, tener código más ordenado y mayor facilidad para interpretarlo gracias a su sintáxis.


-Gran número de APis creadas para funciones tan habituales como pagos seguros en pasarelas, motores de búsqueda, redes sociales, etc…


-Cantidad ingente de librerías y de frameworks, que han ido enriqueciendo y haciendo más grande la figura de este lenguaje; facilitando el crear aplicaciones gracias a todo el trabajo de la comunidad programadora ha desarrollado previamente.


-Asincronía. Ya que se ejecuta de manera secuencial, y para superar ese cuello de botella en cuanto a velocidad de ejecución, permite lanzar varios procesos a la vez, permitiendo que esta multitarea compense  esa desventaja inicial de la ejecución de código línea a línea.


-Amigable con bases de datos tanto SQL como no SQL.


**¿Cuáles son algunos tipos de datos JS?**


-Numéricos. Ya sean números enteros o decimales, todo lo relacionado con los números se alojarán en este tipo de datos.


let numero = 12345;
var deci = 13,47;


-Cadena. Almacena caracteres en su interior; puede estar compuesto por caracteres o números, pero siempre dentro de una cadena de texto o string.
let string = “hola que tal”;


-Booleanos.Sólo pueden albergar uno de los dos valores: Verdadero o Falso.
Si la función, variable, sentencia, condicional, etc se cumple es True, de lo contrario el valor es False.


let esDiaLaboral = true;	//se asigna el valor Verdadero a esDiaLaboral
let tieneVacaciones = false;  //se asigna Falso a tieneVacaciones


if (esDiaLaboral && !tieneVacaciones) {   //Si se cumple que es día laboral y
  console.log("Debes ir a trabajar");          //que no es festivo, imprimirá en consola
} else {					       // “Debes ir a trabajar”	
  console.log("¡Disfruta tus vacaciones!"); //De lo contrario entiende que son vaca-
}							//ciones, y nos muestra el mensaje
							//”Disfruta tus vacaciones!”


-Nulos. Pueden existir momentos en los cuales necesitamos que el valor asignado a una variable, sea nulo. Para ello contamos con este tipo de dato.


let valorNulo = null;


-Indefinidos. Es un dato que nos va a dar habitualmente cuando llamamos a un contenido que todavía no ha sido asignado. En tal caso, la respuesta a la hora de consultar su valor sera “Undefined”.


let x;  //Creamos x, pero no le hemos asignado ningún valor.
console.log(x); // Output: undefined //Al tratar de mostrar el valor de x en consola, nos
						//indica que no se ha definido ningún valor para x.






-Objetos. Son un grupo de datos o funciones encapsulados dentro de un conjunto. Este conjunto funciona como un todo, aunque a pesar de ello podemos extraer partes de ese objeto de forma individual. Es uno de los datos más versátiles de JavaScript. 
De éste viene su calificativo de Programación Orientada a Objetos.
Como muestra, una aplicación que estoy creando de ligue para el barrio:


let persona = {
  nombre: 'MariLoli',     //Defino el objeto persona, en el que añado su nombre, edad,
  edad: 30,			//y si esta casada o no. 
  estadoMarital: false
};


-Funciones. Un bloque de código, con sus variables, que al ser llamado se ejecuta y nos devuelve un resultado.


function sumar(a, b) { //Esta función nos sumará 2 números a y b, y nos devolverá
  return a + b;		//la suma de ambos.
}


-Símbolos. Tipología de dato única e inmutable. Además a la hora de mostrar en pantalla van precedidos por el identificador Symbol, lo cual puede ser útil por ejemplo para establecer marcas en un código y utilizarlo para depurado del mismo.


const id = Symbol('identificador único');  //Asignamos a id el nombre identificador único.
console.log(id); // Output: Symbol(identificador único)  //Lo mostramos en pantalla.
					//Nótese que antes del identificador nos muestra la 
					//etiqueta Symbol.


-Matrices. Conjunto de una serie de datos, caracterizados por estar envueltos por sendos corchetes, separados por comas.
let array = [“rojo”, “verde”, “azul”];


No tiene porqué ser un conjunto de textos, sino que también podríamos verlo así:
let array2 = [12, 36, 97];


A tener en cuenta siempre que, debido a la flexibilidad del propio lenguaje Javascript, el dato asignado puede variar con el tiempo, pasando de un string a un numérico, o un booleano.
Sirva el siguiente ejemplo como muestra:


let x = “hola que hase”;
let x = 3.141592653;
let x = True;


**¿Cuáles son las tres funciones de String en JS?**


Las funciones de String se refiere a todas aquellas funciones o métodos que están relacionados con la modificación de cadenas de caracteres en la programación.
Así, existirán funciones que nos permitan conocer la longitud de la cadena de caracteres, añadir texto, repetirlo, tomar parte de ese texto, dividirlo, modificarlo en general en todos sus aspectos.


Existen innumerables funciones de string que se dedican a estas tareas, pero aquí señalaremos las principales.
Un listado de todas ellas se puede chequear en el siguiente enlace:
https://www.w3schools.com/jsref/jsref_obj_string.asp


En el enunciado habla de las 3 funciones de JavaScript; hay muchísimos métodos relacionados con String; a continuación acompaña un resumen de las variantes más utilizadas:


length: Cuenta los caracteres que conforman el string, y nos da el número total de ellos.
Muy útil para innumerables tareas, como pudiera ser en un editor de texto conocer el número total de caracteres.


const cadena = "Hola mundo";
console.log(cadena.length);         //Nos dará el número total de caracteres (incluidos espacios
					//en blanco) que conforman la constante cadena. (10)


charAt: Nos devuelve el caracter que está en una posición determinada dentro de la cadena de caracteres a la que hagamos referencia. Hay que tener en cuenta que la posición 0 nos indica el primer caracter de la cadena.


const cadena = "Hola mundo";
console.log(cadena.charAt(1));  //Nos va a devolver el caracter “o”, que es el que ocupa la
					 //posición 1 en el string “Hola mundo”..


indexOf: Nos devuelve la posición en la que se encuentra la cadena que le hemos introducido y que estamos buscando. Útil en editores de texto para buscar un contenido determinado.


const cadena = "Hola mundo";
console.log(cadena.indexOf("mundo")); //Buscamos la cadena mundo. A través de este recurso
						//nos indica que mundo figura en la posición 5. Siempre
						//hay que tener en cuenta que partimos del índice 0.


substring: Nos devolverá el resto de la cadena a partir de una posición que le indiquemos.


const cadena = "Hola mundo";
console.log(cadena.substring(5)); //Nos devuelve el string  que alberga cadena
					//a partir de la posición 5. “mundo”.






slice: Un método muy versátil y potente. Nos devuelve la cadena de caracteres a partir del punto que le indiquemos. También podríamos indicarle un punto de inicio y un punto final para que nos muestre el texto que hay en ese intervalo. Podemos también jugar con puntos finales negativos, indicándole así al recurso que iniciará el conteo por el final; se acompaña ejemplo..




const cadena = "Hola mundo";
console.log(cadena.slice(5)); //Nos muestra el contenido de la const cadena
					//a partir de la posición 5. “mundo”.


const cadena = "Hola mundo";
console.log(cadena.slice(2, -2)); //Nos muestra el contenido de la cadena comprendido entre
					//la posición inicial 2, y la posición final -2. “la mun”.
					//Hay que tener en cuenta que el índice -1 corresponde
					//siempre con el último carácter de la cadena.


to UpperCase: Convierte toda la cadena a mayúsculas.


const cadena = "Hola mundo";
console.log(cadena.toUpperCase()); //Nos dará como resultado “HOLA MUNDO”.


toLowerCase: Convierte toda la cadena a minúsculas.


const cadena = "Hola mundo";
console.log(cadena.toLowerCase()); //Nos convierte cadena a minúsculas. “hola mundo”.


trim: Le limpia la paja a un texto, eliminando todos los espacios vacíos que no tengan sentido en la cadena de caracteres.


const cadena = "   Hola mundo   ";
console.log(cadena.trim()); //Elimina los espacios vacíos previos a Hola así como también
				//los espacios vacíos tras mundo. “Hola mundo”.


replace: Sustituye una cadena de caracteres por otra que le indiquemos.


const cadena = "Hola mundo";
console.log(cadena.replace("mundo", "amigo")); //Cambiamos “mundo” por “amigo”. La
				//cadena resultante que nos dará la consola será:
				//”Hola amigo”.


split: Divide el contenido de cadena, utilizando como divisor el caracter que le incluyamos en el argumento (colocado entre comillas y paréntesis). Podría ser útil para separar frases separadas por puntos, segregar clave-objeto de diccionarios, etc.


const cadena = "Hola,mundo";
console.log(cadena.split(",")); //Le adjuntamos el separador “,” y a partir de ahí, nos dividirá
					//el texto cada vez que encuentre una coma. Así, el resultado
					//será: ["Hola", "mundo"]


**¿Qué es un condicional?**


Un condicional es una herramienta que nos permite la programación,  para elegir/seleccionar  entre diferentes opciones según se cumplan una serie de condiciones que nosotros habremos de indicar. 


Si se cumplen las condiciones que le indiquemos, se podrá ejecutar una serie de comandos/sentencias que nosotros programaremos; si no se cumplen, el código seguirá probando los condicionales, hasta encontrar uno que satisfaga la condición y ejecute el código que albergue.


Existe una serie limitada de condicionales, aunque basicamente todos comparten la misma estructura de sintáxis. Se listan a continuación, y se pone un ejemplo al respecto, que engloba los principales.:


let edad = 86;  //Establecemos  un valor para el concepto edad.


if (edad < 18) { //Primer condicional. Si (if) la edad es mejor de 18, ejecutará el código que acompaña seguidamente, e imprimirá. 
console.log("Eres una persona menor de edad (niñ@ o joven)");    //"Eres una persona menor de edad (niñ@ o joven)"
} 
else if (edad >= 18 && edad < 65) { //En caso de que (else if) no se cumpla la anterior condición, saltará a esta línea. Si se cumple que edad está comprendida
console.log("Eres una persona de mediana de edad (Adulta)"); //entre 18 y 65 años, se                //ejecutará el código que le sigue, imprimiendo en pantalla
}                  //"Eres una persona de mediana de edad (Adulta)"


else {
        console.log("Eres una persona mayor");  //Si ninguna de los condicionales anteriores se cumplen, este último else ejecutará el código 
                                                 //que tenga inmediatamente después de él. Por ello imprimirá:
                                                  //"Eres una persona mayor".
}


**Qué es un operador ternario?**


Es una forma especial de declarar un condicional, en el cual están incluidas tanto la condición, como las opciones de que ésta sea verdadera o falsa con sus respectivas ejecuciones de código en cada una de ellas.


La estructura es:


variable  [a > b] ? “a es mayor que b” : “b es mayor que a”;


Un ejemplo sería este:


const edad = 20;
const mensaje = edad >= 18 ? "Eres mayor de edad" : "Eres menor de edad";
//La constante mensaje tomará el valor que resulte de evaluar si edad es mayor o igual a 20.
//En este caso, mensaje almacenará “Eres mayor de edad”
console.log(mensaje); // Muestra  "Eres mayor de edad" 


Tiene la ventaja que, en una sola línea y de un vistazo, se puede interpretar la labor que hace, ahorrándo código, resultando sumamente legible, conciso y útil.


Se pueden concatenar más condicionales, pero a medida que vayamos alargando la sentencia, iremos restando la legibilidad de la misma. Otro ejemplo:


let edad = 8;
var mensaje = edad>=20 ? "Tienes 20 ó más años" : (edad >=10 ? "Tienes entre 19 y 10 años" : "Tienes menos de 10 años");
				//Hace una primera evaluación de la edad, como 8 < 20, pasa al
				//siguiente condicional, pero como no se cumple 8 <=10, pasa a
				//asignar a mensaje el texto “Tienes menos de 10 años”.
console.log(mensaje); //Muestra el mensaje “Tienes menos de 10 años”


**¿Cuál es la diferencia entre una declaración de función y una expresión de función?**


Se le llama expresión de función cuando definimos una función como una asignación de una variable, un argumento de función o como parte de una expresión más amplia. 


const resta = function(a, b) {  // Esta expresión de función viene definida por 
    return a - b;			//estar siendo asignada a la constante resta.
};






Declaracion de función: Siempre que se inicia la creación de la función con function seguida de un nombre y unos argumentos. Significará además que la función creada podrá ser invocada incluso antes de que se defina en el código, algo que con una expresión de función nos generaría un error.


function suma(a, b) { //Se cumple que creamos la función con function, seguida de	
    return a + b;	      //un nombre, y unos argumentos. que nos devolverá en este caso
}				ambos argumentos sumados.


Las diferencias son esencialmente:


-La estructura de la sintáxis diferente:
Declaración de función: Function nombre (argumentos)
Expresión de función:  Definición variable/constante = argumento de función / expresiones necesarias, etc. Siempre situada después del simbolo =.


-Como trata la ejecución del programa la forma preferente a la declaración de función (sin ni siquiera haber sido definida), respecto a la expresión de función.


**¿Qué es la palabra clave "this" en JS?**


Para entender bien this hay que tener en cuenta el contexto en el cual se está utilizando; un concepto que hasta ahora no le habíamos dado la importancia que merece, pues éste es imprescindible para entender bien a this.


Hay un término, denominado ámbito global que hace referencia al lugar donde se está ejecutando el código en ese momento.
En el contexto del navegador, el ámbito global es la propia ventana del navegador (window).


Teniendo en cuenta esto, si estamos ejecutando código en un navegador, y llamamos a this -fuera de una función- el resultado que vamos a tener es la propia ventana (window).


Este ejemplo ilustraría lo que estamos comentando:


//Estamos introduciendo código en el navegador en el contexto de ámbito global, sin ejecutar ningún tipo de función, y haciendo referencia a this.


console.log(this === window); //Nos da como resultado True, haciendo ver que this, en ese 
					//entorno, equivale/es igual a la propia ventana/navegador
					//en el que estamos trabajando.


This es un camaleón cuyo color/significado/valor va a depender siempre del entorno que le rodee en el momento en que se le llama.


Los siguientes ejemplos tratan de aclarar los distintos valores y comportamientos que va a tener, según el escenario/contexto en el que se le invoque.


**Método de objeto**: This se refiere al propio objeto en el que se está ejecutando el método.


const objeto = {
  nombre: "Juan",
  saludar: function() {
    console.log("Hola, mi nombre es " + this.nombre);
  }
};


objeto.saludar(); // Esto imprimirá "Hola, mi nombre es Juan"


**Función constructora**: This se refiere a la instancia del objeto que se está creando.


function Persona(nombre) {
  this.nombre = nombre;
  this.saludar = function() {
    console.log("Hola, mi nombre es " + this.nombre);
  };
}


const juan = new Persona("Juan");
juan.saludar(); // Esto imprimirá "Hola, mi nombre es Juan"


**Función flecha dentro de un objeto**: This se refiere al this del contexto en el que se define la función flecha, no al objeto en si. 


const objeto = {
  nombre: "Juan",
  saludar: () => {
    console.log("Hola, mi nombre es " + this.nombre);
  }
};


objeto.saludar(); // Esto imprimirá "Hola, mi nombre es undefined”.
















