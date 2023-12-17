# decide-part-camaron-3
* Grupo 3, Mañana
* Curso escolar: 2023/2024
* Asignatura: Evolución y Gestión de la Configuración (EGC)
## Miembros del grupo:
* [Domínguez-Adame Ruiz, Alberto](https://github.com/albdomrui20)
* [Herrera Ramírez, Ismael](https://github.com/IsmaelHerrera2000)
* [Izquierdo Lavado, Mario](https://github.com/marizqlav)
* [Merino Palma, Alejandro José](https://github.com/alemerpal)
* [Olmedo Marín, Marcos](https://github.com/marolmmar1)
* [Tomás Vela, Elena](https://github.com/ElenaTomasVela)
# Resumen de total de reuniones empleadas en el equipo
* Total de reuniones: 7
* Total de reuniones presenciales: 2
* Total de reuniones virtuales: 5
* Total de tiempo empleado en reuniones presenciales: 4 horas
* Total de tiempo empleado en reuniones virtuales: 8 horas y media




# Actas de acuerdos de las reuniones en las que se tomaron decisiones importantes
## ACTA 2023-01
* Asistentes: TODOS
* Fecha: 19/10/2023
* Acuerdos tomados:
    * Acuerdo 2023-01-01: Redacción del acta fundacional
    * Acuerdo 2023-01-02: Elección de incrementos

## ACTA 2023-02
* Asistentes: TODOS
* Fecha: 06/11/2023
* Acuerdos tomados:
    * Acuerdo 2023-02-01: repartir tareas y redacción de formulario de inscripción de los integrantes de cada grupo al formulario

## ACTA 2023-03
* Asistentes: Ismael y Marcos
* Fecha: 28/11/2022
* Acuerdos tomados:
   * Acuerdo 2023-03-01: Configuración de CODACY.

## ACTA 2023-04
* Asistentes: FERNANDO(Jefe del grupo camaron-2) + MARIO
* Fecha: 30/11/2023
* Acuerdos tomados:
    * Acuerdo 2023-04-01: Estrategia de resolución de conflictos
    * Acuerdo 2023-04-02: Avance de los incrementos por los 2 equipos

## ACTA 2023-05
* Asistentes: TODOS
* Fecha: 30/11/2023
* Acuerdos tomados:
    * Acuerdo 2022-05-01: Definición de la política de incidencias.
    * Acuerdo 2022-05-02: Definición de la política de commits.

## ACTA 2023-06
* Asistentes: Ismael y Mario
* Fecha: 10/12/2023
* Acuerdos tomados:
    * Acuerdo 2023-06-01: Hacer el despliegue Docker y Vagrant 16/12/2023 a las 23:00.

## ACTA 2023-07
* Asistentes: TODOS
* Fecha: 17/12/2023
* Acuerdos tomados:
    * Acuerdo 2023-07-01: Acuerdo para defensa y cierre

# Políticas
## Gestión de Incidencias

Todas las incidencias deberán estar en inglés y etiquetadas respecto a su tipo(bug,enhancement,testing,documentation), con su milestone definido y su estado(Todo, In Progress, In Review o Done).

Para añadir funcionalidades o documentación, en la descripción de la incidencia deberá describirse detalladamente en qué consiste la incidencia y se deberá especificar los módulos a los que afecta la incidencia. La plantilla quedará de la siguiente forma: 

	Description: *Descripción de la incidencia*.
	
	Affected modules:
		-Module X.
		-Module Y.
		-Module Z.

Los errores se reportarán con una descripción, además de indicar tanto las versiones del software y hardware(entorno) en los que se produce el error. También se indicarán los pasos para conseguir el error. De forma totalmente opcional se podrá añadir una sugerencia de como solucionarlo o dónde está el problema. La plantilla quedará de la siguiente forma:

	Description: *Título y descripción del error*.
	
        Environment used: *Descripción del entorno (software y hardware)*.

        Steps to follow to get the error:
	        -Paso X
	        -Paso Y
	        -Paso Z

        Suggestion: *Sugerencia de como solucionarlo o de dónde está el problema*.

## Gestion del código

### Política de commits
Se seguirá las políticas de commits que define Conventional Commits.

        <Tipo de commit>: <Título del commit>

        <Descripción commit>

Tipos de commits:
* build: Para actualizar configuración de build
* ci: Cambios a archivos y scripts de Integración Continua
* chore: Cambios que no modifican código fuente o pruebas
* dependencies: Actualizar dependencias
* docs: Para cambios en la documentación
* feat: Para una nueva funcionalidad para el usuario, no para funcionalidad en archivos de build
* fix: Para arreglos en funcionalidad para el usuario, no para arreglos en funcionalidad de archivos de build
* initial: Primer commit
* refactor: Para refactorizar código para producción
* revert: Revertir cambios
* style: Para formatear cambios
* test: Para añadir pruebas faltantes, refactorizar pruebas; no cambia el código de producción

Además de seguir la política de commits seguiremos las 7 normas de buenos commits:

    1. Separe el asunto del cuerpo con una línea en blanco
    1. Limite la línea de asunto a 50 caracteres 
    1. Poner en mayúscula la línea de asunto 
    1. No termine la línea de asunto con un punto 
    1. Use el estado de ánimo imperativo en la línea de asunto 
    1. Envuelva el cuerpo en 72 caracteres 
    1. Usa el cuerpo para explicar qué y por qué vs. cómo

