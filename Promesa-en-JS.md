#  7.-¿Qué es una promesa en JS?
Las promesas en JavaScript no solo representan el resultado de una operación asincrónica, sino que también proporcionan métodos que facilitan el manejo y la manipulación de los datos una vez que la promesa se resuelve.

Las promesas en JavaScript sirven para manejar operaciones asíncronas de manera más estructurada y legible. Cuando realizas tareas que no se completan de inmediato, como llamadas a API, lecturas de archivos o consultas a bases de datos, JavaScript necesita una forma de gestionar estas operaciones sin bloquear la ejecución del código.

Una promesa es un objeto que representa un valor que puede que esté disponible «ahora», en un «futuro» o que «nunca» lo esté. Como no se sabe cuándo va a estar disponible, todas las operaciones dependientes de ese valor, tendrán que posponerse en el tiempo.

### Métodos de las promesas en JavaScript

Aquí están algunos de los métodos más comunes que puedes utilizar:

`.then():` Este método se utiliza para manejar el resultado exitoso de una promesa. Recibe una función que se ejecutará cuando la promesa se resuelva con éxito y puede recibir el resultado como argumento.

`.catch():` Se utiliza para manejar errores que puedan ocurrir durante la ejecución de la promesa. Puedes encadenar .catch() después de .then() para manejar errores específicos.

`.finally():` Este método se utiliza para ejecutar una función después de que la promesa se resuelva o se rechace, independientemente del resultado. Es útil para realizar tareas de limpieza o acciones que deben ocurrir sin importar el resultado de la promesa.

`Promise.all(iterable):` Este método permite manejar múltiples promesas al mismo tiempo y resuelve una promesa una vez que todas las promesas del iterable se hayan resuelto o alguna de ellas se haya rechazado.

`Promise.race(iterable):` Este método resuelve una promesa tan pronto como una de las promesas en el iterable se resuelva o se rechace. Es útil cuando deseas obtener el resultado más rápido de múltiples promesas.

### Estados de las promesas en JavaScript

Una promesa puede estar en los siguientes tres estados:

**- Pendiente (pending):** Es el estado inicial al crear una promesa.

**- Resuelta con éxito (fulfilled):** Estará resuelta en el momento que llamemos a resolve y, a continuación, se ejecutará la función que pasamos al
 
método `.then.` Debemos de tener en cuenta que, una vez resuelta, no podremos modificar el valor de la promesa, aunque sí podríamos correr la misma
 instrucción para obtener un valor distinto y hacerlo las veces que deseemos.

**-Rechazada (rejected):** También puede ocurrir que se complete pero sea rechazada por un error, pasando a continuación a ejecutar la función que pasamos a `.catch.`

### Ejemplo Sencillo de Promesa

Supongamos que queremos simular una operación que tarda un segundo en completarse, como la obtención de datos de un servidor. Utilizaremos una promesa para manejar esta operación asincrónica.

```javascript
// Crear una promesa
const obtenerDatos = new Promise((resolve, reject) => {

    // Simular una operación asincrónica con setTimeout

    setTimeout(() => {
        const exito = true;           // Cambia a `false` para probar el caso de error
        
        if (exito) {
            resolve("Datos obtenidos con éxito!");
        } else {
            reject("Error al obtener los datos.");
        }
    }, 1000); // 1 segundo de retraso
});

// Usar la promesa
obtenerDatos
    .then((resultado) => {
        console.log(resultado); // "Datos obtenidos con éxito!"
    })
    .catch((error) => {
        console.error(error); // "Error al obtener los datos."
    });
```

### Explicación del Ejemplo 👍 

**1. Creación de la Promesa:** Creamos una nueva promesa utilizando el `constructor Promise`. Este constructor toma una función que acepta dos parámetros: `resolve` y `reject`.

**- `resolve(value)`:** Se llama cuando la operación se completa exitosamente. La promesa cambia a estado **fulfilled** y value se pasa al manejador `then`.

**- `reject(reason)`:** Se llama cuando ocurre un error. La promesa cambia a estado **rejected** y reason se pasa al manejador `catch`.

**2. Simulación de Operación Asincrónica:** Usamos `setTimeout` para simular un retraso de 1 segundo. Después del retraso, determinamos si la operación fue exitosa o fallida.

**3. Manejo de Resultados:** Usamos los métodos `then` y` catch` para manejar el resultado de la promesa.

-` .then((resultado) => { ... })`: Se ejecuta si la promesa se resuelve exitosamente.

-` .catch((error) => { ... })`: Se ejecuta si la promesa es rechazada.

Las promesas facilitan el manejo de operaciones asincrónicas y permiten encadenar múltiples operaciones, mejorando la legibilidad y el manejo de errores en el código.