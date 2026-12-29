# Agenda PTVAL: gestión de la configuración

Repositorio de la práctica 9 de Planificación y Gestión de Proyectos Informáticos (Máster en Ingeniería Informática, Universidad de Granada, curso 2026/2027).

Se simula el trabajo de un equipo de tres miembros en dos tareas paralelas de la Agenda PTVAL, una agenda accesible para alumnado con necesidades educativas especiales. Los ficheros de texto representan los ficheros de código. Todos los commits los realiza Pablo, y el miembro al que corresponde cada contribución se indica en el nombre de la rama.

## Tareas

| Tarea | Descripción | Responsable | Participantes |
|---|---|---|---|
| Tarea 1 | Gestión de usuarios y asociación alumno-tutor | Miembro A | Miembro A, Miembro B |
| Tarea 2 | Vistas principales de alumno y tutor | Miembro C | Miembro B, Miembro C |

## Ramas

| Rama | Sale de | Miembros | Responsable |
|---|---|---|---|
| `main` | | Miembro A, Miembro B, Miembro C | Miembro A |
| `Tarea1_gestion_usuarios` | `main` | Miembro A, Miembro B | Miembro A |
| `Tarea1_MiembroA` | `Tarea1_gestion_usuarios` | Miembro A | Miembro A |
| `Tarea1_MiembroB` | `Tarea1_gestion_usuarios` | Miembro B | Miembro B |
| `Tarea2_vistas_principales` | `main` | Miembro B, Miembro C | Miembro C |
| `Tarea2_MiembroB` | `Tarea2_vistas_principales` | Miembro B | Miembro B |
| `Tarea2_MiembroC` | `Tarea2_vistas_principales` | Miembro C | Miembro C |
| `PTVAL-4-orden-tareas-alumno` | `main` | Miembro C | Miembro C |

## Flujo de trabajo

1. El responsable crea la rama de la tarea a partir de `main` y añade los ficheros iniciales.
2. Cada participante trabaja en su rama personal y, cuando termina, abre una *pull request* hacia la rama de la tarea.
3. Cuando todos han terminado, el responsable abre una *pull request* de la rama de la tarea a `main`.
4. Las versiones se marcan en `main` con etiquetas. La versión `v1.0.0` reúne las dos tareas y la `v1.0.1` corrige la incidencia PTVAL-4 de Jira.

Las *pull requests* se integran con un commit de unión y las ramas no se borran, para que el historial muestre cada contribución.
