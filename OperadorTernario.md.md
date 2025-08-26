# ¿Qué es un operador ternario?

El operador ternario en JavaScript es una forma compacta de escribir un condicional `if-else`. Se llama ternario porque utiliza tres partes: una condición, un valor si la condición es verdadera y otro valor si es falsa. Su sintaxis es:  
`condicion ? valor_si_verdadero : valor_si_falso;`.

Este operador resulta muy útil en casos sencillos en los que queremos evaluar rápidamente algo y devolver un valor. Hace que el código sea más corto y legible, aunque no debe usarse para decisiones complejas, donde es preferible un condicional tradicional.

Se usa habitualmente para asignar valores en función de una condición, mostrar mensajes o simplificar código que de otro modo ocuparía varias líneas.

En el ejemplo que se presenta a continuación, vemos como la condición edad >= 18 evalúa si la edad es 18 o más. Si se cumple, el valor asignado a mensaje es "Eres mayor de edad". Si no, es "Eres menor de edad". Esto muestra cómo el operador ternario puede reemplazar un if-else de forma más concisa.

## Ejemplo
```javascript
let edad = 17;
let mensaje = (edad >= 18) ? "Eres mayor de edad" : "Eres menor de edad";

console.log(mensaje);
