## Impresión de información a consola o a una ventana emergente.

```
// Para imprimir en consola
function cocinar(mensaje) {
console.log(mensaje);
}

```
// Para mostrar en una ventana emergente
function servir(mensaje) {
	alert(mensaje);
}

## Impresión en consola
```
function cocinar(plato) {
    console.log("Preparando " + plato + "...");
}


```
// Uso:
cocinar("lasaña");
Ventana emergente:
function servirPostre(postre) {
    alert("¡Postre listo para servir: " + postre + "!");
}

//  Uso:
servirPostre("tarta de manzana");