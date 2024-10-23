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


### Scope

El scope (ámbito o alcance) en JavaScript se refiere al contexto en el cual las variables, funciones y objetos son accesibles. JavaScript tiene tres tipos principales de scope: global, de función y de bloque.

1. Scope Global
Las variables declaradas en el scope global son accesibles desde cualquier lugar del código, tanto dentro como fuera de funciones. Este es el nivel más alto de scope.

Variables globales: Declaradas fuera de cualquier función o bloque de código.
Ejemplo:

```javascript
let nombre = "Juan"; // Variable global

function saludar() {
  console.log(nombre); // Puede acceder a la variable global
}

saludar(); // "Juan"
```
Las variables globales pueden ser accidentales si se omite la palabra clave let, const o var (lo cual es una mala práctica):


```javascript
function ejemplo() {
  apellido = "Pérez"; // Variable global accidental (evitar)
}

ejemplo();
console.log(apellido); // "Pérez"
```

2. Scope de Función (o Local)
El scope de función se refiere a las variables declaradas dentro de una función. Estas variables solo son accesibles dentro de esa función y no pueden ser usadas fuera de ella.

Variables locales: Declaradas dentro de una función usando let, const, o var.
Ejemplo:
```javascript
function ejemplo() {
  let mensaje = "Hola"; // Variable local
  console.log(mensaje); // "Hola"
}

console.log(mensaje); // Error: mensaje no está definido fuera de la función
```

3. Scope de Bloque
El scope de bloque se refiere a variables declaradas dentro de bloques de código (definidos por {}). Estas variables solo están disponibles dentro de ese bloque si se utilizan let o const. Las variables declaradas con var no respetan el scope de bloque y se "elevarán" (hoisting) al scope de la función o al global.

Variables de bloque: Declaradas dentro de bloques como if, for, while, etc., usando let o const.
Ejemplo:
```javascript
if (true) {
  let x = 10;
  console.log(x); // 10, dentro del bloque
}

console.log(x); // Error: x no está definida fuera del bloque
```

Con var, la variable se elevaría al contexto superior (scope de función o global):

```javascript
if (true) {
  var y = 20;
  console.log(y); // 20
}

console.log(y); // 20, con var, y está disponible fuera del bloque
```

4. Hoisting
JavaScript eleva (hoists) las declaraciones de variables y funciones al inicio de su scope, pero solo las declaraciones, no las asignaciones de valor. Esto aplica principalmente a variables declaradas con var y funciones.

Ejemplo de hoisting con var:
```javascript
console.log(a); // undefined, porque a está "elevada" (hoisted), pero no tiene valor
var a = 5;
```

Ejemplo sin hoisting (con let o const):

```javascript
console.log(b); // Error: b no está definida (no hay hoisting con let o const)
let b = 10;
```

5. Closures
Un closure en JavaScript es una función que "recuerda" el scope en el que fue creada, incluso después de que ese scope haya terminado. Esto permite que una función interna acceda a las variables de una función externa, incluso después de que la función externa haya finalizado.

Ejemplo de closure:
```javascript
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
```

Resumen:
- Scope global: Las variables son accesibles en cualquier parte del programa.
- Scope de función: Las variables son accesibles solo dentro de la función.
- Scope de bloque: Las variables declaradas con let o const están disponibles solo dentro de bloques.
- Hoisting: JavaScript "eleva" las declaraciones de variables y funciones al inicio de su scope.
- Closures: Funciones que "recuerdan" el scope en el que fueron creadas.

### var vs let vs const
En JavaScript, var, let, y const son palabras clave para declarar variables, pero se comportan de manera diferente en cuanto a scope, hoisting, y reasignación. A continuación, te explico las diferencias entre ellas, así como su relación con el hoisting (elevación) y el hoisting de funciones.

### Var
- Scope: var tiene scope de función. Si se declara dentro de una función, la variable solo será accesible dentro de esa función. Si se declara fuera de cualquier función, se convierte en una variable global. No respeta el scope de bloque.

