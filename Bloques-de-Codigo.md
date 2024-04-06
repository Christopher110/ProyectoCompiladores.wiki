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
````
### Algoritmo de Papas Fritas para los Números de Fibonacci con Una Clase


```javascript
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