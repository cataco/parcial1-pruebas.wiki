# Introducción
En este documento se presenta el reporte final para describir el proceso y resultado de la implementación de pruebas automáticas nivel de sistema para la aplicación web Todoist ya la aplicación movil RedReader.

Este parcial es presentado por Carlos Daza y Catalina Córdoba.

# Estrategia de Pruebas
El primer paso para dar solución a los puntos planteados, fué diseñar una estrategia de Pruebas para atacar las necesidad puntuales de pruebas de cada aplicación. Puede ver la estrategia en este [Link](https://github.com/cataco/parcial1-pruebas/wiki/Estrategia-de-Pruebas).

# Reportes
## Todoist
En este [Link](https://github.com/cataco/parcial1-pruebas/tree/master/cypress) puede encontrar el código fuente de estas pruebas. Como resultado de la ejecución de pruebas de la ejecución de la suite de pruebas obtuvimos este [reporte](https://github.com/cataco/parcial1-pruebas/tree/master/cypress/results):

![](https://github.com/cataco/parcial1-pruebas/blob/master/resultados%20cypress.png)

## Redreader
En este [Link](https://github.com/cataco/parcial1-pruebas/tree/master/appiumframework/src/test/java/com/redreader) puede encontrar el código fuente de las pruebas implementadas con Java. Como resultado de la ejecución de pruebas de la ejecución de la suite de pruebas obtuvimos estos reportes:

**1. Reporte de pruebas implementadas con Java**

### Redreader original:
[Reporte HTML](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/Test%20Results%20-%20RedReaderTests.html) generado con TestNG.

Screenshot de la ejecución:

![](https://github.com/cataco/parcial1-pruebas/blob/master/resultados%20java.png)

### Redreader modificada:
[Reporte](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/Test%20Results%20Bugs%20-%20RedReaderTests.html) generado con TestNG.

Screenshot de la ejecución:

![](https://github.com/cataco/parcial1-pruebas/blob/master/redreader%20modificada.png)
**2. Reporte de pruebas implementadas con Python**
En este [Link](https://github.com/cataco/parcial1-pruebas/tree/master/appiumframework/src/main/test/python) puede encontrar el código fuente de las pruebas implementadas con python al igual que una guia para poder correr las pruebas y generar los reportes. Los test de python se generaron utilizando pytest-html, a su vez se grabo cada test para mostrar el flujo que se corrio. Para mas informacion acceder a los siguientes links:
[Reporte app Limpia](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/reports/report_clean.html).
[Reporte app modificada](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/reports/report_modified.html).
[videos de pruebas realizadas](https://github.com/cataco/parcial1-pruebas/tree/master/appiumframework/src/main/test/python/recording).

# Defectos Encontrados
Los defectos encontrados para la aplicación Redreader son los siguientes:

**1. La opción del menu "Accounts" no despliega ninguna modal.**

Resultado esperado: La opción del menu "Accounts" debe mostrar la modal con las cuentas asociadas.

Test Automático asociado: _validateAccountsModalIsDisplayed_

**2. La opción del menu "Themes" despliega la modal de cuentas.**

Resultado esperado: La opción del menu "Themes" debe mostrar la modal con los diferentes temas disponibles.

Test Automático asociado: _validateThemesModalIsDisplayed_

**3. El botón de Front Page redirige a la sección de All Subreddits.**

Resultado esperado: El botón de Front Page redirige a la sección de Front Page.

Test Automático asociado: _validateFrontPageNavigation_

**4. El botón de All Subreddits redirige a la sección de Front Page.**

Resultado esperado: El botón de All Subreddits redirige a la sección de All Subreddits.

Test Automático asociado: _validateSubredditsNavigation_

**5. Al insertar un subreddit en la pagina principal, no aparece el Titulo: 'Pinned Subreddits'.**

Resultado esperado: Al insertar un subreddit en la pagina principal, este aparece en la pagina principal bajo la sección 'Pinned Subreddits'.

Test Automático asociado: _validateSubredditPinnedToHomePage_

**6. Crash cuando cambia tema desde settings.**

Resultado esperado: Se espera que el estilo cambie al regresar a la pagina de inicio.

Test Automático asociado: [change theme test](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/test_change_theme_settings.py).
Videos asociados al test: [change theme test clean](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/recording/test_settings_change_theme2020_10_03_142419.mp4), [change theme test modified](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/recording/test_settings_change_theme2020_10_03_142057.mp4).

**7. Tema inicial es rojo pero sale titulo rosado.**

Resultado esperado: El estilo de la aplicación es coherente con el estilo seleccionado por el usuario.

Test asociado: Este bug se encontró al momento de realizar la exploración de la aplicación. Debido a que es una aplicación nativa y appium no permite ver los estilos, no se generaron test automáticos para este bug. Para ver el problema se puede utilizar cualquiera de los videos que se tienen para las otras pruebas

**8. Whats New -> invertido con License.**

Resultado esperado: Se espera que los elementos de la aplicación mantengan el mismo orden en cualquier iteracion.

Test Automático asociado: [Apout options order test](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/test_about_menu.py).
Videos asociados al test: [Apout options order test clean](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/recording/test_order_about_menu2020_10_03_142359.mp4), [Apout options order test modified](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/recording/test_order_about_menu2020_10_03_142037.mp4).


**9. Whats New lleva a pagina principal o modal en vez d ir a pagina de whats new.**

Resultado esperado: Se espera poder acceder a la pagina de whats new al seguir el flujo especifico.

Test Automático asociado: [Whats new page test](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/test_whats_new_page.py).
Videos asociados al test: [Whats new page test clean](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/recording/test_whats_new_page2020_10_03_142505.mp4), [Whats new page test modified](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/recording/test_whats_new_page2020_10_03_142139.mp4).

**10. Modal de login por primera vez dice miso y no accounts.**

Resultado esperado: Al instalar la aplicación y acceder por primera vez, la aplicación muestra un modal de login, en este modal los elementos se deben mantener con los textos esperados y el orden esperado.

Test Automático asociado: [initial modal test](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/test_init_message.py).
Videos asociados al test: [initial modal test clean](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/recording/test_whats_new_page2020_10_03_142505.mp4), [initial modal test modified](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/recording/test_login_text2020_10_03_142448.mp4).

**11. texto de opciones en subreddit.**

Resultado esperado: al mantener precionado un subreddit este me abre una lista de acciones que puedo realizar, esta lista se debe mantener en todo momento.

Test Automático asociado: [initial modal test](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/test_subreddit_menu_names.py).
Videos asociados al test: [initial modal test clean](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/recording/test_menu_names2020_10_03_163554.mp4), [initial modal test modified](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/recording/test_menu_names2020_10_03_163104.mp4).

**12. pin un subreddit al home.**

Resultado esperado: al acceder al menu de un subreddit debo tener la opcion de añadir el subreddit al home.

Test Automático asociado: [initial modal test](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/test_pin_subreddit.py).
Videos asociados al test: [initial modal test clean](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/recording/test_pinned2020_10_03_163522.mp4), [initial modal test modified](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/src/main/test/python/recording/test_pinned2020_10_03_163036.mp4).