# RESULTADOS DE LOS CÓDIGOS

La ejecución de este código en Matlab ([Raices](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/matlab/metodos_numericos_raices.m)), nos da los siguientes resultados

## RAICES DE ECUACIONES

Trabajo en clase:

- Para el método de Bisección:

![Resultado Bisección](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_5/biseccion.png)

- Para el método de Newton-Raphson:

![Resultado Newton-Raphson](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_5/newtonraphson.png)

- Para el método de la Secante:

![Resultado Secante](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_5/secante.png)

- La comparación de los métodos:

![Comparación](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_5/comparacion.png)

Conclusión: En cuanto a número de iteraciones, el método de Newton-Raphson converge más rápido con 10 iteraciones, siguiéndole el método de la Secante con 26, mientras que en el de Bisección no existe un cambio de signo que permita hallar una raíz en dicho intervalo.

La razón por la cual el método de Newton-Raphson converge más rápido es porque al acercarse a la raíz el error se reduce a su cuadrado con cada iteración, esto por usar derivada exacta mientras que la secante al usar una aproximación en elementos finitos es más lenta esta reducción.