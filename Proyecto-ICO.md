# ICO Project
Centre: Institut Esteve Terradas i Illa (Cornellà de Llobregat)

Cicle: Desenvolupament d'aplicacions multiplataforma

Inici: 26 de febrero de 2020

Final: 25 de marzo de 2020


# Mòduls Professionals implicats
MP06 Accés a dades.

MP07. Desenvolupament d’interfícies.

MPDUAL. Programació multimèdia i dispositius mòbils.

MP09 Programació de serveis i processos.

# Descripció
Com millorar la comunicació hospital – pacient (diagnòstic, gestió de cites, consultes, proves o medicació) durant tot el procés de la malaltia pensant com a pacient i vetllant pel millor tractament possible.

## API 
1. Crear API conectada a Mongo Atlas con métodos para autenticar paciente (/paciente/auth), recoger medicación (paciente/medicacion/nombrepaciente) y consultas del paciente (paciente/consultas/nombrepaciente). (5 horas HECHO)
2. Publicar la API en Heroku (1 hora HECHO)


## BASE DE DATOS
1. Diagrama base de datos (1 hora ECHO).
2. Crear la base de datos y collections (2 horas HECHO).
3. Introducir datos de ejemplo (1 hora HECHO).

                          DIAGRAMA DB
![](http://imgfz.com/i/PQKfHnE.png)

## MÓVIL
1. Crear proyecto CORDOVA con MATERIALIZE (1 hora HECHO).
2. Interfaz login (2 horas HECHO).
3. Envía a la API usuario y contraseña, la API devuelve si es correcto o incorrecto. Si es correcto se loggea el usuario. Si no es correcto aparece un Toast diciendo “login incorrecto”. Si es el primer acceso la password se tendrá que cambiar obligatoriamente. (4 horas HECHO)
4. Menu footer (que funcione como un tabbed pane) con las pestañas: Home, Historial de consultas, Registro de medicación. (3 horas HECHO)
5. Historial de consultas: Un collapsible en el que aparezca desplegado las consultas pendientes que tiene el paciente y que pueda desplegar una segunda pestaña para ver las consultas que tenía en el pasado. Las consultas se muestran como listas (que cogen la información de la API) y se les puede hacer click. (3 horas)
6. Cuando se hace click en una consulta (en el historial de consultas) se despliega otra pantalla donde se muestran datos de la consulta y un mapa (integrado con Google Maps). (5 horas)
7. Registro de medicación: Una lista (que coge la información de la API) con una foto del medicamento, su nombre  y la hora a la que te lo tienes que tomar. (2 horas)
8. Home: Un label con mensaje “Hola nombrePaciente” y un cardView que recoja las noticias de la página del ICO y las muestre al paciente (5 horas)
9. El paciente puede hacer click sobre las noticias de la Home y se le abre una pantalla donde puede leerlas (3 horas).
10. Hacer guía inicial si es la primera vez que se inicia sesión. (5 horas)
11. Crear botón de configuración con las opciones Mostrar Guía, Cambiar Contraseña o Idioma. (1 hora)
12. Hace que funcionen los botones de configuración menos el de Idioma. (2 horas)
13. Poder elegir idioma entre Catalán y Español. (5 horas)
14. Crear página de pre carga de datos. (2 hora)
15. Cambiar todos los EndPoint por Variables de Entorno. (2 horas)

![](http://imgfz.com/i/yDqEJ56.jpeg)

## DESKTOP
1. Interfaz login (1 hora HECHO)
2. El login se conecta con la base de datos y autentica al doctor (1 hora HECHO).
3. Cuando el médico se loggea el programa carga los datos de pacientes de ese doctor consultando a la base de datos. (1 hora HECHO)
4. Crear MenuBar con opciones para manejar pacientes (añadir paciente, ver paciente) y logout (1 hora HECHO)
5. En Búsqueda: List de pacientes asignados a ese doctor con un buscador para buscar un paciente concreto. (2 horas)
6. En Home: Cuando haces click en un paciente te aparece su ficha a la derecha de la pantalla con un botón para editarlo. (1 hora)
7. En la pantalla de paciente se incluyen dos Table, una de medicación y la otra de consultas. Ambas recogen la información de la base de datos mongodb de cada paciente. (2 horas)
8. A la tabla de medicación hay asociado un ContextMenu que permite borrar un medicamento, modificarlo o agregar uno nuevo. Cuando se añade o modifica se abre una pestaña con los datos en blanco en caso de agregar o ya rellenados en caso de modificar. En esta pestaña es posible modificar los datos.  Al hacer cualquier cambio se actualiza la base de datos mongo. (3 horas)
9. A la tabla de consultas hay asociado un ContextMenu que permite borrar o modificar las consultas que todavía no se hayan realizado así como programar una nueva consulta.  Cuando se añade o modifica se abre una pestaña con los datos en blanco en caso de agregar o ya rellenados en caso de modificar. En esta pestaña es posible modificar los datos.  Al hacer cualquier cambio se actualiza la base de datos mongo. (3 horas)
10. También se puede agregar medicación o una consulta a través de un button. (1 hora)
11. Todos los datos de password e información sensible estarán encriptados. Al agregar un usuario su usuario y password por defecto serán su DNI con letra. (4 horas)
12. Toolbar en el lateral izquierdo. (1 hora)
13. Añadir botones en el toolbar para ir al dashboard, a la búsqueda de pacientes, a la interfaz de consultas y para cerrar sesión. (2 horas)
14. Añadir el nombre del doctor y un texto en el dashboard. (1 hora)
15. Añadir informes de sexo del paciente y edad al dashboard. (3 horas)
16. Añadir al dashboard el número de consultas que el médico tiene que atender ese día y el número de pacientes que tiene asignados. (2 horas)
17. Añadir un calendario al dashboard en que el médico pueda consultar las horas en las que tiene consultas. (3 horas)
18. Añadir tooltips al toolbar. (1 hora)

![](http://imgfz.com/i/HQ1NvO8.jpeg)

## Reloj
1. Aplicación para smartwatch que se empareje con el teléfono y reciba alertas a la hora de tomar la medicación. (15 horas).
3. Asistente de voz en el smartwatch que permita interactuar para consultar información sobre la medicación y sobre las consultas. (25 horas).
