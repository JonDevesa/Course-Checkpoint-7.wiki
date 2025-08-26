# ¿Qué es la palabra clave "this" en JS?

La palabra clave `this` en JavaScript es especial porque hace referencia a un objeto, pero el objeto al que apunta depende del contexto. En el ámbito global, `this` se refiere al objeto global (en navegadores, `window`). Dentro de un objeto, normalmente hace referencia a ese mismo objeto. Esto lo convierte en una herramienta poderosa pero, al mismo tiempo, confusa para principiantes.

El valor de `this` puede cambiar dependiendo de cómo se invoque una función. Si se llama como un método de un objeto, `this` apunta al objeto. Pero si se ejecuta en una función independiente, puede apuntar al objeto global o incluso ser `undefined` en modo estricto. Por eso, entender el contexto es esencial para usarlo correctamente.

`this` se utiliza mucho en programación orientada a objetos en JavaScript y en frameworks como React, donde permite acceder y manipular datos de componentes. Es un recurso clave para escribir código reutilizable y organizado.

En el ejemplo presentado a continuacion, vemos que la función saludar está dentro de un objeto persona. Cuando se invoca con persona.saludar(), el valor de this apunta al propio objeto, por lo que puede acceder a la propiedad nombre. Esto demuestra cómo el comportamiento de this depende directamente del contexto en que se use.

## Ejemplo
```javascript
const persona = {
    nombre: "Laura",
    saludar: function() {
        console.log("Hola, soy " + this.nombre);
    }
};

persona.saludar();