```javascript
if (true) {
  var x = 10;
}
console.log(x); // 10, x está accesible fuera del bloque
```

- Reasignación
Las variables declaradas con var pueden ser reasignadas.
```javascript
var a = 5;
a = 10; // OK

```

- Hoisting: Las variables declaradas con var son elevadas (hoisted) al inicio de su contexto de ejecución (ya sea el contexto global o de función). Sin embargo, su valor es undefined hasta que se llega a la línea donde se les asigna un valor.

```javascript
console.log(b); // undefined, porque var b está "elevada" pero no tiene valor
var b = 5;

```

### let

- Scope: let tiene scope de bloque. Esto significa que las variables declaradas con let solo son accesibles dentro del bloque en el que fueron declaradas.

```javascript
if (true) {
  let y = 10;
}
console.log(y); // Error: y no está definida fuera del bloque
```
- Reasignación: Las variables declaradas con let pueden ser reasignadas, al igual que var.

```javascript
let c = 5;
c = 10; // OK

```

- Hoisting: Las variables declaradas con let también son "elevadas" (hoisted), pero a diferencia de var, no pueden ser accedidas antes de su declaración. Esto genera un error de referencia si intentas usar la variable antes de que se haya declarado. Este comportamiento es conocido como la Zona Temporal Muerta (TDZ).

```javascript
console.log(d); // Error: no se puede acceder a 'd' antes de su inicialización
let d = 5;

### Const
- Scope: const tiene scope de bloque, igual que let. Las variables declaradas con const solo son accesibles dentro del bloque en el que se declararon.

```javascript
if (true) {
  const e = 10;
}
console.log(e); // Error: e no está definida fuera del bloque
```
- Reasignación: A diferencia de var y let, las variables declaradas con const no pueden ser reasignadas. Una vez que se les asigna un valor, ese valor no puede cambiar. Sin embargo, si la variable const es un objeto o un arreglo, sus propiedades o elementos sí pueden ser modificados.

```javascript
const f = 5;
f = 10; // Error: no se puede reasignar una variable const

const arr = [1, 2, 3];
arr.push(4); // Esto es válido, porque estamos modificando el contenido del array, no reasignando
console.log(arr); // [1, 2, 3, 4]
```
- Hoisting: Las variables declaradas con const también son "elevadas" (hoisted) al inicio del bloque, pero al igual que let, no se pueden usar antes de ser declaradas. Si intentas acceder a la variable antes de su declaración, obtendrás un error de referencia.

```javascript
console.log(g); // Error: no se puede acceder a 'g' antes de su inicialización
const g = 5;
```

### Hosting de funciones
En JavaScript, las declaraciones de funciones también son elevadas (hoisted) al inicio de su scope. Esto significa que puedes llamar a una función antes de que se declare en el código. Sin embargo, esto solo funciona con las declaraciones de funciones y no con las expresiones de funciones.

Declaración de función (hoisting válido):
```javascript
saludar(); // Funciona porque la declaración de la función es "elevada"

function saludar() {
  console.log("Hola");
}
```

```javascript
despedir(); // Error: no se puede acceder a 'despedir' antes de su inicialización

const despedir = function() {
  console.log("Adiós");
};

