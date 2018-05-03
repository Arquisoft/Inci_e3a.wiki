# Cambios introducidos en la documentación del proyecto

_Aunque se abrirán issues por cada punto modificado, se dejará aquí constancia de los cambios más significativos realizados con una pequeña justificación._

## 4. Stakeholders
Según indicaciones del día de la revisión se incluyen por separado los dos equipos de desarollo de la práctica.

## 5. Atributos de calidad
Se eliminan bastantes requisitos considerados el día de la revisión como historias de usuario en lugar de requisitos.
Se trasladan los referentes a kafka y otras aplicaciones requeridas a restricciones, en lugar de requisitos

## 7. Ámbito del sistema y contexto
Esta parte sufre una importante modificación al cambiar el enfoque de la aplicación. En un principio estaba pensada para utilizar una única base de datos, y según se avanza en el desarrollo, se ve el mejor aprovechamiento de Agents como microservicio con su propia base de datos (la cual se recarga mediante Loader en modo bach), teniendo entonces otra base de datos más compartida entre InciMaganer e IndiDashboard.

## 8. Escenarios de calidad
Con los cambios en el punto 5, hay que rehacer este punto.

## 9. Vistas
la tabla de este punto pasa a ser el índice de las vistas. Se añade la columna restricciones.

### 9.1. Vista Contexto
El diagrama cambia totalmente al haber ahora dos bases de datos. Se incluye a kafka como módulo.
Se rehace el punto entero.





