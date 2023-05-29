# **WIKI CORTOCIRCUITO**
###  ÍNDICE
---------------------------------------------------------------------------------------------------------------------------------------------------------

* Explicación del contenido del trabajo y sus objetivos iniciales.
* Funcionalidades implementadas, apoyándoos en imágenes de la salida por consola y una breve explicación de las mismas.
* Una breve guía de utilización de vuestro programa, es decir, un tutorial para que cualquier persona pueda utilizarlo.
* Explicación sobre las funciones implementadas, sus prototipos y el porqué de la organización que habéis elegido. 
* En caso de utilizar ficheros, una explicación de los ficheros utilizados, su formato ( orden en el que se guardan los datos, espaciado etc.), su utilidad, y cómo se realiza el acceso a los datos que contienen.

##1. OBJETIVO DEL PROYECTO
---------------------------------------------------------------------------------------------------------------------------------------------------------


*Crear un programa que nos ayude a comparar y complementar los datos obtenidos de la Red Eléctrica Española. Nos enfocaremos principalmente en los eventos ocurridos en los últimos años que han afectado a la producción de la energía, sus emisiones, y su coste correspondiente. Intentaremos proporcionar datos estadísticos que nos ayuden a enfocar nuestra tesis, en este caso separaremos los años 2019-2020 con la llegada del Covid-19, y 2021-2022 con la Guerra de Ucrania. Esperamos encontrar un punto de inflexión de la producción mencionada anteriormente en estos años críticos producido por estos acontecimientos. Tras finalizar el programa, hemos confirmado la hipótesis de nuestra tesis propuesta: hemos visto un claro descenso en la emisión de CO2 en el año del Covid-19 debido al estado de alarma. Por otra parte, hemos observado una subida sin precedentes del precio en MWh tras el estallido de la Guerra de Ucrania, llegando  casi al 200%. Los detalles d esta información aparecen en el contenido del trabajo.

##2. FUNCIONES IMPLEMENTADAS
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



##2. CONTENIDO
El trabajo se estructura en torno a un menú principal que permite elegir que funcionalidad desea utilizar.
Éste menú lo hemos hecho usando un switch case:

 
    
    int accion;
    printf("Presione 1 si desea ver la comparacion entre la energia prevista y la necesitada.\n");
    printf("Presione 2 si desea ver la clasificacion de las energias.\n");
    printf("Presione 3 si desea ver la energia renovable producida cada año.\n");
    printf("Presione 4 si desea ver la energia no renovable producida cada año.\n");

    scanf("%i",&accion);

    while(accion != 1 && accion != 2 && accion != 3 && accion != 4)
    {
        printf("Por favor, seleccione una opcion valida\n");
        scanf("%i",&accion);
    }


    switch(accion)
    {
    case 1:
        printf("Funciona el 1");
        //Código acción 1.
        break;
    case 2:
        printf("Funciona el 2");
        //Código acción 2.
        break;
    case 3:
        printf("Funciona el 3");
        //Código acción 3.
        break;
    case 4:
        printf("Funciona el 4");
        //Código acción 4.
        break;
    }

En el case 3 accedemos a la visualización de la producción de energía renovable.
Dentro de este case hay alojado otro switch case que te permite elegir si quieres ver la energía renovable producida en el 2021, en el 2022 o elegir que mes quieres ver.

![Imagen2](https://github.com/aigora/tw_E10X_2022_2023-corto/assets/99480963/332881a2-9986-46b4-aeb7-15c9bdf780b3)

La primera opción consiste en ver la producción de energía renovable en GWh del año 2021.
La segunda opción es ver la producción de energía renovable en GWh del año 2022.
En la tercera opción puedes elegir que mes quieres consultar:
 
![Imagen4](https://github.com/aigora/tw_E10X_2022_2023-corto/assets/99480963/7d434f41-1798-4b9f-b5de-606f293c036b)
