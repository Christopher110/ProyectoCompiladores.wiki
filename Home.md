# CHEFBIMS.JC
**Chefbims.jc** es un lenguaje de programación inspirado en todo lo relacionado con el mundo culinario, cada carácter tiene el nombre de una comida, acción en la cocina, ingredientes, platillos, etc.<br>

## Alfabeto
Su alfabeto se compone por:
```
Letras: [a-zA-Z]
Dígitos: [0-9]
Caracteres: =, <, +, -, *, /, %, !, &, |, (, ), :, [, ], {, }, “, ”, ;
```

## Declaración de Variables
```
Declaro variableNo1 :: spaghetti
Declaro variableNo2 :: canasta de ingredientes[]
Declaro variableNo3 :: recetario(pagina, receta)
Declaro variableNo4 :: Listado<ingredientes>
```

## Palabras Clave
Conocidos como identificadores predefinidos<br>
```
Ingredientes: Se usa para declarar variables
Sarten: Se utiliza para declarar variable con ámbito de bloque.
Refil: Devuelve un valor de una función.
```


## Tipos de Datos

## Operadores


## Sentencias de Control

## Ciclos

### Milanesa:
*Ejemplo:*<br>
```
milanesa (x <= 5){
   emplatar(x);
   x++;
} 
```
*Descripción: se utiliza para ejecutar un bloque de código repetidamente mientras se cumpla una condición específica. Básicamente, el bloque de código dentro de "Milanesa" se ejecutará una y otra vez mientras la condición sea verdadera.*
<br>

### Cocinar Milanesa:
*Ejemplo:*<br>
```
cocinar{
   emplatar(x);
   x++;
}milanesa(x<=5);
```
*Descripción: se utiliza para ejecutar un bloque de código al menos una vez antes de que se verifique la condición, independientemente si la condición es verdadera o falsa al principio.*
<br>

### Freir:
*Ejemplo:*<br>
```
Freir(codito x = 1; x <= 5; x++){
   emplatar(x);
}
```
*Descripción: se utiliza para iterar sobre una secuencia de elementos, como una lista, una tupla, un rango de números u otro tipo de datos iterables. Ejecuta un bloque de código un número específico de veces o para procesar cada elemento de una colección de datos.*
<br>

# Modificadores de Acceso
En JavaScript, no hay modificadores de acceso como en lenguajes orientados a objetos como Java o C#. Sin embargo, hay convenciones de nomenclatura y patrones que se utilizan para simular el comportamiento de acceso privado y público. Estas convenciones están relacionadas con el alcance de las variables y las funciones en JavaScript.

## Public | Desayuno

Las variables y funciones que se declaran fuera de una función son accesibles desde cualquier parte del código, lo que las hace públicas
```
Ingrediente(var) Desayuno = 10;

Sarten(function) FuncionPublica() {
  console.log("Esto es una funcion Publica");
}
```
## Privado por convención| Almuerzo
 Las variables y funciones que comienzan con un guion bajo (_) se consideran convencionalmente como privadas, lo que significa que no deberían ser accedidas o modificadas desde fuera del objeto que las contiene. Sin embargo, esto no impide el acceso real, simplemente es una convención.

```

Ingrediente(var) _Almuerzo = 20;

Sarten(function) _FuncionPrivada() {
  console.log("This is a private function");
}
```

## Clausuras (Closures)| Cena

Puedes simular variables y funciones privadas utilizando clausuras. Al definir una función dentro de otra función, la función interna tiene acceso al alcance de la función externa, pero no se puede acceder a ella desde fuera. Por lo tanto, puedes utilizar este patrón para crear variables y funciones privadas. 

```
Sarten(function) Counter() {
  Ingrediente(var) Cena = 0; // variable privada

  refil(return) {
    increment: Sarten() {
      Cena++;
    },
    decrement: Sarten() {
      Cena--;
    },
    getCount: Sarten() {
      refil Cena;
    }
  };
}

Ingrediente counter = Counter();
console.log(counter.getCount()); // Output: 0
counter.increment();
console.log(counter.getCount()); // Output: 1
```

## Clases, atributos, constructores e instancias

### Clases

