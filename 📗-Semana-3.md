# Ejecución del código
El código en Matlab ([Diferencias en Interpolación](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/matlab/Interpolaciones_dif.m)) nos permite observar estas variaciones en la generación de graficas por cada método de interpolación.
## Creación de una función a mano aleatoria
![alt](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_3/image3.jpeg)

Cada punto (x, y) de esta función será guardado en un Excel el cual será leído por nuestro código.
## Interpolación Múltiple: Matricial, Lagrange, Newton y Spline
* Ejecutamos nuestro código para comparar las funciones generadas por cada método:

![Interp1](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_3/image1.jpeg)
![Interp2](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_3/image2.jpeg)

Como se esperaba por el analisis en la [Semana 2](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/wiki/%F0%9F%93%95-Semana-2), las gráficas producidas por la **Interpolación de Lagrande y Newton** son esencialmente las mismas, además presentan esas oscilaciones violentas en los extremos al incrementar el número de puntos a interpolar. A estos métodos se suma el **Método Matricial y por Splines Cúbicos**, teniendo el primero características similares a los anteriores, mientras que el segundo recrea casi a la perfección la función esperada.

La explicación de este resultado la da el **Fenómeno de Runge**:  

* Los métodos **Matricial, de Lagrange y de Newton** intentan ajustar un **único polinomio global de alto grado** a todo el conjunto de puntos; al aumentar el número de datos (n), el grado del polinomio crece (n-1), lo que genera **derivadas de orden superior extremadamente elevadas** que causan oscilaciones violentas e incontrolables, especialmente cerca de los extremos del intervalo.

* El **Spline Cúbico** evita este problema mediante una estrategia de **interpolación segmentada**, donde en lugar de usar una sola función compleja, conecta cada par de puntos consecutivos con un polinomio local de grado 3 de baja oscilación intrínseca, **asegurando además la continuidad de la primera y segunda derivada en los puntos de unión** (nodos) para mantener la suavidad de la curva sin disparar el grado de las funciones.