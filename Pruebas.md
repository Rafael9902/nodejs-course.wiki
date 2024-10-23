Las pruebas unitarias y las pruebas de integración son dos tipos importantes de pruebas de software que se utilizan para garantizar la calidad y el correcto funcionamiento de una aplicación. Aunque ambos tipos de pruebas tienen como objetivo identificar errores y verificar el comportamiento del código, lo hacen a diferentes niveles y con enfoques distintos.

## 1. Pruebas Unitarias (Unit Tests)
Las pruebas unitarias se centran en probar unidades individuales de código, como una función, un método, o una clase. El objetivo es garantizar que cada unidad funcione de acuerdo con las especificaciones. Estas pruebas son pequeñas y aisladas, lo que significa que no dependen de otras partes del sistema.

Características:
Alcance limitado: Verifican el funcionamiento de una pequeña porción del código.
Aislamiento: Las unidades de código probadas se aíslan mediante el uso de mocks o stubs para simular dependencias externas (como bases de datos, APIs, etc.).
Rápidas de ejecutar: Debido a su naturaleza aislada, las pruebas unitarias son muy rápidas, lo que las hace ideales para ejecutarse frecuentemente durante el desarrollo.
Gran cobertura de código: Se utilizan para cubrir la mayor cantidad de casos posibles dentro de una unidad de código.

```javascript
function sumar(a, b) {
  return a + b;
}

module.exports = sumar;
```

```javascript
const sumar = require('./sumar');

test('suma de dos números', () => {
  expect(sumar(1, 2)).toBe(3);
  expect(sumar(5, 5)).toBe(10);
});
```

En este caso, estamos probando que la función sumar devuelve el resultado correcto para diferentes entradas, sin involucrar ningún otro componente.

Ventajas de las pruebas unitarias:
- Fáciles de escribir y mantener.
- Localizan errores rápidamente en partes específicas del código.
- Ayudan a validar la lógica de negocio y a prevenir errores al realizar refactorizaciones.
Desventajas:
- No detectan problemas de interacción entre componentes.
- No prueban el sistema en su conjunto, por lo que puede que no reflejen errores que ocurran en situaciones más complejas.

## 2. Pruebas de Integración (Integration Tests)
Las pruebas de integración verifican cómo diferentes componentes o módulos de una aplicación funcionan juntos. En lugar de probar una unidad aislada, estas pruebas evalúan si las unidades trabajan correctamente cuando se integran y colaboran entre sí.

Características:
Alcance más amplio: Prueban la interacción entre múltiples partes del sistema, como diferentes módulos, bases de datos, servicios externos, o APIs.
Realismo: A menudo implican recursos reales, como bases de datos reales o servidores de prueba, en lugar de mocks.
Identificación de problemas de integración: Permiten encontrar problemas que surgen de la combinación de varios componentes que interactúan entre sí.
Ejemplo de una prueba de integración:
Imaginemos un servicio que depende de una base de datos. La función obtenerUsuarioPorId recupera un usuario según su ID.

Ventajas de las pruebas de integración:
- Verifican que los componentes funcionen correctamente en conjunto.
- Detectan errores que no se pueden ver en pruebas unitarias, como problemas de comunicación entre módulos o integración de datos.
-  Simulan escenarios más reales que prueban el comportamiento completo del sistema.
Desventajas:
- Son más lentas que las pruebas unitarias, ya que implican la interacción entre componentes o sistemas reales (como bases de datos).
- Pueden ser más difíciles de configurar y mantener debido a la complejidad de las dependencias.
- Pueden ser más difíciles de depurar cuando fallan, ya que involucran múltiples partes del sistema.

| Característica               | Pruebas Unitarias                      | Pruebas de Integración                    |
|------------------------------|----------------------------------------|------------------------------------------|
| **Alcance**                  | Pequeñas, pruebas de unidades de código | Más amplio, pruebas de múltiples componentes en conjunto |
| **Dependencias**             | Aisladas (uso de mocks y stubs)        | Reales o simuladas (bases de datos, APIs, etc.) |
| **Velocidad**                | Muy rápidas                            | Más lentas, especialmente si involucran sistemas externos |
| **Propósito**                | Verificar la lógica interna de funciones o clases | Verificar que diferentes partes del sistema interactúan correctamente |
| **Facilidad de mantenimiento** | Generalmente más fáciles de mantener  | Más complejas de mantener debido a las dependencias externas |
| **Frecuencia de ejecución**  | Ejecutadas con frecuencia durante el desarrollo | Se ejecutan menos frecuentemente, a menudo en entornos de integración continua |
