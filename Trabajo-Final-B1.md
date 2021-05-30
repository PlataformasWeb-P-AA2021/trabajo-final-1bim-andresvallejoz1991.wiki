## Aquí se detalla la elaboración  del Trabajo Final del B1
El trabajo consiste en elaborar, ingresar y realizar consultas a una base datos partiendo con la información de un archivo.csv llamado 
Listado-Instituciones-Educativas que se encuentra en la carpeta data, del cual se identificaron 4 entidades que se encuentran en el archivo endidades.txt y sus respectivos atributos se encuentran en el archivo atributos.txt, estos serán una referencia para la generación de tablas en la base de datos.

Para ir comprobando la base debemos tener instalado el [SQLite(DB Browser)](https://sqlitebrowser.org/dl/) que nos permitirá abrir nuestra base datos.
### configuracion.py
Dentro de este archivo encontramos el modulo que nos permitirá crear la base de datos, aquí asignamos el nombre al archivo de la base..

### genera_tablas.py
En este archivo encontramos la creación de las entidades(Establecimiento, Parroquia, Cantón, Provincia) junto a las tablas las cuales contienen sus respectivos atributos, se realiza la normalización de las tablas.

Primero se asigna una llave primaria a cada tabla y posterior se asigna una llave foránea que permite relacionar las tablas, adicional se crean las relacionas para cada tabla, no se debe olvidar convertir los datos tipo objeto a String para que se puedan visualizar en las consultas.

El orden de relación es el siguiente:

-Un establecimiento tiene características propias.

-Un establecimiento pertenece a una parroquia.

-Una parroquia pertenece a un cantón.

-Un cantón pertenece a un provincia.

![](https://github.com/PlataformasWeb-P-AA2021/trabajo-final-1bim-andresvallejoz1991/blob/main/img/imagen1.png)  

### ingresa_provincias.py
Nota: Este el primer archivo a ejecutarse para el ingreso de datos ya que no posee llave foránea.

Dentro de este archivo se obtienen todos los datos únicos de las provincias, necesitamos datos únicos ya que la llave primaria por ley no puede tener datos repetidos, de esta manera una vez que obtengamos los datos únicos se ingresaran a la tabla de provincias y nos dará el siguiente resultado en SQLite DB Browser.

![](https://github.com/PlataformasWeb-P-AA2021/trabajo-final-1bim-andresvallejoz1991/blob/main/img/imagen2.png)
### ingresa_cantones.py
Realizamos los mismos pasos que en el archivo anterior, adicional necesitamos extraer los datos de código de provincia ya que esta es la llave foránea dentro de nuestra tabla cantón, para ello también realizaremos una comparación entre la llave foránea y los códigos de provincia para crear la relaciona entre ambas tablas.

![](https://github.com/PlataformasWeb-P-AA2021/trabajo-final-1bim-andresvallejoz1991/blob/main/img/imagen3.png)
### ingresa_parroquias.py
Realizamos los mismos pasos que en el archivo anterior, adicional necesitamos extraer los datos de código de cantón ya que esta es la llave foránea dentro de nuestra tabla parroquias, para ello también realizaremos una comparación entre la llave foránea y los códigos de canton para crear la relaciona entre ambas tablas.

![](https://github.com/PlataformasWeb-P-AA2021/trabajo-final-1bim-andresvallejoz1991/blob/main/img/imagen4.png)
### ingresa_establecimientos.py
Realizamos los mismos pasos que en el archivo anterior, adicional necesitamos extraer los datos de código de parroquia ya que esta es la llave foránea dentro de nuestra tabla establecimientos, para ello también realizaremos una comparación entre la llave foránea y los códigos de parroquia para crear la relaciona entre ambas tablas.

![](https://github.com/PlataformasWeb-P-AA2021/trabajo-final-1bim-andresvallejoz1991/blob/main/img/imagen5.png)

Una vez ejecutado este archivo ya podemos proceder a realizar las consultas.

### Consulta1.py 
Aquí se generan estas consultas:

-Todos los establecimientos de la provincia de Loja.

-Todos los establecimientos del cantón de Loja.

### Consulta2.py
Aquí se generan estas consultas:

- Las parroquias que tienen establecimientos únicamente en la jornada Nocturna

- Los cantones que tiene establecimientos como número de estudiantes tales como: 448, 450, 451, 454, 458, 459

### consulta3.py
Aquí se generan estas consultas:

- Los cantones que tiene establecimientos con 0 número de profesores.

- Los establecimientos que pertenecen a la parroquia Catacocha con estudiantes mayores o iguales a 21.

### consulta4.py
Aquí se generan estas consultas:

- Los establecimientos ordenados por número de estudiantes; que tengan más de 100 profesores.

- Los establecimientos ordenados por número de profesores; que tengan más de 100 profesores.

### consulta5.py
Aquí se generan estas consultas:

- Los establecimientos ordenados por nombre de parroquia que tengan más de 20 profesores y la cadena "Permanente" en tipo de educación.

- Todos los establecimientos ordenados por sostenimiento y tengan código de distrito 11D02.
