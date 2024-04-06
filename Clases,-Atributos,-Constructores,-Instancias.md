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
