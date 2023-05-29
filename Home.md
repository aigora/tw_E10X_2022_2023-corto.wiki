# **WIKI CORTOCIRCUITO**
###  ÍNDICE
---------------------------------------------------------------------------------------------------------------------------------------------------------

* Explicación del contenido del trabajo y sus objetivos iniciales.
* Funcionalidades implementadas, apoyándoos en imágenes de la salida por consola y una breve explicación de las mismas.
* Una breve guía de utilización de vuestro programa, es decir, un tutorial para que cualquier persona pueda utilizarlo.
* Explicación sobre las funciones implementadas, sus prototipos y el porqué de la organización que habéis elegido. 
* En caso de utilizar ficheros, una explicación de los ficheros utilizados, su formato ( orden en el que se guardan los datos, espaciado etc.), su utilidad, y cómo se realiza el acceso a los datos que contienen.

1. OBJETIVO DEL PROYECTO
---------------------------------------------------------------------------------------------------------------------------------------------------------


Crear un programa que nos ayude a comparar y complementar los datos obtenidos de la Red Eléctrica Española. Nos enfocaremos principalmente en los eventos ocurridos en los últimos años que han afectado a la producción de la energía, sus emisiones, y su coste correspondiente. Intentaremos proporcionar datos estadísticos que nos ayuden a enfocar nuestra tesis, en este caso separaremos los años 2019-2020 con la llegada del Covid-19, y 2021-2022 con la Guerra de Ucrania. Esperamos encontrar un punto de inflexión de la producción mencionada anteriormente en estos años críticos producido por estos acontecimientos. Tras finalizar el programa, hemos confirmado la hipótesis de nuestra tesis propuesta: hemos visto un claro descenso en la emisión de CO2 en el año del Covid-19 debido al estado de alarma. Por otra parte, hemos observado una subida sin precedentes del precio en MWh tras el estallido de la Guerra de Ucrania, llegando  casi al 200%. Los detalles d esta información aparecen en el contenido del trabajo.

2. CONTENIDO
-------------------------------------------------------------------------------------------------------------------------------------------------------
El programa comienza con un menu principal con 4 opciones a realizar en las cuales podemos encontrar: 

-Emisiones de CO2

  *2019-2020. Este año representa la transicion del Covid19, donde podremos observar una disminucion de la producción de las emisiones, esto se debió al cierre de las fábricas por el estado de alarma llevado a cabo como medida preventiva ante la Covid19 el 14 de marzo de 2020. En el programa podemos acceder a los máximos y mínimos de cada mes, donde se observar que los meses con menos emisión en los dos años es justo después del estado de alarma, mientras que la máxima emisión se sitúa en el año anterior.

   ![Image](https://github.com/aigora/tw_E10X_2022_2023-corto/blob/master/Image/comp%20covid)
  
  *2021-2022. Estos dos años representan una etapa estable del Covid19, donde presenciamos que en 2021, gracias a la reapertura de las fábricas, la mayor 
parte de las emisiones han vuelto a aumentar, hasta que llegamos a 2022 y presenciamos una estabilidad en la emision, que disminuye con respecto al año 
anterior, como se muestra en la siguiente imagen

  ![Image](https://github.com/aigora/tw_E10X_2022_2023-corto/blob/master/Image/20212022)

-Estructuras

  En este apartado podemos observar las estructuras de la generación con y sin emisiones de CO2 %, donde predominan las estructuras sin emisiones de CO2

  ![Image](https://github.com/aigora/tw_E10X_2022_2023-corto/blob/master/Image/Estructura)

4. FUNCIONES IMPLEMENTADAS DEL PROGRAMA
---------------------------------------------------------------------------------------------------------------------------------------------------------

*void minimo(data datos[], int cantidadenergias, nombre nombreenergia[]);
---------------------------------------------------------------------------------------------------------------------------------------------------------


*void mesmax(data datos[], int cantidadenergias, nombre nombreenergia[]);
---------------------------------------------------------------------------------------------------------------------------------------------------------
 Estas dos funciones nos permite calcular el minimo y el maximo de cada meses con su nombre correspondiente

*void promedioYporcentaje(data datos[], int cantidadenergias);
---------------------------------------------------------------------------------------------------------------------------------------------------------

 Calculo del promedio para posteriormente representar el porcentaje 

*void ranking(double suma[], int n, nombre nombreenergia[]);
---------------------------------------------------------------------------------------------------------------------------------------------------------

 Esta funcion reordena los datos y los clasifica del mayor al menor alterando tambien su nombre

*void diferencias(data datos[],int cantidadenergias,nombre nombreenergia[]);
---------------------------------------------------------------------------------------------------------------------------------------------------------

 Esta funcion se implementa para demostrar las variaciones que ha sufrido los años por los eventos

*void calcularPorcentaje(data datos[], int cantidadenergias,double suma2[],nombre nombreenergia[],float total);
---------------------------------------------------------------------------------------------------------------------------------------------------------

 Calculo de porcentaje de cada tipo de energia

*void analizarVariacion(float precios[], int numAnos);
---------------------------------------------------------------------------------------------------------------------------------------------------------

 Aqui analizamos mas a profundo los diferentes impactos que tuvieron en la energia en cuanto a coste

*void calcularPromedio(float precios[], int numAnos);
---------------------------------------------------------------------------------------------------------------------------------------------------------

 Calculamos el promedio de precios a lo largo de los años

*const char* obtmesano(int mes);
---------------------------------------------------------------------------------------------------------------------------------------------------------

 Guardamos en un puntero los valores de los meses y su año correspondiente para luego denominarlo junto con el numero del mes