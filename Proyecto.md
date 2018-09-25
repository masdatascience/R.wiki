![](https://raw.githubusercontent.com/masdatascience/R/master/Imagenes/0_Pelicula.jpg)

# Proyecto MoneyBall 
## Comencemos... por el inicio : Reglas de béisbol 
No necesita saber mucho sobre béisbol para completar este ejercicio. Si no está familiarizado con el béisbol, ¡vea este útil video explicativo! Presionando [Aquí](https://github.com/masdatascience/R/raw/master/Videos/intro_baseball.mp4)

### Antecedentes
_Fuente: Wikipedia_

### El equipo Oakland - 2002  

La temporada 2002 de Oakland Athletics fue la 35ª del equipo en Oakland, California. También fue la temporada número 102 en la historia de la franquicia. Los Atléticos terminaron primero en el Oeste de la Liga Americana con un récord de 103-59.

La campaña de Atletismo 2002 se encuentra entre las más famosas en la historia de la franquicia. Después de la temporada 2001, Oakland vio la salida de tres jugadores clave (los niños perdidos). Billy Beane, el gerente general del equipo, respondió con una serie de fichajes de agentes libres bajo el radar. El atletismo de nueva imagen, a pesar de una falta comparativa de poder estelar, sorprendió al mundo del béisbol superando el récord de temporada regular del equipo de 2001. El equipo es más famoso, sin embargo, por ganar 20 juegos consecutivos entre el 13 de agosto y el 4 de septiembre de 2002. [1] La temporada de los Atléticos fue el tema del libro de Michael Lewis 2003: El arte de ganar un juego injusto (ya que Lewis tuvo la oportunidad de seguir al equipo durante toda la temporada)

Este proyecto se basa en el libro escrito por Michael Lewis (más tarde se convirtió en una película).

## Moneyball Book 
La premisa central del libro Moneyball es que la sabiduría colectiva de los conocedores del béisbol (incluidos jugadores, gerentes, entrenadores, scouts y la oficina principal) durante el siglo pasado es subjetiva y a menudo defectuosa. Las estadísticas como las bases robadas, las carreras impulsadas y el promedio de bateo, generalmente utilizadas para medir jugadores, son reliquias de una vista del juego del siglo XIX y las estadísticas disponibles en ese momento. El libro argumenta que la oficina que los Oakland aprovechó los indicadores más analíticos del rendimiento de los jugadores para alinear a un equipo que podría competir mejor contra competidores más ricos en las Grandes Ligas de Béisbol (MLB).

Un análisis estadístico riguroso demostró que el porcentaje de base y el porcentaje de slugging son mejores indicadores de éxito ofensivo, y los A se convencieron de que estas cualidades eran más baratas de obtener en el mercado abierto que otras cualidades históricamente valoradas, como la velocidad y el contacto. Estas observaciones a menudo chocaban con la sabiduría convencional del béisbol y las creencias de muchos cazatalentos y ejecutivos de béisbol.

Al volver a evaluar las estrategias que producen triunfos en el campo, los Athletics 2002, con aproximadamente 44 millones de dólares en salario, fueron competitivos con equipos de mercado más grandes como los Yankees de Nueva York, que gastaron más de 125 millones de dólares en nómina esa misma temporada .

![](https://raw.githubusercontent.com/masdatascience/R/master/Imagenes/1_salary.png)

Debido a los menores ingresos del equipo, Oakland se ve obligado a encontrar jugadores infravalorados por el mercado, y su sistema para encontrar valor en jugadores infravalorados ha demostrado su valía hasta el momento. Este enfoque llevó a los Athletics a los playoffs en 2002 y 2003.

En este proyecto, trabajaremos con algunos datos y con el objetivo de tratar de encontrar jugadores de reemplazo para los que se perdieron al comienzo de la temporada baja. Durante la temporada baja 2001-02, el equipo perdió tres agentes libres clave en un mercado más grande. equipos: 2000 MVP de la Liga Americana Jason Giambi a los Yankees de Nueva York, el jardinero Johnny Damon a los Medias Rojas de Boston, y el cerrador Jason Isringhausen a los Cardenales de San Luis.

El objetivo principal de este proyecto es que te sientas cómodo trabajando con R en datos reales para tratar de obtener información ACCIONABLE 🥇 .

## ¡Empecemos!  
**¡Sigue los pasos descritos en negrita a continuación con tus nuevas habilidades de R y ayuda a los Oakland a reclutar jugadores infravalorados!**

## Datos 
Utilizaremos datos del sitio web de Sean Lahaman, una fuente muy útil para las estadísticas de béisbol.  
Accede aqui y descarga este dataset [#5](https://github.com/masdatascience/R/raw/master/5_proyecto.csv) y este dataset [#6](https://github.com/masdatascience/R/raw/master/6_proyecto.csv)

## Pasos a desarrollar

### Parte 1 - Cargue y gestión inicial de datos

***

**1.Cargue el archivo a un data frame**
Cargue el archivo 5_proyecto.csv a un data frame (read.csv)

**2.Use head o tail para visualizar los datos cargados**

**3.Use str () para verificar la estructura.**
¡Preste mucha atención a cómo las columnas obtienen una '$' frente a ellas! 
¡Necesitarás saber esto para llamar a esas columnas!

**4.Visualice las primeras cinco filas de la columna AB (At Bats)**

**5.Visualice las primeras cinco filas de la columna dobles (X2B)**

**Nota rapida:** Si tiene inconvenientes en acceder a las columnas que comienzan con número, utilice __dataframe[,'2B',with=FALSE]__ o acceda a este enlace [Aquí](https://stackoverflow.com/questions/15637132/how-to-reference-column-names-that-start-with-a-number-in-data-table)


### Parte 2 - Ingeniería 

***

¡Necesitamos agregar tres estadísticas más que se usaron en Moneyball! Estos son:

* [Promedio de bateo](https://en.wikipedia.org/wiki/Batting_average) 
* [Porcentaje base](http://en.wikipedia.org/wiki/On-base_percentage) 
* [Porcentaje de Slugging](http://en.wikipedia.org/wiki/Slugging_percentage) 

Haga clic en los enlaces provistos y busque en la página de wikipedia la fórmula para crear la nueva estadística. Por ejemplo, para Batting Average, necesitarás desplazarte hacia abajo hasta que veas: 
_AVG = H / AB_
 
Lo que significa que el promedio de bateo es igual a H (éxitos) dividido por AB (en la base). 
Así que haremos lo siguiente para crear una nueva columna llamada BA y agregarla a nuestro marco de datos:

**1. Agregar nueva columna: __bateo $ BA <- bateo $ H / bateo $ AB__**

**2.verifique las últimas 5 entradas de la columna BA de su marco de datos**

¡Ahora haz lo mismo para algunas columnas nuevas! En Porcentaje Base (OBP) y Porcentaje de Slugging (SLG). 
Sugerencia: para SLG, necesita 1B (Singles), esto no está en su marco de datos. Sin embargo, puede calcularlo restando dobles, triples y jonrones de hits totales (H): 1B = H-2B-3B-HR

**3. Crear columna OBP**

**4. Crear una columna SLG**

**5. Crear porcentaje en base con la siguiente formula (H + BB + HBP)/(AB + BB + HBP + SF)**

**6.Verifique la estructura de su marco de datos usando str ()**

### Paso 3- Integrando datos salariales con datos de bateo 

***

Sabemos que no solo queremos los mejores jugadores, queremos los jugadores más infravalorados , ¡lo que significa que también necesitaremos saber la información salarial actual! Tenemos información salarial en el archivo csv '6_proyecto.csv'.

¡Complete los siguientes pasos para fusionar los datos salariales con las estadísticas del jugador!

**1.Cargue el archivo Salaries.csv en un dataframe utilizando 6_proyecto.csv**


Use la funcion de resumen __summary(dataframe )__ para obtener un resumen del marco de datos de bateo y observe el año mínimo en la columna yearID. 

**2. Resumen del data frame**

¡Nuestros datos de bateo datan de 1871! Nuestros datos salariales comienzan en 1985, lo que significa que tenemos que eliminar los datos de bateo que ocurrieron antes de 1985.

**3.Filtre el dataset para que tenga solo datos de 1985 en adelante , visualice el resumen del resultado** 

¡Ahora es el momento de fusionar los datos de bateo con los datos salariales! Como tenemos jugadores que juegan varios años, tendremos repeticiones de ID de jugador por varios años, lo que significa que queremos unirnos tanto en jugadores como en años.

**Recuerde**: La función inner_join() permite combinar dataframe mendiante valores comunes/claves , en este caso son c ('playerID', 'yearID')
**4. Combinar los data frame por playerID y 'yearID

**5. Utilice el resumen para verificar los datos**

### Paso 4- Analizando los jugadores perdidos 

Como se mencionó anteriormente, los Atletics de Oakland perdieron 3 jugadores clave durante la temporada baja. Queremos obtener sus estadísticas para ver lo que tenemos que reemplazar. Los jugadores perdidos fueron: el primera base 2000 MVP de la Liga Americana Jason Giambi (giambja01) ante los Yankees de Nueva York, el jardinero Johnny Damon (damonjo01) ante los Medias Rojas de Boston y el infielder Rainer Gustavo "Ray" Olmedo ('saenzol01').

**Recuerde**: La función subset() permite obtener la información de estos 3 jugadores a analizar o Filter() directamente. 
__¡Trate de descubrir cómo usar %in% para evitar un montón de declaraciones!__

**1. Obtenga la información de los 3 jugadores y asignelo a un nuevo data frame**

**2. Visualice el resultado del nuevo data frame**

Como estos jugadores se perdieron después del 2001 en la temporada baja, solo nos preocuparemos por los datos del 2001. 

**3. Filtre o utilice el subconjunto para tomar las filas donde yearID fue 2001**

**4. Seleccione solo las siguientes columnas: playerID, H, X2B, X3B, HR, OBP, SLG, BA, AB**

### Reemplazo de jugadores 

¡Ahora tenemos toda la información que necesitamos! Aquí está su última tarea: encontrar jugadores de reemplazo para los tres jugadores clave que perdimos. Sin embargo, tienes tres restricciones:

* El salario total combinado de los tres jugadores no puede exceder los 15 millones de dólares.
* Su número combinado de At Bats (AB) debe ser igual o mayor que el de los jugadores perdidos.
* Su promedio OBP tenía que ser igual o mayor que la media OBP de los jugadores perdidos
¡Usa el cuadro de datos combo que creaste anteriormente como fuente de información! Recuerde usar el subconjunto 2001 de ese marco de datos. Se han perdido diferentes formas de hacerlo, ¡así que sé creativo! Debería ser relativamente simple encontrar 3 jugadores que satisfagan los requisitos, ¡tenga en cuenta que hay muchas combinaciones correctas disponibles!


# ¡Gran trabajo!  
## Felicidades por tu primer proyecto! 