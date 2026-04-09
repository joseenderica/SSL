# Trabajo #0 - "Hello World" en el lenguaje C

- Compilador: GCC
- Versión del compilador: 15.2.1
- Versión de C: C23

# hello.c
![Código de hello.c](images/0.png)

# Prueba del compilador 

![Compilación y prueba del programa empleando el estándar C23](images/1.png)

Adicionalmente:
- Compilador: GCC
- Versión del compilador: 15.2.1
- Versión de C: C2Y

![Prueba compilación con C2Y y resultado](images/2.png)

# Ejecución redireccionando la salida a output.txt

![Ejecución del binario, redireccionando la salida al archivo *output.txt*](images/3.png)

# Compilación y ejecución con Make
Make no hace nada por sí mismo, necesita que le especifiquemos lo que debe hacer (compilar, ejecutar, etc) en el archivo *Makefile*:

![Archivo *Makefile* para hello.c](images/4.png)

Con este podemos automatizar la compilación y ejecución de binarios según necesitemos, sin tener que escribir todo a mano en la terminal cada vez que hagamos algún cambio, como vemos a continuación:

![Compilación y ejecución con *make*](images/5.png)


