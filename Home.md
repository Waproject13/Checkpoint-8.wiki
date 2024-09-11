                                                                # Checkpoint 8
                                                       # Conceptos básicos JavaScript

## 1.- ¿Qué tipo de bucles hay en JS?
En JavaScript los bucles (loops) son utilizados para realizar tareas repetitivas con base en una condición. Las condiciones típicamente devuelven true (verdadero) o false(falso) al ser evaluados. El bucle continuará ejecutándose hasta que la condición devuelva  false.
Antes de comenzar a aprender como funcionan los diferentes tipos de bucles existen, es necesario conocer algunos conceptos básicos relacionados con los bucles.

**- Condición:** Al igual que en los condicionales if, en los bucles se va a evaluar una condición para saber si se debe seguir repetiendo el bucle o se debe finalizar. Habitualmente, lo que se suele hacer es establecer que si la condición es verdadera, se vuelve a repetir el bucle. Por el contrario, si es falsa, se finaliza. Sin embargo, esta condición puede variar dependiendo de la implementación que le indique el programador.

**- Iteración:** Otro concepto que usaremos mucho dentro de un bucle es el concepto de Iteración. Esto se refiere a cada una de las repeticiones de un bucle. Tenemos que tener mucho cuidado con los bucles, porque en programación se suele empezar a contar en 0, por lo que esa es la primera iteración. Si el bucle va desde 0 a 3, hay 4 iteraciones.

**- Contador:** Muchas veces, los bucles que creamos incorporan un contador, que no es más que algo que irá guardando un número para contar el número de repeticiones realizadas, y así finalizar cuando se llegue a otro número concreto. Dicho contador hay que inicializarlo (crearlo y darle un valor) antes de comenzar el bucle.

**- Incremento:** Al igual que tenemos un contador en un bucle, también debemos tener una parte donde hagamos un incremento (o un decremento) de dicho contador. Si no lo tuvieramos, el contador no cambiaría y la condición siempre sería veradera, por lo que sería imposible salir del bucle.

**- Bucle infinito:** Cuando estamos aprendiendo a programar, es muy común que cometamos un error creando el bucle y nos quedemos en un bucle infinito, es decir, en una situación donde nuestro programa se queda eternamente en bucle y nunca termina. Como programadores, esta situación siempre hay que evitarla. Para ello, lo que debemos hacer es siempre comprobar que existe un incremento (o decremento) y que en algún momento la condición va a ser falsa y se podrá salir del bucle.

Los tres tipos más comunes de bucles son: **for, while , do… while**

**a)	Bucle for :**  Este bucle se caracteriza en que se va a repetir, revisando la condición en cada iteración, hasta que no se cumpla la condición propuesta.

```javascript
Sintaxis:
for ([initializacion]); [condicion]; [expresion-final]) {
   // sentencias
}
```
La sintaxis del bucle for es mucho más práctica porque te obliga a escribir la inicialización, la condición y el incremento antes del propio bucle, y eso hace que no te olvides de estos tres puntos fundamentales.
```javascript
for (let i = 0; i < 5; i++) {
  console.log("Valor de i:", i);
}
```
Analicemos la sintaxis del bucle:
1.	Separemos por `;` lo que establecemos dentro de los paréntesis del `for`.
2.	Lo primero es la inicialización `let i = 0`. Esto ocurre sólo una vez antes de empezar el bucle.
3.	Lo segundo es la condición `i < 5`. Esto se comprueba al principio de cada iteración.
4.	Lo tercero es el incremento `i++`, es decir, `i = i + 1`. Esto ocurre al final de cada iteración.

**b)	Bucle while :** Este bucle se caracteriza en que se repite, revisando la condición en cada iteración y sólo se detiene cuando la condición es falsa.
El bucle while empieza por evaluar la condición. Si la condición es verdadera (devuelve true), entonces las sentencias son ejecutadas. Si la condición es falsa (devuelve false), entonces las sentencias no son ejecutadas. Luego el bucle finaliza.
Aquí la sintaxis del bucle while:
```javascript
Sintaxis:
while (condicion)
{
  sentencia(s);
}
El bucle while es uno de los bucles más simples que podemos crear. Vamos a repasar el siguiente ejemplo y analizar todas sus partes:
```javascript
let i = 0;  // Inicialización de la variable contador
// Condición: Mientras la variable contador sea menor de 5
while (i < 5) {
  console.log("Valor de i:", i);
  i = i + 1; // Incrementamos el valor de i
}
```
Veamos que es lo que ocurre a la hora de ejecutar este código:
1.	Antes de entrar en el bucle while, se inicializa la variable `i` al valor `0`.
2.	Antes de realizar la primera iteración del bucle, comprobamos la condición.
3.	Si la condición es `verdadera`, hacemos las tareas que están indentadas dentro del bucle.
4.	Mostramos por pantalla el valor de `i`.
5.	Luego, incrementamos el valor de `i` sumándole` 1` a lo que ya teníamos en `i`.
6.	Terminamos la iteración del bucle, por lo que volvemos al inicio del `while` a hacer una nueva iteración.
7.	Volvemos al punto 2) donde comprobamos de nuevo la condición del bucle.
8.	Repetimos hasta que la condición sea `falsa`. Entonces, salimos del bucle y continuamos el programa.

**c)	Bucle do...while :** Existe una variación del bucle while denominado bucle do while. La diferencia fundamental, a parte de variar un poco la sintaxis, es que este tipo de bucle siempre se ejecuta una vez, al contrario que el bucle while que en algún caso podría no ejecutarse nunca.
```javascript
**Sintaxis:**
 do {
   *Sentencias;*
} while (*condicion*);
```
Suele ser interesante utilizar do…while cuando queremos establecer un bucle pero queremos que siempre se realice una vez, independientemente de si cumple o no la condición.
A continuación ponemos un ejemplo:
```javascript

let i = 5;

do {
  console.log("Hola a todos");
  i = i + 1;
} while (i < 5);
console.log("Bucle finalizado");
```
Observamos los siguientes detalles de la variación do while:
1.	En lugar de utilizar un `while` desde el principio junto a la condición, escribimos `do`.
2.	El `while` con la condición se traslada al final del bucle.
3.	Lo que ocurre en este caso es que el interior del bucle se realiza siempre, y sólo se analiza la condición al terminar el bucle, por lo que aunque no se cumpla, se va a realizar al menos una vez.


