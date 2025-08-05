# 1. Tipos de Bucles en JavaScript

Los bucles son estructuras de control que permiten ejecutar un bloque de código de forma repetitiva. Son fundamentales para automatizar tareas y procesar colecciones de datos.

## for

**¿Para qué se usa?**  
Es el bucle más común y se utiliza cuando conoces el número exacto de iteraciones.

**Sintaxis:**  
```javascript
for (inicialización; condición; expresión final) { ... }
```
**Ejemplo:**
```javascript
// Imprime los números del 0 al 2
for (let i = 0; i < 3; i++) {
  console.log(i);
}
```
**Salida:**
```javascript
0
1
2
```

## while

**¿Para qué se usa?**  
Se repite mientras una condición sea verdadera. Ideal cuando el número de iteraciones es incierto.

**Sintaxis:**  
```javascript
while (condición) { ... }
```
**Ejemplo:**
```javascript
// Cuenta hacia atrás desde 3 hasta 1
let contador = 3;
while (contador > 0) {
  console.log(contador);
  contador--; // Sin esta línea, sería un bucle infinito
}
```
**Salida:**
```javascript
3
2
1
```

## do...while

**¿Para qué se usa?**  
Similar a `while`, pero garantiza que el código se ejecute al menos una vez antes de verificar la condición.

**Sintaxis:**  
```javascript
do { ... } while (condición);
```
**Ejemplo:**
```javascript
let numero = 5;
do {
  console.log("Este mensaje se imprime al menos una vez.");
} while (numero < 3);
```
**Salida:**
```javascript
Este mensaje se imprime al menos una vez.
```

## for...of

**¿Para qué se usa?**  
La forma moderna de iterar sobre los elementos de colecciones iterables como arrays, strings, etc.

**Sintaxis:**  
```javascript
for (elemento of iterable) { ... }
```
**Ejemplo:**
```javascript
const frutas = ["Manzana", "Pera", "Uva"];
for (const fruta of frutas) {
  console.log(fruta);
}
```
**Salida:**
```javascript
Manzana
Pera
Uva
```

## for...in

**¿Para qué se usa?**  
Para iterar sobre las propiedades de un objeto. No es la opción recomendada para arrays.

**Sintaxis:**  
```javascript
for (propiedad in objeto) { ... }
```
**Ejemplo:**
```javascript
const persona = { nombre: "Ana", edad: 25 };
for (const clave in persona) {
  console.log(clave + ": " + persona[clave]);
}
```
**Salida:**
```javascript
nombre: Ana
edad: 25
```
---

# 2. Diferencias entre `const`, `let` y `var`

Estas palabras clave se usan para declarar variables en JavaScript, pero tienen diferencias cruciales en cuanto a su alcance y si pueden ser modificadas.

| Palabra clave | Alcance                | Reasignación          | Redeclaración         |
|---------------|------------------------|-----------------------|-----------------------|
| `var`         | Global o de función    | Se puede reasignar    | Se puede redeclarar   |
| `let`         | De bloque (`{}`)       | Se puede reasignar    | No se puede redeclarar|
| `const`       | De bloque (`{}`)       | No se puede reasignar | No se puede redeclarar|

**Recomendación:** Usa `const` por defecto y solo utiliza `let` si sabes que el valor de la variable cambiará. Evita usar `var` en código moderno.
---

# 3. ¿Qué es una Función de Flecha?

Las funciones de flecha (`=>`) son una forma más concisa de escribir funciones en JavaScript. Son especialmente útiles para funciones anónimas y tienen una forma diferente de manejar el contexto (`this`).

#### Sintaxis tradicional vs. de flecha

**Sintaxis tradicional:**

```javascript
function sumar(a, b) {
  return a + b;
}
```
**Función de flecha:**

```javascript
const sumarFlecha = (a, b) => a + b;
```
#### Beneficios:

- Sintaxis más corta y legible.
- No tienen su propio `this`, lo que simplifica su uso en ciertos contextos.
---

# 4. Desestructuración de Variables

La desestructuración (o *destructuring*) es una característica que permite extraer valores de arrays u objetos y asignarlos a nuevas variables de una forma más sencilla y directa.

**Desestructuración de objetos**

```javascript
const persona = { nombre: "Carlos", edad: 30 };

// Sin desestructuración
// const nombre = persona.nombre;
// const edad = persona.edad;

// Con desestructuración
const { nombre, edad } = persona;

console.log(nombre); // Carlos
console.log(edad);   // 30
```
**Desestructuración de arrays**
```javascript
const colores = ["rojo", "verde", "azul"];

// Con desestructuración
const [primerColor, segundoColor] = colores;

console.log(primerColor); // rojo
console.log(segundoColor); // verde
```
---

# 5. ¿Qué es el Operador de Propagación? (`...`)

El operador de propagación, o *spread operator*, se representa con tres puntos (`...`) y permite expandir los elementos de un iterable (como un array) o las propiedades de un objeto.

**Ejemplo con arrays:**

```javascript
const numeros1 = [1, 2, 3];
const numeros2 = [4, 5, 6];

// Combinar arrays sin modificar los originales
const combinados = [...numeros1, ...numeros2];

console.log(combinados); // [1, 2, 3, 4, 5, 6]
```
**Ejemplo con objetos:**
```javascript
const persona = { nombre: "Laura" };
const datos = { ...persona, edad: 28 };

console.log(datos); // { nombre: "Laura", edad: 28 }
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