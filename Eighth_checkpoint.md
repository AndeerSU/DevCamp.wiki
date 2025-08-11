# 1. Tipos de bucles en JavaScript

Los bucles son estructuras de control que nos permiten repetir un bloque de código. Son esenciales para automatizar tareas, como recorrer una lista de elementos o realizar una acción hasta que se cumpla una condición.

#### ¿Por qué se usan los bucles?

Imagina que tienes una lista de 50 nombres y quieres imprimir cada uno en la consola. Sin bucles, tendrías que escribir `console.log()` 50 veces. Con un bucle, lo haces con unas pocas líneas de código. Esto no solo ahorra tiempo, sino que hace tu código más dinámico y fácil de mantener.

## Tipos de bucles

### a) `for` loop

Es el bucle más común y se usa cuando sabes la cantidad exacta de veces que quieres que se repita la acción.

**Sintaxis:**

```javascript
for (inicialización; condición; expresión_final) {
  // Código a ejecutar en cada iteración
}
```
* **inicialización**: Se ejecuta una sola vez al inicio. Aquí declaras una variable de control, como `let i = 0;`.
* **condición**: Se evalúa antes de cada iteración. Si es `true`, el bucle continúa. Si es `false`, se detiene.
* **expresión_final**: Se ejecuta después de cada iteración, generalmente para actualizar la variable de control, como `i++`.

**Ejemplo:**

```javascript
// Imprimir los números del 0 al 4
for (let i = 0; i < 5; i++) {
  console.log(`El número es: ${i}`);
}
```
**Buenas prácticas:** Usa let para la variable de control (i, j, etc.) para limitar su alcance al bucle, evitando conflictos con otras variables.

### b) `while` loop

Este bucle se repite mientras una condición sea verdadera. Es perfecto cuando no sabes de antemano cuántas veces se ejecutará el código, ya que la repetición depende de la condición.

**Sintaxis:**
```javascript
while (condición) {
  // Código a ejecutar
}
```
**Ejemplo:**
```javascript
let vidas = 3;
while (vidas > 0) {
  console.log(`Te quedan ${vidas} vidas.`);
  // Una acción que reduce las vidas
  vidas--;
}
console.log("¡Game Over!");
```
**¡Atención!** Debes asegurarte de que la condición en algún momento se vuelva falsa, de lo contrario, caerás en un bucle infinito que congelará tu aplicación.

### c) `do...while` loop

Similar a while, pero con una diferencia crucial: el bloque de código se ejecuta al menos una vez, ya que la condición se evalúa al final.

**Sintaxis:**
```javascript
do {
  // Código a ejecutar al menos una vez
} while (condición);
```
**Ejemplo:**
```javascript
let claveSecreta = "12345";
let inputUsuario = "incorrecto";

do {
  inputUsuario = prompt("Introduce la clave:"); // Esta línea se ejecutará sí o sí
} while (inputUsuario !== claveSecreta);

console.log("¡Clave correcta!");
```
**¿Cuándo usarlo?** Es ideal para menús interactivos o validaciones, donde quieres ejecutar algo al menos una vez antes de comprobar si la condición de salida se cumple.

### d) `for...of` loop (para iterar)
Es la forma moderna y sencilla de recorrer elementos de un array o una cadena de texto (String). Se centra en el valor de cada elemento, no en el índice.

**Sintaxis:**

```javascript
for (const elemento of array) {
  // Código a ejecutar con cada 'elemento'
}
```
**Ejemplo:**
```javascript
const frutas = ['manzana', 'banana', 'cereza'];
for (const fruta of frutas) {
  console.log(fruta); // Imprime el valor de cada fruta
}
```
---

# 2. Diferencias entre `const`, `let` y `var`

Estas palabras clave se usan para declarar variables en JavaScript, pero tienen diferencias cruciales en cuanto a su alcance y si pueden ser modificadas.

`var`: Es la forma antigua de declarar variables.

* **Ámbito (scope):** Tiene un ámbito de función, lo que significa que solo existe dentro de la función donde fue declarada. Si se declara fuera de una función, tiene un ámbito global.
* **Reasignación:** Se puede reasignar y redeclarar.
* **Hoisting:** Las declaraciones con var se "elevan" (hoisting) al inicio de su contexto, lo que puede causar comportamientos inesperados.
* **Ejemplo:**
```javascript
function ejemploVar() {
  if (true) {
    var x = 10;
  }
  console.log(x); // Salida: 10 (la variable es accesible fuera del bloque if)
  var x = 20; // Se puede volver a declarar
}
```
`let`: Introducida en ES6 (ECMAScript 2015). Es la forma recomendada para declarar variables que van a cambiar.
* **Ámbito (scope):** Tiene un ámbito de bloque, lo que significa que solo existe dentro del bloque de código (`{}`) donde fue declarada.
* **Reasignación:** Se puede reasignar, pero no redeclarar en el mismo ámbito.
* **Hoisting:** También tiene hoisting, pero las variables no se inicializan.
* **Ejemplo:**
```javascript
if (true) {
  let y = 10;
  console.log(y); // Salida: 10
}
// console.log(y); // Error: y no está definida fuera del bloque
let z = 10;
z = 20; // Se puede reasignar
// let z = 30; // Error: No se puede redeclarar
```
`const`: También introducida en ES6. Se usa para declarar constantes, es decir, valores que no van a cambiar.
* **Ámbito (scope):** Ámbito de bloque.
* **Reasignación:** No se puede reasignar ni redeclarar. Debes inicializarla en el momento de la declaración.
* **Hoisting:** Similar a let.
* **Ejemplo:**
```javascript
const PI = 3.14159;
// PI = 3.14; // Error: No se puede reasignar una constante

// Con objetos y arrays, solo la referencia es constante, no el contenido
const miObjeto = { nombre: 'Ander' };
miObjeto.nombre = 'Juan'; // Esto es válido
// miObjeto = { nombre: 'Pedro' }; // Esto es un error
```
* **Recomendación:** Usa `const` por defecto y solo utiliza `let` si sabes que el valor de la variable cambiará. Evita usar `var` en código moderno.
---

