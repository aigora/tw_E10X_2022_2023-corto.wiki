# **WIKI CORTOCIRCUITO**
###  ÍNDICE
* Explicación del contenido del trabajo y sus objetivos iniciales.
* Funcionalidades implementadas, apoyándoos en imágenes de la salida por consola y una breve explicación de las mismas.
* Una breve guía de utilización de vuestro programa, es decir, un tutorial para que cualquier persona pueda utilizarlo.
* Explicación sobre las funciones implementadas, sus prototipos y el porqué de la organización que habéis elegido. Se podrán poner de manera ilustrativa comentarios del código (Cómo insertarlos lo veremos más adelante).
* En caso de utilizar ficheros, una explicación de los ficheros utilizados, su formato ( orden en el que se guardan los datos, espaciado etc.), su utilidad, y cómo se realiza el acceso a los datos que contienen.
* Todo lo que se os ocurra para poder exponer vuestro trabajo lo mejor posible (Ejemplo: Vídeo de una traza de ejecución)

## 1. OBJETIVOS PRINCIPALES
* Implementar un menú intuitivo que permita a cualquier usuario elegir la tarea que quiera
realizar.
* Utilizar vectores de estructuras para organizar y almacenar los datos del fichero.
* Utilizar ficheros .csv, tanto para leer como para escribir los datos de la Red Eléctrica Española. 
* Utilizar funciones que nos permitan ejecutar diferentes funcionalidades.

## 2. CONTENIDO Y FUNCIONALIDADES IMPLEMENTADAS 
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
