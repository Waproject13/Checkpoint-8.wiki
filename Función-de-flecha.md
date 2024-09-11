## 3.-¿Qué es una función de flecha?
Se trata de una forma concisa de escribir funciones en JavaScript y tienen varias ventajas sobre las funciones tradicionales.
Una de las principales ventajas de las funciones de flecha es su sintaxis concisa. En lugar de tener que escribir "function" cada vez que quieres declarar una función, puedes utilizar la sintaxis "=>" para declarar una función de flecha.
```javascript
Sintaxis:
let func = (arg1, arg2, ..., argN) => expression;
```
Esto crea una función func que acepta los parámetros arg1..argN, luego evalúala expression del lado derecho mediante su uso y devuelve su resultado.
Por ejemplo, aquí está cómo se vería una función tradicional que toma dos números y los suma:
```javascript
//Función tradicional
function sumar(a, b)
{
return a + b;
}
console.log(sumar(3,4));  //daría 7
```
Mientras que con una función de flecha se podría escribir:
```javascript
//Función de flecha
let sumar = (a, b) => a + b;
console.log(sumar(3,4));  //daría 7
```
