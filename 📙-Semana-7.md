# Ejecución del código

1. El [código](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/python/tarea_semana_8.py) cargara los datos del Excel ubicados en la carpeta assets/raw/

2. Con los datos cargados pedirá seleccionar entre 3 opciones

> Spline Cúbico Natural + Newton

> Primera Derivada — Diferencias Centradas

> Raíces por Bisección

> Salir

3. Una vez elegido el método podemos analizar la señal generada por este sensor piezoeléctrico

## Parte 1 - Interpolación con Spline Cúbico Natural
### 1. Construcción de la señal mediante Spline Cúbico Natural
* Gráfica realizada con el Método de Spline Cúbico Natural y Diferencias Divididas de Newton:

![SCN_VS_DDN](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/data/processed/opcion1_spline_newton.png)

* Grafica ampliada:

![SCN_ampliada](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_8/SCN_ampliado.png)

### 2. y 3. Estimación del voltaje en t = 4.3 ms y t = 8.7 ms, y comparación con Diferencias Divididas de Newton

Al ejecutar el código y elegir la Opción 1 e ingresar los puntos dados obtenemos como resultado:

![SCN_resultados](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_8/SCN_resultados.png)

Al comparar observamos que estos difieren con un error alrededor de una centésima para el primer valor y cuatro milésimas para el segunda.

***

## Parte 2 - Derivación Numérica por Diferencias Centradas
### 1. Tasa de cambio del voltaje
* Al Elegir la opción 2 se nos desplegara un índice con una selección de puntos en los que podemos evaluar:

![DC_indice](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_8/DC_indice.png) 

* Ingresamos los índices para t = 4.0 ms, t = 8.0 ms y t = 12.0 ms:

![DC_resultados](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_8/DC_resultados.png)

* Gráfica de la función original y primera derivada por este método:

![DC_gráfica](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_8/DC_graficos.png)
### 2. Interpretación del signo
Con el signo de la primera derivada podemos interpretar la **monotonía (crecimiento o decrecimiento)** del voltaje para cada punto, según lo obtenido el potencial **decrece en t = 4.0 ms y t = 8.0 ms**, y **crece en t = 12.0 ms**.

***

## Parte 3 - Búsqueda de raíces por bisección
### 1. Identificación del cruce por cero
* Para tener una idea en que intervalos sucede el cruce por cero nos apoyaremos de la gráfica generada por Splines Cúbicos Naturales:

![SCN_ampliada2](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_8/SCN_ampliado.png)

Estimamos que la primera raíz se encuentra entre t = 6 ms y t = 8 ms, mientras que la segunda está entre t = 8 ms y t = 12 ms.
### 2. Obtención de la primera raíz
* Ponemos los valores estimados en nuestro intervalo y hacemos la iteración:

![resultados_raiz1](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_8/MB_resultados_raiz1.png)

Después de 12 iteraciones calculamos en qué punto se realizó el primer cruce por cero, con el método anterior inferimos que el voltaje decreció desde t = 4.0 ms y siguió decreciendo en t = 8.0 ms.

![grafica_raiz1](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_8/MB_raiz1.png)

### 3. y 4. Iteramos para encontrar la segunda raíz
* Repetimos los pasos realizados en 2.:

![resultados_raiz2](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_8/MB_resultados_raiz2.png)

Con estos resultados deducimos que en algún punto después de t = 8.0 ms el voltaje empezó elevarse puesto que vuelve a pasar por cero y siguió hasta t = 12.0 ms.

![grafica_raiz2](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_8/MB_raiz2.png)