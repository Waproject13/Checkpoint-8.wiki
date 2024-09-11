## 6.-¿Qué es la programación orientada a objetos?

La **Programación Orientada a Objetos (POO)** es un paradigma de programación, es decir, un modelo o un estilo de programación que nos da unas guías sobre cómo trabajar con él. Se basa en el concepto de clases y objetos. Este tipo de programación se utiliza para estructurar un programa de software en piezas simples y reutilizables de planos de código (clases) para crear instancias individuales de objetos. 

Con el paradigma de Programación Orientado a Objetos lo que buscamos es dejar de centrarnos en la lógica pura de los programas, para empezar a pensar en objetos, lo que constituye la base de este paradigma. Esto nos ayuda muchísimo en sistemas grandes, ya que en vez de pensar en funciones, pensamos en las relaciones o interacciones de los diferentes componentes del sistema.

Un programador diseña un programa de software organizando piezas de información y comportamientos relacionados en una plantilla llamada clase. Luego, se crean objetos individuales a partir de la plantilla de clase. Todo el programa de software se ejecuta haciendo que varios objetos interactúen entre sí para crear un programa más grande.

### Claves de la Programación Orientada a Objetos
La **POO** se inspira en la forma en que percibimos y entendemos el mundo que nos rodea. Imagina que estás construyendo un sistema de gestión de una biblioteca. En lugar de pensar en términos de algoritmos y estructuras de datos, la **POO** te invita a considerar las entidades que existen en el contexto de la biblioteca, como libros, bibliotecarios y usuarios.

En este enfoque, cada una de estas entidades se convierte en un objeto, con propiedades (datos) y comportamientos (funcionalidades). Por ejemplo, un objeto «Libro» puede tener atributos como el título, el autor y el año de publicación, así como métodos para obtener información sobre el libro, prestarlo o devolverlo a la biblioteca.

La clave de la **POO** radica en la interacción entre estos objetos. Pueden comunicarse entre sí enviándose mensajes y colaborando para lograr un objetivo común. Por ejemplo, un objeto «Usuario» podría enviar un mensaje al objeto «Libro» para solicitar su préstamo, y este último respondería actualizando su estado interno.
La **Programación Orientada a objetos** permite que el **código sea reutilizable, organizado y fácil de mantener**. Sigue el principio de desarrollo de software utilizado por muchos programadores **DRY (Don’t Repeat Yourself)**, para evitar duplicar el código y crear de esta manera programas eficientes. Además, evita el acceso no deseado a los datos o la exposición de código propietario mediante la encapsulación y la abstracción, de la que hablaremos en detalle más adelante.

### Clases, objetos e instancias

¿Cómo se crean los programas orientados a objetos? Resumiendo, consistiría en hacer clases y crear objetos a partir de estas clases. Las clases forman el modelo a partir del que se estructuran los datos y los comportamientos.
El primer y más importante concepto de la POO es la distinción entre clase y objeto.
Una **clase** es una plantilla que define de manera genérica cómo van a ser los **objetos** de un determinado tipo. 
Con la clase se pueden crear **instancias de un objeto**, cada uno de ellos con sus **atributos** definidos de forma independiente. 
Los **Objetos** son instancias de una clase o estructuras que contienen datos y funciones. Los objetos tienen propiedades (datos) y métodos (comportamientos).Ejemplo:

```javascript
class Animal {
    constructor(nombre) {
        this.nombre = nombre;
    }
    hacerSonido() {
        return `${this.nombre} hace un sonido.`;
    }
}

const gato = new Animal("Miau");
console.log(gato.hacerSonido()); // "Miau hace un sonido."
```
Todo esto, junto con los principios que vamos a ver a continuación, son herramientas que nos pueden ayudar a escribir un código mejor, más limpio y reutilizable.

### Principios de la Programación Orientada a Objetos 

**- La encapsulación:** La encapsulación contiene toda la información importante de un objeto dentro del mismo y solo expone la información seleccionada al mundo exterior. 
Esta propiedad permite **asegurar que la información de un objeto esté oculta para el mundo exterior**, agrupando en una Clase las características o atributos que cuentan con un acceso privado, y los comportamientos o métodos que presentan un acceso público.