La clase es una plantilla que define la estructura y comportamiento de un objeto.<br>
Para la declaración se debera iniciar con un modificador de acceso, seguido de la palabra reservada "menu" finalizando con un nombre para la clase. <br>
*Ejemplo:*<br>
```	
Desayuno menu Ejemplo {
```
Descripción: se creo la clase publica(desayuno) con nombre "Ejemplo".
	
### Atributo

Es una variable que forma parte de una clase u objeto y describe alguna característica o estado de dicho objeto.<br>
Se debe de iniciar declarando el modificador de acceso, seguido del tipo de variable, por ultimo el nombre a declarar..<br>
*Ejemplo:*<br>
```
	Cena ravioli nombre;
	Cena codito edad;

```
Descripción: se creo el atributo privado(cena) con tipo de dato char(ravioli) e int(codito) con nombres "nombre", "edad" respectivamente.

### Constructor

Es un método especial dentro de una clase que se utiliza para inicializar los atributos de un objeto cuando se crea una instancia de esa clase.<br>

*Ejemplo:*<br>
```
	Desayuno Ejemplo(ravioli nombre, codito edad){
		preparar.nombre = nombre;
		preparar.edad = edad;
	}
```
Descripción: se creo el atributo privado(cena) con tipo de dato char(ravioli) e int(codito) con nombres "nombre", "edad" respectivamente.

## Alcances de Variables

## Métodos, Parámetros
Un método es un bloque de código que realiza una tarea específica. <br>
Puede aceptar cero o más parámetros como entrada y puede devolver un resultado.<br> 
Los métodos son utilizados para organizar la lógica de un programa de manera modular, lo que facilita la reutilización y el mantenimiento del código.<br>

*Ejemplo:*<br>

```
	Desayuno espagueti Ejemplometodo(ravioli nombre, codito edad){
	//INSTANCIA
	Ejemploclase preparando ejemploclase1 = mezclando Ejemploclase(“Jose”, 29);
	}
```
## Impresión 
Impresión de información a consola o a una ventana emergente.

// Para imprimir en consola
function cocinar(mensaje) {
console.log(mensaje);
}

// Para mostrar en una ventana emergente
function servir(mensaje) {
	alert(mensaje);
}

Impresión en consola
function cocinar(plato) {
    console.log("Preparando " + plato + "...");
}
// Uso:
cocinar("lasaña");
Ventana emergente:
function servirPostre(postre) {
    alert("¡Postre listo para servir: " + postre + "!");
}

//  Uso:
servirPostre("tarta de manzana");

## Enumeraciones

Utilizar términos relacionados con ingredientes, utensilios de cocina o etapas de preparación. Por ejemplo:

ingredientes = [harina, azúcar, huevos, leche]
// Enumeración de ingredientes
const ingredientes = ["harina", "azúcar", "huevos", "leche"];

// Enumeración de pasos de cocina
const pasos = ["mezclar", "hornear", "decorar", "servir"];

## Bloques de Código

### Algoritmo de Papas Fritas para los Números de Fibonacci
El algoritmo utiliza una técnica similar a la preparación de papas fritas en una sartén para calcular los números de Fibonacci. La sartén representa el ámbito de la función, donde se preparan y se cocinan las papas (los números de Fibonacci).
```
    {   
    Sarten(es la variable function por ejemplo) PapasFritas(n){
        papas a = 0;
        sal b = 1;
        aceite temp;
        
        (for)freir( papas i = 0; i < n; n++)
            temp = a;
            a = b;
            b = temp + b;
        } cocinar(funcion return) a;
    }

```
### Algoritmo de Papas Fritas para los Números de Fibonacci con Una Clase


```
Cena(clase) PapasFritas(nombre de la clase) {
IngredientesPapasFritas(n) {
       	Papa a = 0;
        	Sal b = 1;
        	Aceite temp;

Freir (for) (Papa i = 0; i < n; i++) {
         		temp = a;
            	a = b;
           	 b = temp + b;
      	}
Cocinar a;
}
ServirPlato(n) {
        Cocinar this.IngredientesPapasFritas(n);
    }
}
porción(const) Plato = new PapasFritas();
console.log(plato.ServirPlato(10));
```



