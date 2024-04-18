# **DOCUMENTACIÓN JS**


### ¿Qué diferencia a Javascript de cualquier otro lenguaje de programación?
> Lo que diferencia a JavaScript de otro lenguaje es que se ejecuta en el navegador web del usuario, puede cambiar los tipos de datos fácilmente, se adapta a diferentes estilos de programación, maneja eventos y tareas en segundo plano, tiene muchas herramientas útiles y funciona en varios dispositivos y sistemas.

***

### ¿Cuáles son algunos tipos de datos JS?
> **Number:** Almacena valores numéricos, ya sean enteros o con decimales.

`var edad = 30;`
`var precio = 19.99;`

> **String:** Almacena texto entre comillas simples o dobles. 

`var nombre = "Izei";`
`var mensaje = '¡Hola mundo!';`

> **Boolean:** Almacena valores de verdadero (true) o falso (false). 

`var valorVerdadero = true;`
`var valorFalso = false;`

> **Array:** Almacena una colección ordenada de valores, que pueden ser de cualquier tipo.

`var numeros = [1, 2, 3, 4, 5];`
`var colores = ['rojo', 'verde', 'azul'];`

> **Object:** Almacena una colección de pares clave-valor.

`var persona = {
    nombre: 'Izei',
    edad: 17,
    estudiando: true
};
`

***

### **¿Cuáles son las tres funciones de String en JS?**

> **length():** Esta función te dice cuántos caracteres hay en una cadena.

`var mensaje = "Hola";
var longitud = mensaje.length;`

> **indexOf():** Esta función te dice en qué posición comienza un determinado texto dentro de una cadena.

`var frase = "Estoy estudiando programación";
var posicion = frase.indexOf("estudiando ");`

> **toUpperCase() y toLowerCase():** Estas funciones convierten una cadena en mayúsculas o minúsculas.

`var texto = "Hola Mundo";
var enMayusculas = texto.toUpperCase(); 
var enMinusculas = texto.toLowerCase();`

***

### **¿Qué es un condicional?**

> Un condicional en programación es una estructura que permite tomar decisiones basadas en condiciones específicas. Básicamente, un condicional evalúa una expresión booleana (que puede ser verdadera o falsa) y ejecuta cierto bloque de código dependiendo del resultado de esa evaluación.

**Sintaxis:**

![3](https://github.com/izei/Checkpoint_7/assets/52029375/961b6a8a-8705-4da2-88d9-acf163fcfb4d)


***

### **¿Qué es un operador ternario?**

> Un operador ternario es un tipo especial de operador condicional que permite expresar una condición de manera más concisa en comparación con un bloque de código if...else. Este operador se llama "ternario" porque toma tres operandos: una condición, una expresión que se evalúa si la condición es verdadera, y otra expresión que se evalúa si la condición es falsa.

**Ejemplo:**

![4](https://github.com/izei/Checkpoint_7/assets/52029375/9d0314ee-78ac-47ee-907e-3f6383f61540)


***

### **¿Cuál es la diferencia entre una declaración de función y una expresión de función?**

> La principal diferencia entre una declaración de función y una expresión de función radica en cómo se definen y cómo se comportan en el código. Las declaraciones de función son elevadas al principio de su contexto de ejecución, mientras que las expresiones de función se comportan como cualquier otra expresión y deben estar disponibles en el código antes de ser utilizadas.

**Ejemplos:**

Declaración de función:

![1](https://github.com/izei/Checkpoint_7/assets/52029375/4be2bc3c-ca81-4a22-b413-6515e36c4144)

Expresión de función:

![2](https://github.com/izei/Checkpoint_7/assets/52029375/a6c301a8-1302-472c-8801-f5bd7756e6a7)

***

### **¿Qué es la palabra clave "this" en JS?**

>  Es una referencia dinámica que apunta al objeto en el contexto actual de ejecución. Su valor se determina en tiempo de ejecución y puede cambiar dependiendo de cómo se llama una función.