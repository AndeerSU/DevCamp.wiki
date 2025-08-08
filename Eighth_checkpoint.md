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

# 6. Programación Orientada a Objetos (POO)

La POO es un paradigma de programación que organiza el código en torno a objetos. Un objeto es una entidad que combina datos (*propiedades*) y comportamientos (*métodos*). JavaScript, aunque no es puramente un lenguaje orientado a objetos, utiliza prototipos para emular este comportamiento.

**Conceptos clave:**

- **Clase**: Una plantilla para crear objetos. Define las propiedades y métodos comunes.
- **Objeto**: Una instancia de una clase.
- **Propiedades**: Las características o datos que describen a un objeto (ej. `color`, `tamaño`).
- **Métodos**: Las acciones o comportamientos que un objeto puede realizar (ej. `moverse()`, `hablar()`).

**Ejemplo de Clase en JavaScript:**

```javascript
class Coche {
  constructor(marca) {
    this.marca = marca;
  }
  acelerar() {
    console.log("El coche está acelerando.");
  }
}

const miCoche = new Coche("Toyota");
console.log(miCoche.marca); // Toyota
miCoche.acelerar();
```
---

# 7. ¿Qué es una Promesa en JavaScript?

Una **Promesa** es un objeto que representa la finalización (o el fracaso) de una operación asíncrona. En lugar de detener la ejecución del código, una promesa nos permite manejar el resultado de una operación que se ejecutará en el futuro.

**Estados de una Promesa:**

- **pending** (pendiente): El estado inicial, la operación no ha finalizado.
- **fulfilled** (resuelta): La operación se completó con éxito.
- **rejected** (rechazada): La operación falló.

**Ejemplo de Promesa:**

```javascript
const miPromesa = new Promise((resolve, reject) => {
  // Simular una operación asíncrona
  setTimeout(() => {
    resolve("Operación exitosa!");
  }, 2000);
});

miPromesa
  .then(resultado => console.log(resultado))
  .catch(error => console.log(error));
```
**Salida (después de 2 segundos):**
```javascript
Operación exitosa!
```
---
# 8. ¿Qué hacen `async` y `await` por nosotros?

`async` y `await` son sintaxis que nos permiten trabajar con promesas de una forma más sencilla y legible, como si estuviéramos escribiendo código síncrono.

- **`async`**: Se utiliza antes de una función para indicar que esa función siempre devolverá una promesa.
- **`await`**: Se usa dentro de una función `async` para "esperar" a que una promesa se resuelva antes de continuar con la ejecución del código.

**Ejemplo con async/await:**

```javascript
function obtenerDatos() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve("Datos obtenidos");
    }, 2000);
  });
}

async function procesarDatos() {
  console.log("Iniciando...");
  const datos = await obtenerDatos();
  console.log(datos);
  console.log("Proceso finalizado.");
}

procesarDatos();
```
**Salida:**
```javascript
Iniciando...
(espera 2 segundos)
Datos obtenidos
Proceso finalizado.
```