# Modelo tentativo

## Usuario:
* Correo electrónico (key).
* Nombres
* Apellidos
* Contraseña
* Rol

## Curso:
* Nombre
* Código
* Sección
* Año
* Semestre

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
* Curso (fk)
* Nombre
* Fecha inicio
* Fecha término
* Duración máxima
* Duración mínima
* Rúbrica
* Evaluadores

Aquí le llamamos evaluación-general solo para distinguirla como una instancia de evaluación del curso, y NO la asignación individual o grupal de puntajes.

Lo que identifica a una evaluación es su nombre y su curso.

## Rúbrica:
* ID
* Nombre
* Tipo: Template/Instancia

Esta sería una entidad débil porque la llave para identificarla necesita de la evaluación a la cual pertenece. Esto quiere decir que una rúbrica Template no puede pertenecer a ninguna evaluación. Al momento de asignar un "template" a una evaluación, implícitamente se genera una copia "instancia", de manera que si modificamos un template, no se modifiquen las instancias que la usaron en el pasado.

En este caso, ciertamente podrían existir muchas instancias con el mismo nombre (es decir que varias evaluaciones usen el mismo template como base es válido). Pero igualmente debemos poder distinguir entre ellas, por lo que hace falta un campo ID (por ejemplo, un autoincrement) como llave primaria para que identifique a cada rúbrica, incluso a aquellas que son instancias del mismo nombre.

Por otra parte, un constraint adicional es que no pueden haber dos rúbricas template con el mismo nombre. Otra forma de representar esto es con herencia.

## Criterio:
* Rúbrica (fk)
* Texto (descripción del criterio)

## Nivel de cumplimiento:
* Texto: descripción del nivel de cumplimiento.
* Criterio (fk)
* Puntaje asociado

# Pendientes
A continuación se presentan algunas posibles entidades que falta definir, y sus propuestas iniciales:
## Resumen de evaluación (para alumno):
* URL (unique)
* Contraseña
* Evaluación-general (fk)
* Equipo (fk)

Este es el resumen que puede consultar el alumno con link único y clave. Aquí probablemente la combinación info-evaluación/equipo sería UNIQUE. Por separado, URL también debería ser UNIQUE. Probablemente usaríamos id generado por Django como llave primaria aquí también.
## Evaluación de equipo:
Esta sería la entidad o conjunto de entidades para almacenar la información de los puntajes asignados por cada evaluador a cada equipo. A continuación, una propuesta de ejemplo rápida, por discutir.
* Evaluador
* Evaluación: evaluación general a la que pertenece.
* Rúbrica
* Snapshot integrantes: Integrantes del equipo al momento de dar la presentación. Puede ser diferente de los integrantes del equipo al momento de consultar la información.
* Presentadores
## Nivel cumplimiento x evaluación grupo:
* Criterio (fk)
* Nivel cumplimiento (fk)
* Evaluación de equipo (fk)