```

| Característica  | `var`                          | `let`                         | `const`                       |
|-----------------|--------------------------------|-------------------------------|-------------------------------|
| **Scope**       | Función                        | Bloque                        | Bloque                        |
| **Reasignación**| Sí                             | Sí                            | No                            |
| **Hoisting**    | Sí, con valor `undefined`      | Sí, pero no accesible hasta la inicialización (TDZ) | Sí, pero no accesible hasta la inicialización (TDZ) |
| **Hoisting Funciones** | Las declaraciones de funciones son elevadas y pueden ser invocadas antes de ser definidas | Las expresiones de funciones no se elevan y no se pueden usar antes de ser definidas |


### Context
En JavaScript, el valor de this está determinado por el contexto de ejecución en el que se encuentra. El contexto puede cambiar dependiendo de cómo se llame una función. Aquí te explico cómo funciona this en diferentes contextos:

1. En el contexto global
En el contexto global, fuera de cualquier función, el valor de this es el objeto global. En un entorno de navegador, esto es window, mientras que en Node.js es global.

```javascript
console.log(this); // En el navegador, `this` es el objeto `window`
```

2. En el contexto de un objeto (método de un objeto)
Cuando this se usa dentro de un método de un objeto, su valor es el objeto al cual pertenece el método.

```javascript
const persona = {
  nombre: "Juan",
  saludar: function() {
    console.log(`Hola, soy ${this.nombre}`);
  }
};

persona.saludar(); // "Hola, soy Juan" (this se refiere al objeto `persona`)

```

### Arrow Function
En ECMAScript (JavaScript), tanto las funciones normales como las arrow functions permiten definir funciones, pero tienen diferencias clave en su comportamiento y uso:

this y contexto de ejecución
Función normal: En las funciones normales, el valor de this depende de cómo se llama a la función. this puede referirse al objeto que invoca la función, lo que significa que el contexto puede cambiar dependiendo de la invocación.

```javascript
function ejemplo() {
  console.log(this);
}

const obj = { ejemplo };
obj.ejemplo(); // Aquí `this` es `obj`
ejemplo();     // Aquí `this` es el contexto global (o `undefined` en strict mode)
```


Arrow function: Las arrow functions no tienen su propio this. Capturan el this del contexto en el que se definen. Esto significa que el valor de this dentro de una arrow function es el mismo que fuera de ella.

```javascript
const obj = {
  ejemplo: () => {
    console.log(this);
  }
};
obj.ejemplo(); // `this` se refiere al contexto donde se definió la función, no al objeto `obj`
```
this: Las funciones normales tienen un this dinámico, mientras que las arrow functions heredan el this del contexto donde se definen.
Constructores: Las funciones normales pueden ser usadas como constructores con new, pero las arrow functions no.
arguments: Las funciones normales tienen el objeto arguments, pero las arrow functions no.
Hoisting: Las funciones normales son hoisted, las arrow functions no.


### Closure

En JavaScript, un closure (o clausura) es una función que recuerda el entorno en el que fue creada, incluso después de que ese entorno haya dejado de existir. En otras palabras, un closure es cuando una función tiene acceso a las variables de su ámbito exterior, incluso después de que la función exterior haya terminado su ejecución.
¿Cómo funciona un closure?
Cuando una función se define dentro de otra función, la función interna puede acceder a:

Las variables definidas dentro de sí misma.
Las variables de la función exterior (su entorno).
Las variables globales.

Esto es lo que se conoce como alcance léxico (lexical scoping), y es lo que permite que las funciones internas "recuerden" el contexto en el que fueron creadas, creando un closure.

#### Ejemplo

```javascript
function exterior() {
  let contador = 0; // Variable de la función exterior

  function interior() {
    contador++; // La función interior puede acceder a la variable de la función exterior
    console.log(contador);
  }

  return interior;
}