La única forma en la que este se puede modificar es mediante los propios métodos del objeto. Por lo tanto, los atributos internos de un objeto deberían ser inaccesibles desde fuera, pudiéndose modificar sólo llamando a las funciones correspondientes. Con esto conseguimos mantener el estado a salvo de usos indebidos o que puedan resultar inesperados. Ejemplo:

```javascript
class CuentaBancaria {
    #saldo; // atributo privado
    
    constructor(saldoInicial) {
        this.#saldo = saldoInicial;
    }
    
    depositar(monto) {
        this.#saldo += monto;
    }
    
    obtenerSaldo() {
        return this.#saldo;
    }
}

const cuenta = new CuentaBancaria(100);
cuenta.depositar(50);
console.log(cuenta.obtenerSaldo()); // 150
```

**- La abstracción:** La abstracción es cuando el usuario interactúa solo con los atributos y métodos seleccionados de un objeto, utilizando herramientas simplificadas de alto nivel para acceder a un objeto complejo.
En la programación orientada a objetos, los programas suelen ser muy grandes y los objetos se comunican mucho entre sí. El concepto de abstracción facilita el mantenimiento de un código de gran tamaño, donde a lo largo del tiempo pueden surgir diferentes cambios.

```javascript
class Coche {
    constructor(marca) {
        this.marca = marca;
    }
    encender() {
        return `${this.marca} está encendido.`;
    }
}

const miCoche = new Coche("Toyota");
console.log(miCoche.encender()); // "Toyota está encendido."

```

La abstracción proporciona una interfaz simplificada para interactuar con objetos complejos, ocultando los detalles internos.

**- La herencia:** La herencia define relaciones jerárquicas entre clases, de forma que atributos y métodos comunes puedan ser reutilizados. Las clases principales extienden atributos y comportamientos a las clases secundarias. A través de la definición en una clase de los atributos y comportamientos básicos, se pueden crear clases secundarias, ampliando así la funcionalidad de la clase principal y agregando atributos y comportamientos adicionales.

```javascript
class Animal {
    constructor(nombre) {
        this.nombre = nombre;
    }
    hacerSonido() {
        return `${this.nombre} hace un sonido.`;
    }
}

class Perro extends Animal {
    ladrar() {
        return `${this.nombre} ladra.`;
    }
}

const perro = new Perro("Rex");
console.log(perro.ladrar()); // "Rex ladra."
```
Permite que una clase derive de otra, heredando y extendiendo sus propiedades y métodos.

**- El polimorfismo:** El polimorfismo consiste en diseñar objetos para compartir comportamientos, lo que nos permite procesar objetos de diferentes maneras. Es la capacidad de presentar la misma interfaz para diferentes formas subyacentes o tipos de datos. Al utilizar la herencia, los objetos pueden anular los comportamientos principales compartidos, con comportamientos secundarios específicos.

```javascript
class Animal {
    hacerSonido() {
        return "Hace un sonido.";
    }
}

class Gato extends Animal {
    hacerSonido() {
        return "Miau";
    }
}

class Perro extends Animal {
    hacerSonido() {
        return "Guau";
    }
}

const gato = new Gato();
const perro = new Perro();

console.log(gato.hacerSonido()); // "Miau"
console.log(perro.hacerSonido()); // "Guau"
```
Permite que diferentes clases puedan implementar el mismo método de maneras distintas. 

### Beneficios de Programación Orientada a Objetos

- Reutilización del código.
- Convierte cosas complejas en estructuras simples reproducibles.
- Evita la duplicación de código.
- Permite trabajar en equipo gracias al encapsulamiento ya que minimiza la posibilidad de duplicar funciones cuando varias personas trabajan sobre un mismo objeto al mismo tiempo.
- Al estar la clase bien estructurada permite la corrección de errores en varios lugares del código.
- Protege la información a través de la encapsulación, ya que solo se puede acceder a los datos del objeto a través de propiedades y métodos privados.
- La abstracción nos permite construir sistemas más complejos y de una forma más sencilla y organizada.
