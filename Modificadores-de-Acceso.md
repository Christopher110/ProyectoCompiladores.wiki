Hay convenciones de nomenclatura y patrones para simular el comportamiento de acceso privado y público. Las variables y funciones que se declaran fuera de una función son consideradas públicas y son accesibles desde cualquier parte del código.

## Public | Desayuno

Las variables y funciones que se declaran fuera de una función son accesibles desde cualquier parte del código, lo que las hace públicas

![image](https://github.com/Christopher110/ProyectoCompiladores/assets/98490517/4f0a933c-adca-44b9-a58e-423fccf5fed7)

## Privado por convención| Almuerzo
Las variables y funciones que comienzan con un guion bajo (_) se consideran convencionalmente como privadas, lo que significa que no deberían ser accedidas o modificadas desde fuera del objeto que las contiene. Sin embargo, esto no impide el acceso real, simplemente es una convención.

![image](https://github.com/Christopher110/ProyectoCompiladores/assets/98490517/43ba3f28-31f1-4c85-ba48-0ff15786e606)

## Clausuras (Closures)| Cena

Puedes simular variables y funciones privadas utilizando clausuras. Al definir una función dentro de otra función, la función interna tiene acceso al alcance de la función externa, pero no se puede acceder a ella desde fuera. Por lo tanto, puedes utilizar este patrón para crear variables y funciones privadas. 

![image](https://github.com/Christopher110/ProyectoCompiladores/assets/98490517/643f809f-e8ce-4343-aeb8-6b3b4218597d)
