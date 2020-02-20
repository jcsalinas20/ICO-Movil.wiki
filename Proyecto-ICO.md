# ICO Project
Centre: Institut Esteve Terradas i Illa (Cornellà de Llobregat)`<br>`
Cicle: Desenvolupament d'aplicacions multiplataforma
Inici: 26 de febrero de 2020
Final: 25 de marzo de 2020

# Mòduls Professionals implicats
MP06 Accés a dades
MP07. Desenvolupament d’interfícies.
MPDUAL. Programació multimèdia i dispositius mòbils.
MP09 Programació de serveis i processos.

# Descripció
Com millorar la comunicació hospital – pacient (diagnòstic, gestió de cites, consultes, proves o medicació) durant tot el procés de la malaltia pensant com a pacient i vetllant pel millor tractament possible.

## API 
Crear API conectada a Mongo Atlas con métodos para autenticar paciente (/paciente/auth), recoger medicación (paciente/medicacion/nombrepaciente) y consultas del paciente (paciente/consultas/nombrepaciente). (5 horas) 
Publicar la API en Heroku (1 hora)


## BASE DE DATOS
Diagrama base de datos (1 hora).
Crear la base de datos y collections (2 horas).
Introducir datos de ejemplo (1 hora).

## MÓVIL
Crear proyecto CORDOVA con MATERIALIZE (1 hora).
Interfaz login (2 horas).
Envía a la API usuario y contraseña, la API devuelve si es correcto o incorrecto. Si es correcto se loggea el usuario. Si no es correcto aparece un Toast diciendo “login incorrecto”. Si es el primer acceso la password se tendrá que cambiar obligatoriamente. (4 horas)
Menu footer (que funcione como un tabbed pane) con las pestañas: Home, Historial de consultas, Registro de medicación. (2 horas)
Historial de consultas: Un collapsible en el que aparezca desplegado las consultas pendientes que tiene el paciente y que pueda desplegar una segunda pestaña para ver las consultas que tenía en el pasado. Las consultas se muestran como listas (que cogen la información de la API) y se les puede hacer click. (3 horas)
Cuando se hace click en una consulta (en el historial de consultas) se despliega otra pantalla donde se muestran datos de la consulta y un mapa (integrado con Google Maps). (5 horas)
Registro de medicación: Una lista (que coge la información de la API) con una foto del medicamento, su nombre  y la hora a la que te lo tienes que tomar. (2 horas)
Home: Un label con mensaje “Hola nombrePaciente” y un cardView que recoja las noticias de la página del ICO y las muestre al paciente (5 horas)
El paciente puede hacer click sobre las noticias de la Home y se le abre una pantalla donde puede leerlas (3 horas)

## DESKTOP
Interfaz login (1 hora)
El login se conecta con la base de datos y autentica al doctor (1 hora).

Cuando el médico se loggea el programa carga los datos de pacientes de ese doctor consultando a la base de datos. (1 hora)
Crear MenuBar con opciones para manejar pacientes (añadir paciente, ver paciente) y logout (1 hora)
En Home: List de pacientes asignados a ese doctor con un buscador para buscar un paciente concreto. (2 horas)
En Home: Cuando haces click en un paciente te aparece su ficha a la derecha de la pantalla con un botón para editarlo. (1 hora)
En la pantalla de paciente se incluyen dos Table, una de medicación y la otra de consultas. Ambas recogen la información de la base de datos mongodb de cada paciente. (2 horas)
A la tabla de medicación hay asociado un ContextMenu que permite borrar un medicamento, modificarlo o agregar uno nuevo. Cuando se añade o modifica se abre una pestaña con los datos en blanco en caso de agregar o ya rellenados en caso de modificar. En esta pestaña es posible modificar los datos.  Al hacer cualquier cambio se actualiza la base de datos mongo. (3 horas)
A la tabla de consultas hay asociado un ContextMenu que permite borrar o modificar las consultas que todavía no se hayan realizado así como programar una nueva consulta.  Cuando se añade o modifica se abre una pestaña con los datos en blanco en caso de agregar o ya rellenados en caso de modificar. En esta pestaña es posible modificar los datos.  Al hacer cualquier cambio se actualiza la base de datos mongo. (3 horas)
 También se puede agregar medicación o una consulta a través de un button. (1 hora)
 Todos los datos de password e información sensible estarán encriptados. Al agregar un usuario su usuario y password por defecto serán su DNI con letra. (4 horas)

## Reloj
Aplicación para smartwatch que se empareje con el teléfono y reciba alertas a la hora de tomar la medicación. (15 horas).
Asistente de voz en el smartwatch que permita interactuar para consultar información sobre la medicación y sobre las consultas. (25 horas).
