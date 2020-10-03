# 1. Contexto
**1. Tiempo y Presupuesto**

Se cuenta con un tiempo total de 1 Sprints de 1 semana para cubrir pruebas automatizadas de acuerdo con los requerimientos:
* Suite de pruebas para aplicación web Todoist
* Suite de pruebas para la aplicación movil RedReader.

El equipo encargado de el proceso de pruebas esta confirmado por 2 ingenieros con una dedicación semanal de 8 horas cada uno.

**2. Cobertura**

* Se espera lograr una cobertura de flujos principales de la aplicación web capaz de hacer validaciones necesarias para una regresión. Las funcionalidades Premium no están incluidas en el alcance de esta estrategia.
* Para la aplicación movil se busca lograr la cobertura necesaria para detectar 10 bugs inyectados.

**3. Contexto de uso**

* **Todoist**: es una aplicación web que permite gestionar proyectos con sus respectivas tareas. El usuario tiene la posibilidad de crear proyectos y asociarle tareas (que a su vez pueden incluir sub-tarteas) agregandoles detalles para hacerles seguimiento, tales como fecha para la ejecución de la tarea, prioridad, comentarios, entre otros. El usuario puede ir cerrando subtareas y tareas cumplidas y también puede cerrar un proyecto o archivarlo.

* **RedReader**: es un cliente de reddit que permite buscar contenido publicado en internet, clasificado por categorías y permite ver estas publicaciones y filtrarlas según su popularidad. Para cada publicación se puede ver los comentarios que están haciendo diferentes usuarios y de la mismo forma comentar.

# 2. Objetivos
* Diseñar e implementer una suite de pruebas para Todoist que puedan ser usadas en una regresión, de tal forma que sea posible detectar si se mantiene la calidad de la app después de que se apliquen cambios.
* Diseñar e implementer una suite de pruebas para RedReader de tal manera que pueda detectar los defectos inyectados en la ultima versión de la aplicación.

# 3. Funcionalidades a Probar
Para conocer las principales a probar por favor ver el listado para cada una de las aplicaciones en el siguiente link:
* **Todoist:**
1. Registro, Login y Logout
2. CRUD de tareas y sub-tareas
3. CRUD de Proyectos
4. Manejo de tareas desde los proyectos

* **RedReader:**
1. Login
2. Pagina principal
3. Todos los Subreddits
4. Menu de temas
5. Menus de cuentas
6. Ver detalle de publicaciones
7. Novedades
8. Cambio de tema 
9. settings

# 4. Niveles
Dado el alcance del curso y el tiempo para implementar las pruebas para cada aplicación el nivel en el que nos enfocaremos será el más alto de la pirámide de automatización, es decir pruebas de sistema tipo E2E sobre la UI de cada aplicación bajo pruebas. 

# 5. Técnicas
Vamos a implementar pruebas automáticas de dichos flujos de E2E, para lo cual debemos soportar pruebas para aplicaciones web y móviles. 
 
# 6. Infraestructura
Las pruebas serán ejecutadas usando una máquina local MacBook Pro, procesador Intel core i7, ram de 16 GB y sistema operativo macOS Catalina.

Para las pruebas Todoist, se hará uso de los browsers chrome. Para las pruebas de RedReader, se hará usando un emulador de Android Studio.

# 7. Herramientas para implementación y ejecución de pruebas
## Pruebas de aplicación web
* **Javascript**: lenguaje de programación para implementar las llaves.

* **Cypress**: cypress será usado como framework para implementar pruebas de UI, usando como lenguaje javascript. Se hará uso de los comandos personalizados que pueden crearse con cypress para que estos puedan ser llamados desde las pruebas. Se creara un archivo .command.js cada uno de los módulos principales a probar: login, task y project, con el fin de implementar en cada uno los pasos o funciones necesarias para cada uno de los flujos.

* **Mochawasome**: dependencia que permite la generación de reportes json y/o html con los resultados de la ejecución

## Pruebas de aplicación movil(debido a limitaciones de sistema cada desarrollador utilizara un lenguaje diferente para hacer las pruebas y al final las pruebas se correrán en el mismo equipo )
* **Java**: como lenguaje de programación.

* **Appium**: será usado como el framework para implementar las pruebas y poder interactuar con la aplicación.

* **TestNG**: framework usado para ejecutar las pruebas y hacer uso de sus hooks para preparar el ambiente de pruebas.

* **Android Studio**: para correr el emulador del dispositivo usado para correr las pruebas.

* **Python**: como lenguaje de programación.

