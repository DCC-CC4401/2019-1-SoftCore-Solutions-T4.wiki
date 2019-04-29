# Modelo tentativo

## Usuario:
* Correo electrónico (key).
* Nombres
* Apellidos
* Contraseña
* Rol

## Curso:
* Nombre
* Código (key)
* Sección (key)
* Año (key)
* Semestre (key)

La combinación código-sección-año-semestre es lo que identifica a un curso.

## Alumno:
* Rut (key)
* Nombres
* Apellidos
* Equipo (fk)

## Equipo:
* Nombre
* Curso (fk)
* Estado: Disuelto/Constituido

La llave sería la combinación Nombre-Curso. 

## Evaluación (general):
* Curso (key) (fk)
* Nombre (key)
* Fecha inicio
* Fecha término
* Duración máxima
* Duración mínima
* Rúbrica
* Evaluadores

Aquí le llamamos evaluación-general solo para distinguirla como una instancia de evaluación del curso, y NO la asignación individual o grupal de puntajes.

Lo que identifica a una evaluación es su nombre y su curso.

## Rúbrica:
* ID (key)
* Nombre
* Tipo: Template/Instancia

Esto quiere decir que una rúbrica Template no puede pertenecer a ninguna evaluación. Al momento de asignar un "template" a una evaluación, implícitamente se genera una copia "instancia", de manera que si modificamos un template, no se modifiquen las instancias que la usaron en el pasado.

En este caso, ciertamente podrían existir muchas instancias con el mismo nombre (es decir que varias evaluaciones usen el mismo template como base es válido). Pero igualmente debemos poder distinguir entre ellas, por lo que hace falta un campo ID (por ejemplo, un autoincrement) como llave primaria para que identifique a cada rúbrica, incluso a aquellas que son instancias del mismo nombre.

Por otra parte, un constraint adicional es que no pueden haber dos rúbricas template con el mismo nombre. Otra forma de representar esto es con herencia

## Criterio:
* ID (key)
* Rúbrica (fk)
* Texto (descripción del criterio)

Un criterio se identifica a alto nivel por su contenido semántico. Pero no podemos derivar su semántica trivialmente del texto. Esto quiere decir que no tiene mucho sentido ponerle llave primaria al texto. Por ejemplo, dos criterios de una misma rúbrica podrían ser iguales excepto por una letra y se considerarían distintos en la base de datos. Para poder deducir correctamente cuales son sus niveles de cumplimiento, parece más sensato limitarse a distinguirlas por un ID autogenerado.

## Nivel de cumplimiento:
* ID (key)
* Texto: descripción del nivel de cumplimiento.
* Criterio (fk)
* Puntaje asociado

Al igual que en el caso de la entidad criterio, no tiene sentido la llave primaria por el texto. Si necesitamos identificarlos, es más útil un ID autogenerado.

## Evaluación de equipo:
Esta sería la entidad para almacenar la información de los puntajes asignados por cada evaluador a cada equipo, para una evaluación (general).
* Evaluador (fk): de la tabla usuario
* Evaluación (fk) (key): evaluación general a la que pertenece.
* Equipo (fk) (key)
* Snapshot integrantes: Integrantes del equipo al momento de dar la presentación. Puede ser diferente de los integrantes del equipo al momento de consultar la información. Considerar implementar en tabla aparte.
* Presentadores (fk): De la tabla alumnos

Una evaluación de equipo se identifica por medio del equipo y la evaluación (general).

## Nivel cumplimiento x evaluación grupo:
* Criterio (fk) (key)
* Nivel cumplimiento (fk)
* Evaluación de equipo (fk) (key)

Para la evaluación de un equipo particular, cada criterio debe tener un nivel de cumplimiento logrado, de entre todos los posibles.

## LinksResumen (Resumen de evaluación para alumno):
* URL (key)
* Contraseña
* Evaluación-general (fk)
* Equipo (fk)

Este es el resumen que puede consultar el alumno con link único y clave. Aquí probablemente la combinación Evaluación-general/equipo sería UNIQUE.
