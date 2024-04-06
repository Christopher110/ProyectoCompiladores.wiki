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