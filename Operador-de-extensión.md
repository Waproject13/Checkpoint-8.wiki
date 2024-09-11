## 5.-¿Qué hace el operador de extensión en JS?

El operador de expansión, representado por tres puntos (...), se introdujo en ES6 (ECMAScript 2015) y ha sido una herramienta poderosa para los desarrolladores de JavaScript. Su función principal es expandir elementos de un iterable (como un array o un objeto) en lugares donde se esperan cero o más argumentos (para llamadas a funciones) o elementos (para arrays literales).
A continuación dejamos unos ejemplos sencillos basados en el operador de expansión (Spread Operator) que nos ayudaran a entender mejor su funcionamiento.

**1. Enviar elementos en un array a una función:** Imaginemos que tenemos un array de números y quieres enviarlos como argumentos a una función:

```javascript

const numeros = [5, 8, 12];

function sumar(a, b, c) {
  return a + b + c;
}

console.log(sumar(...numeros));              // 25

```
En lugar de pasar cada número manualmente, el spread operator ... expande los elementos del array y los pasa como parámetros separados a la función.

**2. Añadir un array a otro array:** Tienes dos arrays: uno llamado aula con 3 alumnos y otro llamado nuevosAlumnos con 2 más. Puedes añadirlos al aula de forma sencilla con el spread operator:

```javascript

const aula = ["Juan", "Ana", "Pedro"];
const nuevosAlumnos = ["Laura", "Carlos"];

// Usamos el spread operator para añadir alumnos
const aulaCompleta = [...aula, ...nuevosAlumnos];

console.log(aulaCompleta); 
// ["Juan", "Ana", "Pedro", "Laura", "Carlos"]

```
En vez de usar un bucle o el método push, el spread operator permite combinar ambos arrays de manera directa y más legible.

**3. Concatenar arrays :** Antes se usaba el método concat, pero con el spread operator es más fácil:

```javascript

const frutas = ["Manzana", "Banana"];
const verduras = ["Zanahoria", "Brocoli"];

// Concatenamos usando el spread operator
const alimentos = [...frutas, ...verduras];

console.log(alimentos); 
// ["Manzana", "Banana", "Zanahoria", "Brocoli"]

```
El spread operator permite concatenar arrays sin necesidad de concat.

**4. Crear una copia o clonar un array :** Para crear una copia de un array sin modificar el original:

```javascript

const colores = ["Rojo", "Verde", "Azul"];

// Creamos una copia usando el spread operator

const copiaColores = [...colores];

console.log(copiaColores);        // ["Rojo", "Verde", "Azul"]

copiaColores.push("Amarillo");

console.log(colores);            // ["Rojo", "Verde", "Azul"]  (El array original no cambia)

```
Aquí, copiaColores es una copia del array colores, y se pueden realizar cambios sin afectar al original.

**5. Enviar parámetros indefinidos a una función:** Imagina que tienes un array de números y quieres obtener el mínimo, sin saber cuántos números contiene el array. Con el spread operator puedes hacerlo fácilmente:
```javascript

const numeros = [4, 12, 8, 5];

// Usamos el spread operator para pasar los elementos a Math.min

const minimo = Math.min(...numeros);

console.log(minimo);          // 4

```
Sin el spread operator, tendrías que usar apply. Con el spread es mucho más sencillo y directo.


**6. Eliminar elementos duplicados de un array:** Podemos usar el Set para eliminar duplicados, y el spread operator para convertir el Set de nuevo a un array:

```javascript
const numerosDuplicados = [1, 2, 3, 3, 4, 5, 5];    // Eliminamos duplicados usando Set y spread operator

const numerosUnicos = [...new Set(numerosDuplicados)];

console.log(numerosUnicos); // [1, 2, 3, 4, 5]

```
El Set elimina los duplicados automáticamente, y con el spread operator convertimos ese Set de nuevo a un array.


**7. Agregar múltiples elementos con push (con spread) :** Supongamos que tienes un array y necesitas agregar muchos elementos a otro array. Con push y el spread operator es muy simple:

```javascript

let amigos = ["Carlos", "Marta"];
let nuevosAmigos = ["Luis", "Ana", "Pablo"];

// Usamos push con spread operator

amigos.push(...nuevosAmigos);

console.log(amigos);    // ["Carlos", "Marta", "Luis", "Ana", "Pablo"]

```
Este método evita tener que hacer un bucle para agregar cada elemento.
