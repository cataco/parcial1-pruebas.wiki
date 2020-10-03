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

[Reporte HTML](https://github.com/cataco/parcial1-pruebas/blob/master/appiumframework/Test%20Results%20-%20RedReaderTests.html) generado con TestNG.

Screenshot de la ejecución:

![](https://github.com/cataco/parcial1-pruebas/blob/master/resultados%20java.png)

**2. Reporte de pruebas implementadas con Python**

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
