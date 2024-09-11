## 4.-¿Qué es la deconstrucción de variables?

La desestructuración de variables en JavaScript es una característica que permite extraer valores de arreglos u objetos y asignarlos a variables de manera más concisa y directa. Esto simplifica el acceso a los elementos o propiedades, haciendo el código más limpio y legible.
La sintaxis de desestructuración es una expresión de JavaScript que permite desempacar valores de arreglos o propiedades de objetos en distintas variables.
Ejemplo con un objeto:
```javascript
// Objeto con propiedades
const persona = {
  nombre: "Ana",
  edad: 28,
  ciudad: "Madrid"
};
```
El objeto es la estructura que contiene pares de clave-valor. En este caso, el objeto es persona, que tiene las propiedades:
-	nombre: "Ana"

-	edad: 28

-	ciudad: "Madrid"

```javascript
// Desestructuración del objeto
const { nombre, edad, ciudad } = persona;
console.log(nombre); // "Ana"
console.log(edad);   // 28
console.log(ciudad); // "Madrid"
```
Este objeto tiene tres propiedades (o atributos) con sus valores asociados. Usamos la desestructuración para extraer esos valores y asignarlos directamente a variables
Ejemplo con un arreglo:
```javascript
// Arreglo con valores
const frutas = ["Manzana", "Banana", "Kiwi"];
```
El arreglo es una lista ordenada de valores que están agrupados bajo una sola variable. En este caso, el arreglo es frutas, que contiene:
-	En la posición 0: "Manzana"

-	En la posición 1: "Banana"

-	En la posición 2: "Kiwi"
```javascript
// Desestructuración del arreglo
const [primeraFruta, segundaFruta, terceraFruta] = frutas;

console.log(primeraFruta); // "Manzana"
console.log(segundaFruta); // "Banana"
console.log(terceraFruta); // "Kiwi"
```
