# Contrato de equipo

## Integrantes

|Nombre|Correo|
|--|--|
|Fabiani Lozano Forero| [f.lozanof@uniandes.edu.co](mailto:f.lozanof@uniandes.edu.co)|
|Jesús Steven Rey Herrera | [js.reyh1@uniandes.edu.co](mailto:js.reyh1@uniandes.edu.co)| 
|David Alejandro Ruiz Villota | [dr.villota@uniandes.edu.co](mailto:dr.villota@uniandes.edu.co) |

## Repositorios

|Nombre | Ubicación (url/directorio) | Propósito|
|-- | -- | --|
|MISW4104|https://github.com/FalofoAndes/Vinilos-MISW-4104/| Gestionar los cambios y avances del código del proyecto del curso|
|Repositorio local de desarrollo | /ruta/al/repositorio/Vinilos-MISW-4104| Gestionar los cambios y avances del código que se hagan localmente|
## Ramas 

|Nombre rama | Propósito|
|-- | --|
|main | Almacenar la versión funcional más reciente del código del proyecto y versionar los cambios realizados al código.|
|develop | Rama donde se almacena la versión que se encuentra en desarrollo, donde se van agregando las nuevas funcionalidades.|
|feature | Rama temporal que se crea a partir de develop, donde se integran nuevas funcionalidades, se nombran: feature/HUxxx-descripción.|
|release | Rama temporal que se crea a partir de develop, donde se define una versión de la aplicación que sera posteriormente integrada con la rama main.|
|hotfix | Rama temporal que se crea a partir de una release o main para hacer ajustes.|


## Acuerdos/Compromisos

| **Compromiso**                                                                                       | **Descripción**                                                                                             | **Plazo**                |
|------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|--------------------------|
| **Comunicación efectiva**                                                                             | Mantener una comunicación clara y constante con el equipo, informando sobre el progreso y problemas encontrados. | Diaria/Semanal            |
| **Cumplimiento de plazos**                                                                            | Completar las tareas asignadas dentro de los tiempos acordados, garantizando calidad y puntualidad.           | Según plan de trabajo     |
| **Colaboración y apoyo mutuo**                                                                        | Ayudar a otros miembros del equipo cuando sea necesario, compartiendo conocimientos y resolviendo problemas conjuntos. | Continuo                  |
| **Responsabilidad y autonomía**                                                                       | Asumir la responsabilidad de las propias tareas y avanzar de manera independiente, pidiendo ayuda cuando sea necesario. | Permanente                |
| **Mejora continua**                                                                                   | Buscar oportunidades para mejorar habilidades, procesos y la calidad del trabajo entregado.                    | Durante todo el proyecto  |
| **Participación en reuniones**                                                                        | Asistir a las reuniones de planificación, revisión y retrospectivas, aportando ideas y comentarios constructivos. | Según calendario de reuniones |
| **Documentación y actualización de avances**                                                          | Mantener actualizados los documentos del proyecto, los informes de progreso y los tickets de trabajo.          | A medida que se avance en las tareas |
| **Resolución de conflictos de manera constructiva**                                                   | Abordar desacuerdos de forma respetuosa, buscando soluciones que beneficien al equipo y al proyecto.            | Cuando surjan             |
| **Compromiso con los objetivos del equipo y el proyecto**                                              | Enfocarse en cumplir los objetivos del proyecto, manteniendo alineación con la visión y los resultados esperados. | Continuo                  |

## Metodología de trabajo


|Acción | Quién | Cuándo | Dónde|
|-- | -- | -- | --|
|Crear rama feature a partir de develop en GitHub. | Integrante del equipo de desarrollo. | Antes de iniciar el desarrollo de una nueva funcionalidad. | Rama feature remota.|
|Descargar cambios (pull) desde repositorio remoto. | Integrante del equipo de desarrollo. | Al crear una nueva rama feature, al finalizar el desarrollo de una funcionalidad y antes de integrarla. | Rama feature local.|
|Solucionar conflictos. | Integrante del equipo de desarrollo. | Al actualizar los cambios desde repositorio remoto y recibir una notificación de conflicto en el repositorio local. | Rama feature local|
|Crear Pull Request. | Integrante del equipo de desarrollo. | Solicitar PR a la rama develop dejando como reviewer al otro integrante del equipo. | Rama develop remota|
|Validar Pull Request. | Integrante del equipo de desarrollo. | Validar los cambior que se van a integrar en la rama developo. | Rama develop remota|
|Crear release. | Integrante del equipo de desarrollo. | Una vez terminados los desarrollos de las funcionalidades se debe crear la rama release de la nueva versión con [Versionado Semántico 2.0.0](https://semver.org/lang/es/) Ej: v1.0.0. | Rama release remota|
|Actualizar main. | Integrante del equipo de desarrollo. | Una vez terminadas las pruebas en la rama release se deben integrar los cambios en la rama main | Rama main remota|
| IC | Integrante del equipo de desarrollo. | Una vez creados los workflows con git actions no serán necesarios los pull request, se realiza la validación de las funcionalidades, la creación de la rama release y la actualización de main automáticamente | GitHub|
| Integrar feature | Integrante del equipo de desarrollo. | Se envía un commit con la palabra clave FINALIZADO a la rama feature para que se haga el merge automático a la rama develop | GitHub|
| Crear Release | Integrante del equipo de desarrollo. | Se envía un commit con la palabra clave RELEASE para que se cree la próxima release y se nivele la rama main dejando la versión en el readme | GitHub|

## Reuniones

| Nombre reunión |  Día de reunión | Tiempo programado | Metodología |
|--|--|--|--|
|Inicio |Lunes(No festivos)-Martes| 1h| Planning de la semana|
|Dailys | Miercoles - Viernes | 20m | Validación de tareas y actualización en tablero |
|Retrospectiva| Ultimo viernes de la iteración |2h |Estrella de mar | 

## Herramientas de comunicación

|Nombre|Uso|
|--|--|
|Slack| Chat y sesiones no grabadas|
|Temas| Sesiones grabadas|
|Whatsapp| Chat |

 