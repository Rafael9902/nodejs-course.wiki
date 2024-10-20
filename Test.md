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
