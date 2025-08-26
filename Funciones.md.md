# ¿Cuál es la diferencia entre una declaración de función y una expresión de función?

En JavaScript podemos definir funciones de dos formas principales: **declaraciones de función** y **expresiones de función**. La diferencia más importante es que las declaraciones son *hoisting*, es decir, se elevan al inicio del código y pueden usarse antes de estar escritas. En cambio, las expresiones de función solo pueden usarse después de ser definidas.

Las declaraciones de función se escriben con la palabra clave `function` seguida del nombre de la función. Esto es muy común cuando necesitamos funciones que se usen en múltiples lugares de un programa. Por su parte, las expresiones de función suelen asignarse a una variable o constante, y pueden ser funciones anónimas (sin nombre), lo que resulta útil en programación funcional o cuando queremos pasar una función como parámetro a otra.

Comprender la diferencia es clave para evitar errores. Usar una función antes de declararla funciona si es una declaración de función, pero provocará un error si es una expresión de función.

En el ejemplo vemos que la función saludar() es una declaración, por lo que puede llamarse incluso antes de estar escrita. La función despedir, en cambio, es una expresión asignada a una constante, y solo se puede usar después de definirse. Esto demuestra cómo las dos formas son similares en funcionalidad, pero distintas en comportamiento.

## Ejemplo
```javascript
// Declaración de función
function saludar() {
    console.log("Hola desde una declaración de función");
}

// Expresión de función
const despedir = function() {
    console.log("Adiós desde una expresión de función");
};

saludar();
despedir();