const contadorClosure = exterior();
contadorClosure(); // 1
contadorClosure(); // 2
contadorClosure(); // 3
```


### Asincronicidad
La asincronicidad en JavaScript es una característica fundamental que permite que ciertas operaciones, como la lectura de archivos, consultas a una base de datos o peticiones a APIs, se ejecuten de manera no bloqueante. Esto significa que el código puede continuar ejecutándose mientras estas operaciones tardan en completarse, en lugar de detener la ejecución de todo el programa hasta que terminen.

¿Por qué es importante la asincronía?
JavaScript es un lenguaje single-threaded, es decir, ejecuta una sola operación a la vez. Si una operación es lenta, como una solicitud HTTP o una lectura de archivo, el resto del programa quedaría bloqueado si no fuera asincrónico. La asincronía permite que JavaScript maneje estas operaciones de forma más eficiente sin bloquear el flujo del programa.

¿Por qué es importante la asincronía?
JavaScript es un lenguaje single-threaded, es decir, ejecuta una sola operación a la vez. Si una operación es lenta, como una solicitud HTTP o una lectura de archivo, el resto del programa quedaría bloqueado si no fuera asincrónico. La asincronía permite que JavaScript maneje estas operaciones de forma más eficiente sin bloquear el flujo del programa.


¿Cómo funciona la asincronía en JavaScript?
JavaScript utiliza un modelo basado en el event loop (bucle de eventos) para manejar la asincronía. Cuando se encuentra con una operación asincrónica, la coloca en una cola de tareas o de microtareas (dependiendo del tipo de operación) y continúa ejecutando el resto del código. Una vez que el call stack (pila de llamadas) está vacío, el event loop toma las tareas de la cola y las ejecuta una a una.

Principales mecanismos de asincronía:
Callbacks: Los callbacks fueron la primera forma de manejar la asincronía en JavaScript. Un callback es una función que se pasa como argumento a otra función, y se ejecuta cuando la operación asincrónica termina.

```javascript
console.log('Inicia');

setTimeout(() => {
  console.log('Esta es una operación asincrónica');
}, 1000);

console.log('Termina');
```

Promesas: Las promesas son una evolución de los callbacks que proporcionan una forma más estructurada de manejar la asincronía. Una promesa representa un valor que puede estar disponible ahora, en el futuro o nunca. Puede estar en uno de tres estados:

Pendiente: la promesa aún no ha sido resuelta o rechazada.
Resuelta (fulfilled): la operación asincrónica se completó con éxito.
Rechazada (rejected): la operación asincrónica falló.

```javascript
const promesa = new Promise((resolve, reject) => {
  setTimeout(() => {
    const exito = true;

    if (exito) {
      resolve('Operación exitosa');
    } else {
      reject('Error en la operación');
    }
  }, 1000);
});

promesa
  .then(resultado => {
    console.log(resultado); // "Operación exitosa"
  })
  .catch(error => {
    console.error(error);
  });
```

async/await: Introducido en ECMAScript 2017, async/await es una sintaxis más clara y concisa para trabajar con promesas. Permite escribir código asincrónico de manera que se vea y se comporte como código sincrónico, lo que lo hace más fácil de leer y mantener.

async convierte una función en asincrónica y siempre retorna una promesa.
await espera a que una promesa se resuelva o se rechace antes de continuar con la ejecución del código.

```javascript
async function obtenerDatos() {
  try {
    const respuesta = await fetch('https://api.example.com/datos');
    const datos = await respuesta.json();
    console.log(datos);
  } catch (error) {
    console.error('Error:', error);
  }
}

obtenerDatos();
```


### Event Loop
El event loop es lo que permite que JavaScript gestione tareas asincrónicas y garantice que el código asincrónico se ejecute en el momento adecuado, sin interrumpir el flujo principal de ejecución.

Call Stack (Pila de llamadas): La pila de llamadas contiene las funciones que están en proceso de ejecución. JavaScript ejecuta una función tras otra, empujando (push) funciones en la pila y sacándolas (pop) cuando terminan.

Callback Queue (Cola de callbacks): Las operaciones asincrónicas (como las de setTimeout, eventos del DOM, o fetch) se colocan en la cola de callbacks una vez que completan su tarea, esperando a que la pila de llamadas esté vacía para ser procesadas.

Event Loop (Bucle de eventos): El event loop es un ciclo que sigue revisando si la pila de llamadas está vacía. Si lo está, toma la primera tarea de la cola de callbacks y la empuja en la pila de llamadas para ser ejecutada.

Microtask Queue (Cola de microtareas): Las promesas resueltas se colocan en una cola de microtareas. Esta cola tiene prioridad sobre la cola de callbacks, lo que significa que las microtareas se procesan antes que las tareas en la cola de callbacks.