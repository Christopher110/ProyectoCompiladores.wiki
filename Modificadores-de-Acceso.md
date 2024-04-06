Hay convenciones de nomenclatura y patrones para simular el comportamiento de acceso privado y público. Las variables y funciones que se declaran fuera de una función son consideradas públicas y son accesibles desde cualquier parte del código.

## Public | Desayuno

Las variables y funciones que se declaran fuera de una función son accesibles desde cualquier parte del código, lo que las hace públicas
```
Ingrediente(var) Desayuno = 10;
Sarten(function) FuncionPublica() {
  emplatar("Desayuno");
}

```
## Privado por convención| Almuerzo
 Las variables y funciones que comienzan con un guion bajo (_) se consideran convencionalmente como privadas, lo que significa que no deberían ser accedidas o modificadas desde fuera del objeto que las contiene. Sin embargo, esto no impide el acceso real, simplemente es una convención.

```

Ingrediente(var) _Almuerzo = 20;
Sarten(function) _FuncionPrivada() {
  emplatar("Almuerzo");
}

```

## Clausuras (Closures)| Cena

Puedes simular variables y funciones privadas utilizando clausuras. Al definir una función dentro de otra función, la función interna tiene acceso al alcance de la función externa, pero no se puede acceder a ella desde fuera. Por lo tanto, puedes utilizar este patrón para crear variables y funciones privadas. 

```
 Ingrediente(var) Cena = 0; // variable privada
 	Sarten(function) Cena() {
  	emplatar("Cena");
}

```