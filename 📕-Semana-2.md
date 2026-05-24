# Ejecución del Código
## C++ - Inserción de datos manualmente
Para implementar estos métodos numéricos haremos uso de los códigos: [Lagrange](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/cpp/Lagrange.cpp) y [Newton](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/cpp/diferencias_divididas.cpp)
### Interpolación de Lagrange
* Insertamos los datos del excel en la terminal e Interpolamos para x = 3.5:

![Inter_Lagrange](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_2/image2.png)

* A continuación se genera un Archivo Excel con los datos dados donde podemos graficar la función con las herramientas de Excel:

![excel_Lagrange](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_2/image4.png)

![excel_grafica](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_2/excel_grafica.png)

### Interpolación de Newton

* De la misma forma que en el primer caso ingresamos los datos e Interpolamos para x = 3.5:

![Inter_Newton](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_2/image1.png)

* Igualmente nos genera un Archivo Excel para poder graficar y como es de esperar la gráfica es la misma:

![excel_Newton](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_2/image3.png)

***

## Python
El propósito de este nuevo código en Python ([Interpolación en python](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/python/Interpolacion_Lagrange_Newton.py)) es automatizar la lectura de los datos y generar una gráfica directamente.
### Interpolación para x = 0.32
* Ejecutado el código observamos que los métodos Lagrange y Newton dan el mismo resultado, por lo que comparten el mismo error si lo comparamos al evaluarlo con la función original:

![interpolación_python](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_2/interpolacion_python.png)

### Gráfico Lagrange y Newton
* En primera instancia podemos deducir que la función generada por ambos métodos es el mismo, esto es correcto puesto que ambos son caminos distintos para crear el mismo polinomio de interpolación:

![comparacion_metodos](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/data/processed/1_comparacion_metodos.png)

### Interpolación vs Función Real
* Pese a compartir los mismos puntos observamos que ambas funciones difieren demasiado, para poder tener una mayor precisión sería adecuado aumentar más los puntos a interpolar, sin embargo, al pasar cierto limite se presenta el Fenómeno de Runge:

![comparacion_funcion_real](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/data/processed/2_fenomeno_runge.png)