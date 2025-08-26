# ¿Cuáles son las tres funciones de String en JS?

Las cadenas de texto en JavaScript incluyen varias funciones predefinidas que facilitan su manipulación. Tres de las más usadas son `toUpperCase()`, `toLowerCase()` y `length`. Con ellas podemos transformar y analizar cadenas de forma sencilla, sin necesidad de escribir código complejo.

La función `toUpperCase()` convierte todos los caracteres de un string a mayúsculas, útil para normalizar datos como títulos o etiquetas. Por el contrario, `toLowerCase()` transforma el texto en minúsculas, lo cual es ideal al comparar entradas de usuario, asegurando que no importe si se escribió con mayúsculas o minúsculas. Por último, la propiedad `length` devuelve la longitud de la cadena, lo cual resulta muy útil en validaciones de formularios (por ejemplo, comprobar que una contraseña tenga al menos 8 caracteres).

Gracias a estas funciones, JavaScript nos da herramientas listas para usar que simplifican la programación. Esto es especialmente útil para principiantes, porque evita tener que implementar algoritmos básicos desde cero.

En el ejemplo declaramos la variable mensaje con el valor "Hola Mundo". Con toUpperCase() se transforma en mayúsculas, con toLowerCase() en minúsculas, y con length obtenemos el número de caracteres. Esto demuestra cómo manipular texto en JavaScript de manera rápida y sencilla.

## Ejemplo
```javascript
let mensaje = "Hola Mundo";

console.log(mensaje.toUpperCase()); // "HOLA MUNDO"
console.log(mensaje.toLowerCase()); // "hola mundo"
console.log(mensaje.length);        // 10
