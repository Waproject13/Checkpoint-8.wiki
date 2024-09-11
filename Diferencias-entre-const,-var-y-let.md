## 2.- ¿Cuáles son las diferencias entre const, let y var?
Al comenzar a aprender JavaScript lo más seguro es que te confunda el por qué existen 3 palabras diferentes para declarar variables, pero entenderlo es más simple de lo que crees.
Para entenderlas primero debemos revisar 4 conceptos: declaración, asignación, scope y hoisting.

**- Declaración de variables :** La declaración es el momento en que creamos una variable. 

**- Asignación de variables :** Asignar una variable es darle un valor, esto puedes hacerlo al momento de declararla o después, excepto con const. Una variable const debe ser inicializada a un valor al momento de declararla.
Puedes darles cualquier valor que quieras, puede ser un string, un número, un objeto, etc. Identificas la asignación por el símbolo “=”.

**- Scope :** Probablemente, uno de los conceptos más importantes ,el scope es el ámbito o espacio en el cual una variable es accesible para su uso.
Las variables pueden tener 3 tipos de scope (dependiendo de dónde se declaren).
1.	Global: accesible desde cualquier parte del código.
2.	Función: accesible dentro del cuerpo de una función.
3.	Bloque: accesible dentro de un bloque delimitado por { }.

**-Hoisting :** Es un término que se usa para describir que las declaraciones de variables y funciones son desplazadas a la parte superior del scope más cercano.Al tratar de utilizar una variable antes de que está haya sido declarada, el motor de JavaScript se encarga de crearla y asigna el valor undefined.

## Diferencias entre const, var y let 
### var 
Tiene ámbito de función, lo que significa que es accesible desde cualquier parte de la función en la que se declara, incluso fuera de bloques como if o for. Permite reasignar y redeclarar la variable dentro del mismo ámbito, lo que puede causar problemas de sobreescritura accidental.
Las variables declaradas con var se "elevan" al principio de su contexto, pero su valor inicial será undefined hasta que se ejecute su asignación.
Es una declaración más antigua, y se desaconseja su uso en favor de let y const, que son más predecibles.

### Let 
Tiene ámbito de bloque, lo que significa que solo es accesible dentro del bloque {} donde se declaró, evitando errores al trabajar con bucles o condiciones.
Permite reasignar su valor, pero no puede redeclararse en el mismo ámbito.Se eleva como var, pero no se puede acceder a la variable antes de su declaración (está en la "zona temporalmente muerta").
Se recomienda para variables que necesiten cambiar su valor a lo largo del programa y para un mejor control de su alcance.
### Const
 Las variables declaradas con const mantienen valores constantes. Las declaraciones const similitudes con las declaraciones let.Las declaraciones const tienen un ámbito de bloque, al igual que las declaraciones let, solamente se puede acceder a las declaraciones const dentro del bloque en el que fueron declaradas.
const no puede modificarse ni volver a declararse esto significa que el valor de una variable declarada con const s el mismo dentro de su ámbito. No se puede actualizar ni volver a declarar. Es ideal para declarar valores que no deben cambiar durante la ejecución del programa, como constantes numéricas o referencias a objetos.
Ejemplo:
```javascript
function comprarProductos() { // Usamos const para declarar el precio de un producto que no va a cambiar 

const precioManzana = 2; // El precio de una manzana es fijo 

// Usamos let para la cantidad de productos que un cliente compra 

let cantidadManzanas = 5; // El cliente compra 5 manzanas 

let total = cantidadManzanas * precioManzana; // Calculamos el total 

console.log(`Total a pagar por ${cantidadManzanas} manzanas: $${total}`); // El cliente decide agregar más manzanas 

cantidadManzanas = 7; // Ahora compra 7 manzanas 

total = cantidadManzanas * precioManzana; // Recalculamos el total 

console.log(`Total a pagar por ${cantidadManzanas} manzanas: $${total}`); // Usamos var para mostrar una oferta, pero la oferta solo aparece dentro de una condición 

var mensajeOferta = "¡Compra 10 y obtén un descuento!"; if (cantidadManzanas >= 7) { var mensajeOferta = "¡Felicidades, tienes un descuento!"; 


console.log(mensajeOferta); // "¡Felicidades, tienes un descuento!" } 

console.log(mensajeOferta); // Accesible fuera del if: "¡Felicidades, tienes un descuento!" } comprarProductos();
```
