## Sichef<br>
Es una estructura de control de flujo que ejecuta una condicion o no según una serie de instrucciones, se evalúa como verdadera o falsa.

*Ejemplo:*<br>
```
sichef(condicion){
    //instrucciones
}enfriar sichef(condicion){
    //instrucciones
}enfriar{
    //instrucciones
}
```
*Descripción: **Sichef** se utiliza para ejecutar un bloque de código si una condición especificada es verdadera, **Enfriar** se utiliza para ejecutar un bloque de código cuando la condición es falsa, **Enfriar Sichef** se utiliza para verificar condiciones adicionales si la primera condición es falsa.*

## IngredientesReceta<br>
Permite realizar múltiples comparaciones sobre el valor de una expresión y ejecutar diferentes bloques de código según el valor resultante.

*Ejemplo:*<br>
```
ingredientesReceta(opcion){
	ingrediente 1:
		//instrucciones
		picar
	ingrediente 2:
		//instrucciones
		picar
	ingrediente 3:
		//instrucciones
		picar
}
```
*Descripción: **IngredientesReceta** se utiliza para ejecutar un bloque de código, **Ingrediente** son los casos que se evaluarán, **Picar** indica el final de la sentencia.*