# 3. ¿Qué es una Función de Flecha?

Las funciones de flecha (`=>`) son una forma más concisa de escribir funciones en JavaScript. Son especialmente útiles para funciones anónimas y tienen una forma diferente de manejar el contexto (`this`).

**Sintaxis:**
* **Sintaxis básica:**
```javascript
const saludar = (nombre) => {
  return `Hola, ${nombre}`;
};
```
* **Sintaxis abreviada (para una sola expresión):**
```javascript
const saludar = nombre => `Hola, ${nombre}`;
```
Si solo hay un parámetro, los paréntesis son opcionales. Si el cuerpo de la función es una sola línea, la palabra clave `return` también es opcional.

**¿Por qué se utiliza?**
* **Sintaxis más limpia:** Hacen el código más legible y corto.
* **Manejo de `this`:** A diferencia de las funciones tradicionales, las funciones de flecha no crean su propio contexto `this`. En su lugar, heredan el `this` del ámbito en el que fueron creadas, lo que resuelve muchos problemas comunes en la programación orientada a objetos.
---

# 4. ¿Qué es la deconstrucción de variables?

La desestructuración (o *destructuring*) es una característica que permite extraer valores de arrays u objetos y asignarlos a nuevas variables de una forma más sencilla y directa.

**Deconstrucción de objetos**
* **Sin deconstrucción:**
```javascript
const usuario = { nombre: 'Ana', edad: 25 };
const nombre = usuario.nombre;
const edad = usuario.edad;
console.log(nombre); // Salida: Ana
```
* **Con deconstrucción:**
```javascript
const usuario = { nombre: 'Ana', edad: 25 };
const { nombre, edad } = usuario;
console.log(nombre); // Salida: Ana
```
**Deconstrucción de arrays:**
* **Sin deconstrucción:**
```javascript
const colores = ['rojo', 'verde', 'azul'];
const primerColor = colores[0];
const segundoColor = colores[1];
console.log(primerColor); // Salida: rojo
```
* **Con deconstrucción:**
```javascript
const colores = ['rojo', 'verde', 'azul'];
const [primerColor, segundoColor] = colores;
console.log(primerColor); // Salida: rojo
```
---

# 5. ¿Qué hace el operador de extensión en JS?

El operador de extensión, o *spread operator*, se representa con tres puntos (`...`) y permite expandir los elementos de un iterable (como un array) o las propiedades de un objeto.

**¿Para qué se utiliza?**
* **Copiar arrays y objetos:** Crea una copia superficial (shallow copy) de un array u objeto, evitando modificar el original.
```javascript
const original = [1, 2, 3];
const copia = [...original];
copia.push(4);
console.log(original); // Salida: [1, 2, 3]
console.log(copia);    // Salida: [1, 2, 3, 4]
```
* **Combinar arrays:** Une fácilmente varios arrays en uno nuevo.
```javascript
const array1 = [1, 2];
const array2 = [3, 4];
const combinado = [...array1, ...array2];
console.log(combinado); // Salida: [1, 2, 3, 4]
```
* **Pasar elementos de un array como argumentos de una función:** 
```javascript
function sumar(a, b, c) {
  return a + b + c;
}
const numeros = [1, 2, 3];
console.log(sumar(...numeros)); // Salida: 6
```
---

# 6. ¿Qué es la Programación Orientada a Objetos (POO)?

La **Programación Orientada a Objetos (POO)** es un modelo de programación que organiza el código alrededor de **objetos**, que son entidades que combinan datos (*propiedades*) y las funciones que operan sobre esos datos (*métodos*).

### Conceptos clave

**Clase:** Es una plantilla o "plano" para crear objetos. Define la estructura (propiedades y métodos) que tendrán los objetos creados a partir de ella.  
  * *Ejemplo*: La clase `Coche` define que todos los coches tienen `marca`, `modelo` y pueden `acelerar()`.

