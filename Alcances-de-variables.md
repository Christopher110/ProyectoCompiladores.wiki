## Alcance local

Si la variable es local eso nos dice que esta dentro de un bloque de codigo y por lo que podemos tener acceso a ella sin problema

 *Ejemplo:*<br>

![image](https://github.com/Christopher110/ProyectoCompiladores/assets/98490517/132caf64-166f-49be-90d9-2922c4079c1a)

## Alcance Global 

Si la variable es global eso nos dice que esta fuera de un bloque de codigo como podemos ver a continuacion: 
*Ejemplo:*
```
    Desayuno codito main(espagueti []args){
        codito b = 4;
        println("El numero es: " + b)
    }
        void cambio(codito b){
            codito = 6;
            println("El numero es: " + b)
        }