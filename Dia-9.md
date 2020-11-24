# Traduccion directa de variables

Lo primero que hice fue hacer una traduccion a las variables de assembler que se utilizan en cada uno de los ambitos del programa.

Como ya habia hablado en el desarollo previo de el proyecto 2 y demostrare en una tabla son .word (int, char) y .asciz (boolean).
Ahora para registro de vairables y referencia a las mismas el metodo utilizado es el de tipo registered direct or indexed. (es decir llamadas a el valor ubicado entre corchetes).

Referencias:

[GNU ARM Assembler Quick Reference ](https://www.ic.unicamp.br/~celio/mc404-2014/docs/gnu-arm-directives.pdf)