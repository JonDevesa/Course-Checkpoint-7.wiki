# ¿Cuáles son algunos tipos de datos JS?

En JavaScript, los tipos de datos son esenciales porque definen cómo se almacena y manipula la información en un programa. Entre los tipos **primitivos** más usados encontramos los números (`Number`), las cadenas de texto (`String`) y los valores booleanos (`Boolean`). También existen `undefined` (cuando una variable no tiene valor) y `null` (cuando se define que no hay un valor asignado). Estos tipos son los bloques más básicos del lenguaje.

Además de los primitivos, tenemos tipos más complejos como los **objetos** y los **arrays**. Los objetos almacenan información en pares clave-valor, lo que resulta ideal para representar entidades como personas, productos o configuraciones. Los arrays, en cambio, son listas ordenadas que permiten guardar varios valores en una sola variable, algo muy útil para recorrer datos o aplicar operaciones sobre conjuntos de elementos.

Un aspecto único de JavaScript es que es un lenguaje de **tipado débil y dinámico**. Esto significa que una misma variable puede cambiar de tipo a lo largo del programa. Por ejemplo, una variable puede empezar siendo un número y más tarde convertirse en un string. Esto da gran flexibilidad, pero también puede causar errores si no se controla adecuadamente.

En este ejemplo vemos distintos tipos de datos. numero almacena un número, texto una cadena, esValido un valor booleano, lista un array con varios elementos y persona un objeto con dos propiedades. Esto ilustra cómo JavaScript puede manejar diferentes tipos de información en un mismo programa.

## Ejemplo
```javascript
let numero = 42;         
let texto = "Hola";      
let esValido = true;     
let lista = [1, 2, 3];   
let persona = {nombre: "Ana", edad: 25};
