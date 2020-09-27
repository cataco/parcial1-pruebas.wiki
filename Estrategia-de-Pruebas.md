# 1. Contexto
**1. Tiempo y Presupuesto**

Se cuenta con un tiempo total de 1 Sprints de 1 semana para cubrir pruebas automatizadas de acuerdo con los requerimientos:
* Suite de pruebas para aplicación web Todoist
* Suite de pruebas para la aplicación movil RedReader.

El equipo encargado de el proceso de pruebas esta confirmado por 1 ingenieros con una dedicación semanal de 8 horas.

**2. Cobertura**

* Se espera lograr una cobertura de flujos principales de la aplicación web capaz de hacer validaciones necesarias para una regresión. 
* Para la aplicación movil se busca lograr la cobertura necesaria para detectar 10 bugs inyectados.

**3. Contexto de uso**

* Todoist: 
* RedReader: 

# 2. Objetivos
* Diseñar e implemetar una suite de pruebas 

# 3. Funcionalidades a Probar
Para conocer las principales a probar por favor ver el listado para cada una de las aplicaciones en el siguiente link:
* **Habitica:**
1. Registro, Login y Logout
2. CRUD de cada tipo de tarea (Habito, Tarea Diaria, Pendientes y Recompensas)
3. CRUD de Party
4. Flujo principal de Retos Publicos
5. Flujo basico de Compras
6. Flujo basico de Guilds

* **Ghost:**
1. Crear y elimanar paginas
2. Crear y eliminar posts
3. Crear etiquetas
4. Invitar Stuff
5. Exportar proyecto desde el laboratorio

* **Random Testing:**

Esta funcionalidad de nuestra herramienta permite que se ejecuten pasos de forma aleatoria (tales como click en un link o boton, escribir en un input o seleccionar un elemento de una lista) para aplicaciones web.

# 4. Niveles
Dado el alcance del curso y el tiempo para implementar las pruebas para cada aplicación el nivel en el que nos enfocaremos será el más alto de la pirámide de automatización, es decir pruebas de integración tipo E2E sobre la UI de cada aplicación bajo pruebas. No está en el alcance de este curso mantener o ejecutar pruebas de unidad, componentes, integración, ni API.

También incluiremos pruebas de aceptación gracias al uso de BDD para escribir especificaciones a probar para diferente funcionalidades.

# 5. Técnicas
Vamos a implementar pruebas automáticas de dichos flujos de E2E, para lo cual debemos soportar pruebas para aplicaciones web y móviles. Por lo tanto estamos planteando una arquitectura de una aplicación capaz de soportar la implementación, ejecución y reportes. 

Nuestra aplicación de ejecución de pruebas en su version inicial soportar Cypress para ejecutar pruebas sobre aplicación web, pero en el futuro se extenderá para incluir otros frameworks como Puppeteer.

Otras técnicas que usaremos a nivel de UI para aplicaciones web es random testing, con el objetivo de poder identificar si la aplicación puede llegar a fallar tras cierta secuencia de eventos aleatorios y la ejecución de pruebas funcionales sobre la UI para scripts escritos usando BDT.
 
# 6. Arquitectura de Aplicación de Ejecución de Pruebas

## Funcionalidades Soportadas para Sprint 2
* Ejecutar pruebas E2E para aplicaciones web haciendo uso de Cypress, recibiendo el script con la implementación de las pruebas. 
* Almacenar resultados de cada ejecución y permitir consultar el historial de ejecuciones y reportes.
* Ejecutar pruebas random para aplicaciones web.
* Ejecutar scripts de Gherkin, recibiendo el .feature y los steps definition de la funcionalidad a probar.

## Modelo de Componentes

A continuación se presenta el diagrama de componentes de nuestra aplicación web que tiene como objetivo soportar las funcionalidades anteriormente planteadas. Pensamos exponer servicios REST implementados con Python y Django para soportar las diferentes opciones prestadas por la aplicación. Los componentes con esta implementación son:
* Servicio de ejecución de pruebas: expone los servicios necesarios para iniciar una ejecución para una aplicación. 
* Servicio de Almacenamiento de reportes: expone un servicio para almacenar el resultado y reporte de cada ejecución. 
Por otro lado, contamos con 3 componentes principales para llevar a cabo la ejecución de los scripts recibidos. 
* Ejecutor Puppeteer: este es un componente que será desplegado como un worker y que a su vez contiene un componente llamado Puppeteer Project, el cual contiene la lógica y configuración necesaria para poder hacer la ejecución del script.
* Ejecutor Cypress: este es un componente que será desplegado como un worker y que a su vez contiene un componente llamado Cypress Project, el cual contiene la lógica y configuración necesaria para poder hacer la ejecución del script.
* Ejecutor Appium: este es un componente que será desplegado como un worker y que a su vez contiene un componente llamado Appium Project, el cual contiene la lógica y configuración necesaria para poder hacer la ejecución del script. Este componente hace uso de otro componente llamado Emulador de dispositivos, el cual aún está por definir con más detalle.
Vemos que cada uno de estos ejecutores también tiene un componente llamado Runner, el cual se encarga de escuchar una cola en donde se ponen los mensajes con los datos para la ejecución de un script de pruebas, también se encarga de publicar un mensaje en la cola cada vez que se termina la ejecución.

![](https://github.com/cataco/automation2020/blob/master/Habitica%20Web%20App%20Navigation-Componentes.png)

## Modelo de Despliegue
A continuación se presenta el diagrama de despliegue de la aplicación, el cual está basado en servicios cloud, y en componentes de docker alojados en distintas máquinas para lograr una mejor optimización de recursos.

En la primera instancia se tiene la aplicación Django la cual se encarga de exponer los servicios al usuario para realizar las pruebas. En esa misma instancia también está la base de datos sql en donde se guardarán los registros de cada una de las pruebas realizadas por los usuarios. 

Luego se encuentran los servicios cloud donde se tiene nfs para almacenar los archivos de  ejecución de pruebas, un servicio de colas para gestionar las peticiones del back y una granja de dispositivos para realizar pruebas móviles.

En la última instancia se tienen los ejecutores, que son componentes de docker encargados de leer los mensajes de la cola y ejecutar las pruebas que correspondan.

![](https://github.com/cataco/automation2020/blob/master/ghost/Habitica%20Web%20App%20Navigation-Despliegue%20(1).png)
