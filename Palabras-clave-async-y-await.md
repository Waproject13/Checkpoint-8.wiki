## 8.- ¿Qué hacen async y await por nosotros?

Las palabras clave `async `y `await` en JavaScript se utilizan para trabajar con promesas de una manera más sencilla y legible que con los métodos tradicionales .then() y .catch(). Estas palabras clave permiten escribir código asíncrono que se asemeja a un flujo síncrono, lo que facilita la lectura y el mantenimiento del código.


## ¿Qué es async?

`async` se usa para declarar una función asincrónica. Las funciones declaradas con `async` siempre devuelven una promesa, incluso si se retorna un valor directamente.

## ¿Qué es await?
`await `se usa dentro de una función async para esperar la resolución de una promesa. La ejecución de la función `async` se pausa en el punto donde se usa `await` hasta que la promesa se resuelve o rechaza. Luego, la ejecución continúa con el resultado de la promesa.

### Ejemplo Sencillo

Vamos a crear un ejemplo en el que simulamos la obtención de datos de un servidor. Usaremos `async` y `await` para manejar la operación asincrónica de manera más clara.

```javascript

// Función que simula una operación asincrónica con una promesa

function obtenerDatos() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            const exito = true; // Cambia a `false` para probar el caso de error
            if (exito) {
                resolve("Datos obtenidos con éxito!");
            } else {
                reject("Error al obtener los datos.");
            }
        }, 1000); // 1 segundo de retraso
    });
}

// Función asincrónica que usa `await` para esperar la resolución de la promesa

async function procesarDatos() {
    try {
        const resultado = await obtenerDatos(); // Espera a que `obtenerDatos` se resuelva
        console.log(resultado); // "Datos obtenidos con éxito!"
    } catch (error) {
        console.error(error); // "Error al obtener los datos."
    }
}

// Llamar a la función asincrónica

procesarDatos();

```
### Explicación del Ejemplo

**1. Definición de obtenerDatos:** obtenerDatos es una función que devuelve una promesa. Simula una operación asincrónica que se resuelve después de un retraso de 1 segundo.

**2. Definición de procesarDatos:** procesarDatos es una función `async` que utiliza `await` para esperar la resolución de la promesa devuelta por obtenerDatos.

- Dentro de la función `async`, `await obtenerDatos()` pausa la ejecución hasta que la promesa se resuelve.

- Si la ****promesa se resuelve exitosamente:**** resultado recibe el valor resuelto, y se imprime en la consola.

- Si la **promesa es rechazada**: el error se captura en el `bloque catch` y se maneja adecuadamente.

### Beneficios de async y await

**- Código Más Legible:** El uso de async y await permite escribir código asíncrono que se parece a código síncrono, lo que hace que sea más fácil de entender.

**- Manejo de Errores Simplificado:** El uso de try y catch facilita la captura y el manejo de errores en operaciones asincrónicas.

**- Encadenamiento Más Claro:** La lógica secuencial se mantiene clara, evitando el uso excesivo de callbacks y promesas anidadas.