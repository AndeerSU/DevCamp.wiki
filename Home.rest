1. ¿Qué tipos de bucles hay en JS?
Los bucles son estructuras de control que nos permiten repetir un bloque de código varias veces. Son esenciales para procesar listas de datos (arrays) o para realizar una tarea repetitiva.

¿Para qué se utilizan?
Se utilizan para iterar (recorrer) sobre colecciones de datos, realizar la misma operación varias veces hasta que se cumpla una condición, o para construir estructuras de datos complejas.

Tipos de bucles más comunes:
for
Es el bucle más tradicional. Se usa cuando sabes de antemano cuántas veces quieres que se repita la ejecución.

Sintaxis:

JavaScript

for (inicializacion; condicion; expresion_final) {
  // Código que se repite
}
Ejemplo:

JavaScript

for (let i = 0; i < 3; i++) {
  console.log(`El bucle for se ejecuta ${i + 1} veces.`);
}
// Salida:
// "El bucle for se ejecuta 1 veces."
// "El bucle for se ejecuta 2 veces."
// "El bucle for se ejecuta 3 veces."
while
Ejecuta un bloque de código mientras una condición sea verdadera. Es útil cuando no sabes exactamente cuántas veces se repetirá el bucle.

Sintaxis:

JavaScript

while (condicion) {
  // Código que se repite
}
Ejemplo:

JavaScript

let contador = 0;
while (contador < 3) {
  console.log(`El bucle while se ejecuta ${contador + 1} veces.`);
  contador++;
}
// Salida:
// "El bucle while se ejecuta 1 veces."
// "El bucle while se ejecuta 2 veces."
// "El bucle while se ejecuta 3 veces."
do...while
Similar a while, pero garantiza que el bloque de código se ejecute al menos una vez, ya que la condición se evalúa al final.

Sintaxis:

JavaScript

do {
  // Código que se repite
} while (condicion);
Ejemplo:

JavaScript

let numero = 5;
do {
  console.log(`El número es ${numero}`);
  numero++;
} while (numero < 3); // La condición es falsa, pero el bucle se ejecuta una vez.
// Salida: "El número es 5"
for...of
Es la forma moderna de iterar sobre elementos de colecciones iterables (arrays, cadenas, mapas, etc.).

Sintaxis:

JavaScript

for (variable of iterable) {
  // Código para cada elemento
}
Ejemplo:

JavaScript

const frutas = ["manzana", "pera", "kiwi"];
for (const fruta of frutas) {
  console.log(`Me gusta la ${fruta}.`);
}
// Salida:
// "Me gusta la manzana."
// "Me gusta la pera."
// "Me gusta la kiwi."
for...in
Se utiliza para iterar sobre las propiedades enumerables de un objeto. No es recomendable para arrays.

Sintaxis:

JavaScript

for (propiedad in objeto) {
  // Código para cada propiedad
}
Ejemplo:

JavaScript

const persona = {
  nombre: "Ana",
  edad: 30
};
for (const propiedad in persona) {
  console.log(`${propiedad}: ${persona[propiedad]}`);
}
// Salida:
// "nombre: Ana"
// "edad: 30"