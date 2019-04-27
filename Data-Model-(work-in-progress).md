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
\\La combinación código-sección-año-semestre es lo que identifica a un curso. Considerar aplicar UNIQUE a esos 4 campos y dejar que Django asigne id numéricos como llave primaria, para fácilar operaciones relacionales.
## Alumno:
* Rut (key)
* Nombres
* Apellidos
* Equipo (fk)
## Equipo:
* Nombre
* Curso (fk)
* Estado: Disuelto/Constituido
La llave tendría que ser la combinación Nombre-Curso. Al igual que antes, podría ser más fácil aplicar UNIQUE y usar un id numérico como llave primaria.
## Evaluación (general):
* Curso (fk)
* Nombre
* Fecha inicio
* Fecha término
* Duración máxima
* Duración mínima
* Rúbrica
* Evaluadores
Aquí le llamamos evaluación-general solo para distinguirla como una instancia de evaluación del curso, y no la asignación individual o grupal de puntajes.
## Rúbrica (entidad débil?):
* Criterio
* Nombre
Esta sería una entidad débil porque la llave para identificarla necesita de la evaluación a la cual pertenece. La idea de esto es evitar tener entidades separadas para una rúbrica "template" y una rúbrica asignada a evaluación.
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
* Equipo
* Rúbrica
* Snapshot integrantes: Integrantes del equipo al momento de dar la presentación. Puede ser diferente de los integrantes del equipo al momento de consultar la información.
* Presentadores
## Nivel cumplimiento x evaluación grupo:
* Criterio (fk)
* Nivel cumplimiento (fk)
* Evaluación de equipo (fk)