**Objeto:** Es una instancia concreta de una clase. Cada objeto tiene sus propios valores para las propiedades.  
  * *Ejemplo*: `miCoche` es un objeto de la clase `Coche` con `marca: 'Ford'` y `modelo: 'Mustang'`.

**Propiedades:** Son las variables que describen el estado de un objeto.

**Métodos:** Son las funciones que definen el comportamiento de un objeto.

### Ejemplo práctico

```javascript
class Coche {
  // El constructor es un método especial para inicializar el objeto
  constructor(marca, modelo, color) {
    this.marca = marca;
    this.modelo = modelo;
    this.color = color;
  }
  
  // Un método para describir el coche
  describir() {
    console.log(`Este coche es un ${this.marca} ${this.modelo} de color ${this.color}.`);
  }
}

// Crear instancias de la clase Coche (objetos)
const miCoche = new Coche('Ford', 'Mustang', 'Rojo');
const cocheDeAna = new Coche('Tesla', 'Model 3', 'Blanco');

miCoche.describir(); // Salida: Este coche es un Ford Mustang de color Rojo.
cocheDeAna.describir(); // Salida: Este coche es un Tesla Model 3 de color Blanco.
```
### Beneficios de la POO
* **Modularidad y organización:** El código se divide en objetos lógicos y reutilizables.
* **Reutilización de código:** A través de la herencia, puedes crear una nueva clase que herede las propiedades y métodos de una clase existente.
---

# 7. ¿Qué es una promesa en JavaScript?

Una **Promesa** es un objeto que representa la finalización (o el fracaso) de una operación asíncrona. En lugar de detener la ejecución del código, una promesa nos permite manejar el resultado de una operación que se ejecutará en el futuro.

### ¿Por qué se usan?

En JavaScript, muchas operaciones (como las peticiones a una API o la lectura de un archivo) no ocurren al instante. En lugar de esperar a que terminen, el código sigue ejecutándose. Esto es la **asincronía**.  
Las promesas nos ayudan a manejar el resultado de estas operaciones de una manera ordenada, evitando el *"callback hell"* (anidar múltiples funciones de retorno).

### Estados de una promesa

Una promesa puede estar en uno de estos tres estados:

* **pending** (*pendiente*): El estado inicial. La operación aún no ha finalizado.
* **fulfilled** (*resuelta*): La operación se completó con éxito. El resultado está disponible.
* **rejected** (*rechazada*): La operación falló. Se devuelve un error.

### ¿Cómo se usan?

Se usa el método `.then()` para procesar el resultado de una promesa exitosa y `.catch()` para manejar cualquier error.

**Ejemplo:**

```javascript
function obtenerDatosDelServidor() {
  return new Promise((resolve, reject) => {
    // Simulación de una operación asíncrona (ej. una petición a una API)
    setTimeout(() => {
      const datos = { id: 1, mensaje: '¡Hola desde la API!' };
      const exito = true;

      if (exito) {
        resolve(datos); // Se resuelve la promesa con los datos
      } else {
        reject(new Error("Error al obtener los datos.")); // Se rechaza con un error
      }
    }, 2000); // 2 segundos de espera
  });
}

// Usar la promesa
obtenerDatosDelServidor()
  .then(datos => {
    console.log("Datos recibidos:", datos.mensaje);
  })
  .catch(error => {
    console.error("Algo salió mal:", error.message);
  });
```
**Funcionamiento:**
La función `obtenerDatosDelServidor()` devuelve una promesa.
* `.then()` espera a que la promesa se resuelva (`resolve`) y maneja el resultado.
* `.catch()` espera a que se rechace (`reject`) y maneja el error.

---
# 8. ¿Qué hacen `async` y `await` por nosotros?

`async` y `await` son sintaxis que nos permiten trabajar con promesas de una forma más sencilla y legible, como si estuviéramos escribiendo código síncrono.

### ¿Cómo funcionan?

* **`async`**: Se coloca antes de una función para indicar que esta función siempre devolverá una promesa.
* **`await`**: Solo puede usarse dentro de una función `async`. Pausa la ejecución de la función hasta que la promesa que está "esperando" se resuelva o se rechace.

### Beneficios clave

* **Legibilidad**: Elimina la necesidad de encadenar múltiples `.then()`, haciendo el código más lineal y comprensible.
* **Manejo de errores**: Puedes usar los bloques `try...catch` para manejar errores de una forma mucho más natural y familiar.

### Ejemplo (revisando la promesa anterior)

```javascript
function obtenerDatosDelServidor() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve("¡Hola desde la API!");
    }, 2000);
  });
}

// Usando async/await
async function procesarDatos() {
  try {
    console.log("Iniciando la petición...");
    
    // 'await' pausa la ejecución aquí hasta que la promesa se resuelva
    const mensaje = await obtenerDatosDelServidor(); 
    
    console.log("Mensaje recibido:", mensaje);
    
  } catch (error) {
    // Si la promesa se rechaza, el error se captura aquí
    console.error("Hubo un error:", error);
  }
}

procesarDatos();
```
### Salida:
```javascript
Iniciando la petición...
(despues de 2 segundos)
Mensaje recibido: ¡Hola desde la API!
```