## Aquí se detalla la elaboración  del Trabajo Final del B1
El trabajo consiste en elaborar, ingresar y realizar consultas a una base datos partiendo con la información de un archivo.csv llamado 
Listado-Instituciones-Educativas que se encuentra en la carpeta data, del cual se identificaron 4 entidades que se encuentran en el archivo endidades.txt y sus respectivos atributos se encuentran en el archivo atributos.txt, estos serán una referencia para la generación de tablas en la base de datos.
### configuracion.py
Dentro de este archivo encontramos el modulo que nos permitirá crear la base de datos, aquí asignamos el nombre al archivo de la base.
### genera_tablas.py
En este archivo encontramos la creación de las entidades(Establecimiento, Parroquia, Cantón, Provincia) junto a las tablas las cuales contienen sus respectivos atributos, se realiza la normalización de las tablas.

Primero se asigna una llave primaria a cada tabla y posterior se asigna una llave foránea que permite relacionar las tablas, adicional se crean las relacionas para cada tabla, no se debe olvidar convertir los datos tipo objeto a String para que se puedan visualizar en las consultas.

El orden de relación es el siguiente  