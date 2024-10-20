## Javascript

#### Tipos de datos

Seis tipos de datos [primitivos](https://developer.mozilla.org/es/docs/Glossary/Primitive), controlados por el [operador typeof](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/typeof)

- [Undefined](https://developer.mozilla.org/es/docs/Glossary/Undefined): typeof instance === "undefined"
- [Boolean](https://developer.mozilla.org/es/docs/Glossary/Boolean): typeof instance === "boolean"
- [Number](https://developer.mozilla.org/es/docs/Glossary/Number): typeof instance === "number"
- [String](https://developer.mozilla.org/es/docs/Glossary/String): typeof instance === "string"
- [BigInt](https://developer.mozilla.org/es/docs/Glossary/BigInt): typeof instance === "bigint"
- [Symbol](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Symbol): typeof instance === "symbol"

```javascript
// There are 6 primitive data types in javascript

// string
const fullName = 'Rafael';
console.error(typeof fullName)

// number
const number = 123
console.warn(number)

// boolean
const isTrue = true;
console.warn(typeof isTrue)

// undefined
let variable;
console.error(typeof variable)

// bigint
// we append n at the end of the number as sufix in order to create a bigint
// or create number with BigInt cosntructor
let big = 9n
console.warn(typeof big)

// symbol
// another primitive data type
// are foten used to add unique property keys to n object, that enables weak encapsulation
// the below code creates three new Symbols. Note that Symbol("foo") does not coerce the string "foo" into a Symbol. It creates a new Symbol each time:

/**
 * Because symbols are the only primitive data type that has reference identity 
 * (that is, you cannot create the same symbol twice), they behave like objects in some way. For example,
 *  they are garbage collectable and can therefore be stored in WeakMap, WeakSet, WeakRef, and FinalizationRegistry objects.
 */

const sym1 = Symbol();
const sym2 = Symbol("foo");
const sym3 = Symbol("foo");

console.log(typeof sym1)
```


### Comparaciones estrictas
En JavaScript existen 2 tipos de comparaciones, la estricta y la no estricta


##### Estricta(=== y !==)
La comparación estricta verifica si los valores y los tipos de datos de las variables son exactamente los mismos. No realiza ningún tipo de conversión de tipos (coerción). Esto significa que tanto el tipo de los operandos como su valor deben ser iguales para que la comparación sea verdadera.

===: Comparación estricta de igualdad.
!==: Comparación estricta de desigualdad.

#### No estricta(== y !=)
Para comparación no estricta, JavaScript convierte (hace coerción) los tipos de datos si es necesario antes de hacer la comparación. A veces puede producir resultados inesperados debido a la conversión de tipos.

==: Comparación no estricta de igualdad.
!=: Comparación no estricta de desigualdad.

```javascript
console.log(2 == 2)
console.log(2 == '2')

console.log(2 === 2)
console.log(2 === '2')

console.log(true == 1);     // true, true es convertido a 1
console.log(false == 0);    // true, false es convertido a 0
console.log(null == undefined); // true, son considerados "iguales" en la comparación no estricta
```


##### Scope

El scope (ámbito o alcance) en JavaScript se refiere al contexto en el cual las variables, funciones y objetos son accesibles. JavaScript tiene tres tipos principales de scope: global, de función y de bloque.

1. Scope Global
Las variables declaradas en el scope global son accesibles desde cualquier lugar del código, tanto dentro como fuera de funciones. Este es el nivel más alto de scope.

Variables globales: Declaradas fuera de cualquier función o bloque de código.
Ejemplo:
javascript
Copy code
let nombre = "Juan"; // Variable global

function saludar() {
  console.log(nombre); // Puede acceder a la variable global
}

saludar(); // "Juan"
Las variables globales pueden ser accidentales si se omite la palabra clave let, const o var (lo cual es una mala práctica):

javascript
Copy code
function ejemplo() {
  apellido = "Pérez"; // Variable global accidental (evitar)
}

ejemplo();
console.log(apellido); // "Pérez"
2. Scope de Función (o Local)
El scope de función se refiere a las variables declaradas dentro de una función. Estas variables solo son accesibles dentro de esa función y no pueden ser usadas fuera de ella.

Variables locales: Declaradas dentro de una función usando let, const, o var.
Ejemplo:
javascript
Copy code
function ejemplo() {
  let mensaje = "Hola"; // Variable local
  console.log(mensaje); // "Hola"
}

console.log(mensaje); // Error: mensaje no está definido fuera de la función
3. Scope de Bloque
El scope de bloque se refiere a variables declaradas dentro de bloques de código (definidos por {}). Estas variables solo están disponibles dentro de ese bloque si se utilizan let o const. Las variables declaradas con var no respetan el scope de bloque y se "elevarán" (hoisting) al scope de la función o al global.

Variables de bloque: Declaradas dentro de bloques como if, for, while, etc., usando let o const.
Ejemplo:
javascript
Copy code
if (true) {
  let x = 10;
  console.log(x); // 10, dentro del bloque
}

console.log(x); // Error: x no está definida fuera del bloque
Con var, la variable se elevaría al contexto superior (scope de función o global):

javascript
Copy code
if (true) {
  var y = 20;
  console.log(y); // 20
}

console.log(y); // 20, con var, y está disponible fuera del bloque
4. Hoisting
JavaScript eleva (hoists) las declaraciones de variables y funciones al inicio de su scope, pero solo las declaraciones, no las asignaciones de valor. Esto aplica principalmente a variables declaradas con var y funciones.

Ejemplo de hoisting con var:
javascript
Copy code
console.log(a); // undefined, porque a está "elevada" (hoisted), pero no tiene valor
var a = 5;
Ejemplo sin hoisting (con let o const):
javascript
Copy code
console.log(b); // Error: b no está definida (no hay hoisting con let o const)
let b = 10;
5. Closures
Un closure en JavaScript es una función que "recuerda" el scope en el que fue creada, incluso después de que ese scope haya terminado. Esto permite que una función interna acceda a las variables de una función externa, incluso después de que la función externa haya finalizado.

Ejemplo de closure:
javascript
Copy code
function crearContador() {
  let contador = 0;
  return function() {
    contador++;
    console.log(contador);
  };
}

const miContador = crearContador();
miContador(); // 1
miContador(); // 2
Resumen:
Scope global: Las variables son accesibles en cualquier parte del programa.
Scope de función: Las variables son accesibles solo dentro de la función.
Scope de bloque: Las variables declaradas con let o const están disponibles solo dentro de bloques.
Hoisting: JavaScript "eleva" las declaraciones de variables y funciones al inicio de su scope.
Closures: Funciones que "recuerdan" el scope en el que fueron creadas.