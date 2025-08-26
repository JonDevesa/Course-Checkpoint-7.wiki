# ¿Qué es un condicional?

Un condicional en JavaScript es una estructura que permite que el programa tome decisiones en función de si una condición se cumple o no. De esta manera, el código no sigue siempre un mismo camino, sino que puede cambiar su comportamiento dependiendo de las circunstancias.

El condicional más común es el `if`. Se puede usar solo, acompañado de `else` o en combinación con `else if` para manejar múltiples escenarios. Estas estructuras se basan en evaluar una expresión booleana, que devuelve `true` o `false`. Dependiendo del resultado, se ejecuta un bloque de código u otro.

Los condicionales son fundamentales porque permiten que los programas reaccionen a diferentes entradas o situaciones. Desde validar datos en un formulario hasta decidir qué pantalla mostrar en una aplicación, los condicionales son una herramienta clave en cualquier lenguaje de programación.

En el siguiente ejemplo, la variable edad se evalúa en tres escenarios distintos. Si es menor de 18, muestra un mensaje; si está entre 18 y 25, muestra otro; y si es mayor de 25, muestra un tercero. Esto ilustra cómo los condicionales permiten personalizar la ejecución del programa según los datos.

## Ejemplo
```javascript
let edad = 20;

if (edad < 18) {
    console.log("Eres menor de edad");
} else if (edad >= 18 && edad <= 25) {
    console.log("Eres un adulto joven");
} else {
    console.log("Eres mayor de 25");
}
