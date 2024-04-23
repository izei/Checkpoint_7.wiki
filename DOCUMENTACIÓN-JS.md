# **DOCUMENTACIÓN JS**


### ¿Qué diferencia a Javascript de cualquier otro lenguaje de programación?
1. **Lenguaje de programación del lado del cliente:** JavaScript es principalmente conocido como el lenguaje de programación del lado del cliente, lo que significa que se ejecuta en el navegador web del usuario. Esto permite la creación de aplicaciones web interactivas y dinámicas.
2. **Interpretado y de tipado dinámico:** JavaScript es un lenguaje interpretado, lo que significa que el código se ejecuta directamente sin necesidad de compilación previa. Además, es de tipado dinámico, lo que permite la asignación de diferentes tipos de datos a las variables sin necesidad de declarar explícitamente su tipo.
3. **Funciones de orden superior:** JavaScript admite funciones de orden superior, lo que significa que las funciones pueden ser pasadas como argumentos a otras funciones, retornadas por otras funciones y asignadas a variables. Esto permite un estilo de programación más flexible y funcional.
4. **Prototipado en lugar de clases:** A diferencia de los lenguajes orientados a objetos tradicionales que utilizan clases para definir la estructura de los objetos, JavaScript utiliza prototipos. Esto permite la herencia de propiedades y métodos a través de la cadena de prototipos en lugar de a través de clases.
5. **Dinámico y flexible:** JavaScript es un lenguaje muy flexible que permite la modificación de objetos y estructuras de datos en tiempo de ejecución. Esto hace que sea muy adecuado para tareas como la manipulación del DOM, la creación de interfaces de usuario interactivas y la construcción de aplicaciones web en tiempo real.

***

### ¿Cuáles son algunos tipos de datos JS?

> Los tipos de datos en JavaScript se utilizan para almacenar y manipular diferentes tipos de valores en los programas. Cada tipo de dato tiene sus propias características y se utiliza para diferentes propósitos.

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

> Los strings en JavaScript se utilizan para almacenar y manipular texto. Son una secuencia de caracteres, que pueden incluir letras, números, símbolos y espacios en blanco. Los strings son muy útiles en la programación web.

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

**Toma de decisiones:**

![Captura de pantalla 2024-04-23 134059](https://github.com/izei/Checkpoint_7/assets/52029375/bf526b6f-b4a7-437f-b821-e1f096be09d2)

**Validación de datos:** 

![Captura de pantalla 2024-04-23 134228](https://github.com/izei/Checkpoint_7/assets/52029375/008033a1-afe8-4881-bce8-56a8b4ce03a6)

**Control de bucles:**

![Captura de pantalla 2024-04-23 134328](https://github.com/izei/Checkpoint_7/assets/52029375/3a68bf9d-184c-4699-bd50-7ac110de2143)

**Manejo de errores:**

![Captura de pantalla 2024-04-23 134446](https://github.com/izei/Checkpoint_7/assets/52029375/c5e5188f-540f-46ef-9dba-8bba097364c6)

***

### **¿Qué es un operador ternario?**

> Un operador ternario es un tipo especial de operador condicional que permite expresar una condición de manera más concisa en comparación con un bloque de código if...else. Este operador se llama "ternario" porque toma tres operandos: una condición, una expresión que se evalúa si la condición es verdadera, y otra expresión que se evalúa si la condición es falsa.

**Ejemplo:**

![4](https://github.com/izei/Checkpoint_7/assets/52029375/9d0314ee-78ac-47ee-907e-3f6383f61540)


***

### **¿Cuál es la diferencia entre una declaración de función y una expresión de función?**

> La principal diferencia entre una declaración de función y una expresión de función radica en cómo se definen y cómo se comportan en el código. Las declaraciones de función son elevadas al principio de su contexto de ejecución, mientras que las expresiones de función se comportan como cualquier otra expresión y deben estar disponibles en el código antes de ser utilizadas.

**Ejemplos:**

**Declaración de función:**

> Una declaración de función, también conocida como "function declaration", es cuando defines una función utilizando la palabra clave function seguida por un nombre de función y luego el cuerpo de la función. Una declaración de función se puede acceder y utilizar en cualquier parte del código, incluso antes de que se haya definido la función, debido al concepto de "hoisting" en JavaScript.

![1](https://github.com/izei/Checkpoint_7/assets/52029375/4be2bc3c-ca81-4a22-b413-6515e36c4144)

**Expresión de función:**

> Una expresión de función, también conocida como "function expression", es cuando defines una función como parte de una expresión más grande, como una asignación a una variable o como un argumento de otra función. Las expresiones de función no son elevadas (hoisted), lo que significa que no se pueden acceder a ellas antes de que se haya definido en el código.

![2](https://github.com/izei/Checkpoint_7/assets/52029375/a6c301a8-1302-472c-8801-f5bd7756e6a7)

***

### **¿Qué es la palabra clave "this" en JS?**

> Es una referencia dinámica que apunta al objeto en el contexto actual de ejecución. Su valor se determina en tiempo de ejecución y puede cambiar dependiendo de cómo se llama una función.

**Método de objeto:**

> Cuando "this" se usa dentro de un método de un objeto, hace referencia al propio objeto al que pertenece el método.

![Captura de pantalla 2024-04-23 135053](https://github.com/izei/Checkpoint_7/assets/52029375/97204a9a-d80f-479b-b39d-13496e97dec3)

**Función regular:**

> En una función regular que no es un método de objeto, "this" se refiere al objeto global en el navegador (window) o al objeto global en Node.js (global).

![Captura de pantalla 2024-04-23 133306](https://github.com/izei/Checkpoint_7/assets/52029375/683a4baa-4f85-4e1d-94a3-5ae8e5bc58a7)

**Evento de DOM:**

> Cuando se usa "this" dentro de un evento de DOM, hace referencia al elemento que desencadenó el evento.

![Captura de pantalla 2024-04-23 133410](https://github.com/izei/Checkpoint_7/assets/52029375/623ac388-8aee-4d6a-acb8-73169ec34127)


