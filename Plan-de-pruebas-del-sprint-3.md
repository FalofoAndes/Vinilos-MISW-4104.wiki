# Estrategia de Pruebas - Sprint 3 - HU06, HU07, HU08
## 1. Objetivos de la Estrategia
- Validar el correcto funcionamiento de las nuevas funcionalidades.
- Asegurar que no hay regresiones en funcionalidades existentes
- Verificar el rendimiento en diferentes dispositivos Android
- Garantizar una experiencia de usuario fluida y sin errores
## 2. Tipos de Pruebas

### 2.1 Pruebas E2E con Espresso
- Flujos completos de usuario
- Validación de UI y navegación
- Pruebas de integración de componentes
- Verificación de estados de la aplicación

### 2.2 Pruebas de Regresión
- Validación de funcionalidades core pre-existentes

### 2.3 pruebas de reconocimiento (aleatorias y de exploración sistemática)

### 2.3.1 Pruebas Aleatorias

Consisten en probar la aplicación de forma no planificada, generando interacciones aleatorias para descubrir fallos inesperados.

### Qué puedes hacer:

#### 1. Interactuar con la interfaz gráfica aleatoriamente
* Realizar clics aleatorios en botones, listas y elementos interactivos
* Desplazarte por listas sin un patrón definido
* Introducir datos inesperados o mal formateados en campos de texto

#### 2. Cambiar estados del dispositivo
* Activar/desactivar la conexión a internet
* Cambiar entre orientación vertical y horizontal
* Forzar cierres inesperados y reanudar la actividad

#### 3. Simular acciones del usuario
* Múltiples toques rápidos en botones
* Gestos aleatorios en la pantalla

### Tecnologías recomendadas:

#### Monkey Tool
* Una herramienta integrada en Android Studio que genera eventos de entrada aleatorios
* Ejecutar comandos en el terminal para iniciar pruebas aleatorias:

```bash
adb shell monkey -p com.example.app -v 500
```

*Nota: `com.example.app` es el nombre de tu paquete, y `500` es el número de eventos aleatorios que se generarán.*

### 2.3.2 Pruebas de Exploración Sistemática

Estas pruebas se realizan siguiendo un enfoque planificado y metódico, explorando cada componente de la aplicación.

### Qué puedes hacer:

#### 1. Probar funcionalidades individuales
* Navegar a cada pantalla y probar todos los botones, formularios y listas
* Introducir diferentes tipos de datos en los formularios (válidos e inválidos)
* Verificar la funcionalidad de los enlaces y redirecciones

#### 2. Cobertura de componentes
* Recorrer exhaustivamente todos los menús, submenús y configuraciones
* Probar los límites y validaciones de los campos (longitud máxima/mínima, caracteres permitidos, etc.)

#### 3. Cambios en el flujo de la aplicación
* Interrumpir procesos en curso (como formularios a medio completar)
* Alternar entre pantallas rápidamente para verificar posibles bloqueos


### Tecnologías recomendadas:

#### Espresso
* Una herramienta para realizar pruebas sistemáticas de UI. 

#### UI Automator
* Para pruebas sistemáticas en múltiples aplicaciones y configuraciones del sistema. 

### Recomendaciones Generales

#### Generar logs
* Habilita logs para registrar errores y comportamientos inesperados
* Usa `Logcat` en Android Studio para monitorear los registros


### 2.4 Pruebas de Rendimiento
- Medición de consumo de CPU
- Medición de consumo de MEMORY 
- Inspect NETWORK
- Medición consumo energético

## 3. Dispositivos de Prueba
- Móvil 1
- Móvil 2
- Móvil 3

## 4. Escenarios de Prueba por Historia de Usuario
### HU06 - Consultar información detallada de un coleccionista

#### Escenario 1: Ver detalles del primer coleccionista

```gherkin
Dado que estoy en el catálogo de coleccionistas
Cuando selecciono el primer coleccionista en la lista
Entonces debo ver los detalles completos del coleccionista
Y debo regresar correctamente al menú principal
```

**Pasos de prueba Espresso:**

1. Navegar al catálogo de coleccionistas.
2. Verificar que el RecyclerView de coleccionistas está visible y contiene al menos un elemento.
3. Seleccionar el primer elemento del RecyclerView.
4. Verificar que el nombre, el correo y el teléfono del coleccionista se muestran correctamente.
5. Navegar de vuelta al menú principal.
6. Verificar que se muestra la pantalla principal.


#### Escenario 2: Ver detalles del último coleccionista

```gherkin
Dado que estoy en el catálogo de coleccionistas
Cuando selecciono el último coleccionista en la lista
Entonces debo ver los detalles completos del coleccionista
Y debo regresar correctamente al catálogo de coleccionistas
```

**Pasos de prueba Espresso:**
1. Navegar al catálogo de coleccionistas.
2. Verificar que el RecyclerView de coleccionistas está visible y contiene al menos un elemento.
3. Determinar la posición del último elemento del RecyclerView.
4. Seleccionar el último elemento del RecyclerView.
5. Verificar que el nombre, el correo y el teléfono del coleccionista se muestran correctamente.
6. Navegar de vuelta al catálogo de coleccionistas.
7. Verificar que se muestra nuevamente el RecyclerView con la lista de coleccionistas.


### HU07 - Crear un álbum


#### Escenario 1: Agregar un álbum exitosamente

```gherkin
Dado que estoy en la pantalla de creación de un álbum
Cuando completo todos los campos requeridos correctamente
Y selecciono la opción de guardar
Entonces el álbum debe agregarse al listado
Y debo ver un mensaje de confirmación
```

**Pasos de prueba Espresso:**

1. Navegar a la pantalla de creación de álbumes.
2. Verificar que todos los campos requeridos están visibles.
3. Completar los campos con datos válidos (nombre del álbum, artista, género, fecha de lanzamiento, etc.).
4. Seleccionar el botón "Guardar".
5. Verificar que el álbum aparece en el listado.
6. Verificar que se muestra un mensaje de confirmación indicando que el álbum fue agregado exitosamente.


#### Escenario 2: Manejo de error al agregar un álbum con datos incompletos

```gherkin
Dado que estoy en la pantalla de creación de un álbum
Cuando intento guardar sin completar todos los campos requeridos
Entonces debo ver un mensaje de error indicando los campos faltantes
Y no se debe agregar el álbum al listado
```

**Pasos de prueba Espresso:**

1. Navegar a la pantalla de creación de álbumes.
2. Verificar que todos los campos requeridos están visibles.
3. Completar solo algunos campos y dejar otros vacíos.
4. Seleccionar el botón "Guardar".
5. Verificar que aparece un mensaje de error indicando los campos obligatorios que faltan.
6. Verificar que el álbum no aparece en el listado.


### HU08 - Asociar tracks con un álbum

#### Escenario 1: Asociar un track exitosamente a un álbum

```gherkin
Dado que estoy en la pantalla de detalles de un álbum
Cuando selecciono la opción de agregar un track
Y completo los campos requeridos correctamente
Y guardo los cambios
Entonces el track debe aparecer asociado al álbum en el catálogo
Y debo ver un mensaje de confirmación
```

**Pasos de prueba Espresso:**
1. Navegar a la pantalla de detalles de un álbum.
2. Seleccionar la opción "Agregar track".
3. Verificar que los campos requeridos (nombre del track, duración, etc.) están visibles.
4. Completar los campos con datos válidos.
5. Seleccionar el botón "Guardar".
6. Verificar que el track aparece en la lista de tracks del álbum.
7. Verificar que se muestra un mensaje de confirmación indicando que el track fue agregado exitosamente.

#### Escenario 2: Manejo de error al intentar agregar un track con datos incompletos

```gherkin
Dado que estoy en la pantalla de detalles de un álbum
Cuando intento agregar un track sin completar todos los campos requeridos
Entonces debo ver un mensaje de error indicando los campos faltantes
Y el track no debe aparecer asociado al álbum en el catálogo
```

**Pasos de prueba Espresso:**

1. Navegar a la pantalla de detalles de un álbum.
2. Seleccionar la opción "Agregar track".
3. Completar algunos campos y dejar otros vacíos.
4. Seleccionar el botón "Guardar".
5. Verificar que aparece un mensaje de error indicando los campos obligatorios que faltan.
6. Verificar que el track no aparece en la lista de tracks del álbum.

## 5 Análisis de desempeño

### Se realizará el perfilamiento en 3 dispositivos diferentes, en cada uno de estos se correrá el mismo proceso:
1. Se corre la aplicación por primera vez, se visualiza la pantalla inicial de home.
2. Se ingresa a la opción "Artists", esto redirige a la lista de artistas.
3. En la lista de artistas se hace scroll hacia arriba y hacia abajo.
4. Se da clic al artista “Adele Laurie Blue Adkins”, esto redirige al detalle del artista.
5. En el detalle del artista se hace scroll hacia arriba y hacia abajo.
6. Se devuelve a home.
7. Se ingresa a la opción de Albums.
8. En la lista de Albums se hace scroll hacia arriba y hacia abajo.
9. Se da clic al Album “Buscando América”, esto redirige al detalle del Album.
10. En el detalle del Album se hace scroll hacia arriba y hacia abajo.
11. En el detalle del álbum, se verifica que exista una opción para asociar tracks al álbum (por ejemplo, un botón “Agregar tracks”).
12. Se da clic en la opción y se muestra un formulario para agregar los tracks.
13. Se completan los datos de los tracks.
14. Se confirma la acción y se valida que los nuevos tracks se muestren en la lista de tracks del álbum.
15. Se regresa a la lista de Albums.
16. En la pantalla de álbumes, se verifica que exista una opción para agregar un nuevo álbum (por ejemplo, un botón “+” o “Crear álbum”).
17. Se da clic en el botón y se abre el formulario para crear un nuevo álbum.
18. Se completan los campos requeridos.
19. Se confirma la acción.
20. Se valida que el nuevo álbum se haya añadido a la lista de álbumes.
21. Se devuelve al home.
22. Se da clic a la opción “Collectors” y se hace scroll hacia arriba y hacia abajo.
23. Se selecciona un coleccionista (ejemplo: Manolo Bellón), lo que redirige al detalle del coleccionista.
24. En el detalle del coleccionista, se valida que se visualicen correctamente los datos
25. Se regresa al listado de Collectors
26. Se devuelve al home.

A continuación, los análisis y resultados de cada uno de los perfilamientos:
* Perfilamiento 1
* Perfilamiento 2
* Perfilamiento 3

## 6. Revisión de accesibilidad

#### 1. Instalar el *Accessibility Scanner*
* **Descargar e instalar** el *Accessibility Scanner* desde la Google Play Store en el dispositivo de prueba.
* Asegúrate de que la aplicación esté actualizada.

#### 2. Configurar el *Accessibility Scanner*
* **Habilitar la función** en el dispositivo:
    * Abre la configuración de accesibilidad en el dispositivo.
    * Activa el *Accessibility Scanner* como una herramienta de accesibilidad.

#### 3. Ejecutar el *Accessibility Scanner* en la aplicación
* **Abrir la aplicación** que deseas evaluar.
* Abre el *Accessibility Scanner* y permite que la herramienta escanee la interfaz de usuario de la aplicación.
* Realiza una exploración completa de la app para asegurarte de que se capturen todos los elementos interactivos y visuales.

#### 4. Revisión de los resultados del análisis
* **Analizar los resultados** mostrados por el *Accessibility Scanner*:
    * Revisa las sugerencias sobre accesibilidad que se generan automáticamente.
    * Las recomendaciones más comunes incluyen mejoras en el contraste, la legibilidad del texto, la descripción de imágenes y botones, la navegación mediante teclado y la interacción con elementos visuales.

#### 5. Crear Issues para los problemas encontrados
* **Registrar los problemas** encontrados en un sistema de gestión de proyectos (como Jira, GitHub Issues, o similar).
* Detallar cada **problema específico** con su impacto en la accesibilidad.
    * Ejemplos de problemas comunes:
        * Elementos interactivos sin descripción.
        * Textos que no tienen suficiente contraste con el fondo.
        * Imágenes sin texto alternativo (alt text).
        * Funcionalidades que no son accesibles para personas con movilidad limitada (como botones no etiquetados).
        * Falta de compatibilidad con tecnologías asistivas (lectores de pantalla, navegación por teclado).

#### 6. Priorización de Issues
* **Priorizar los problemas** según su impacto en la accesibilidad de los usuarios:
    * Alta prioridad: problemas críticos que afectan la usabilidad de la app para personas con discapacidad (por ejemplo, botones sin etiqueta, textos ilegibles, etc.).
    * Media prioridad: problemas que mejoran la accesibilidad pero no son esenciales (por ejemplo, mejorar el contraste de algunos textos).
    * Baja prioridad: problemas menores que podrían mejorar la experiencia de usuario, pero no afectan significativamente la accesibilidad (por ejemplo, sugerencias para mejorar la estética).

#### 7. Implementación de los Issues más importantes
* **Corregir los problemas más graves** que afectan a la accesibilidad de manera prioritaria:
    * Añadir descripciones a los botones e imágenes importantes.
    * Aumentar el contraste de los textos si es necesario.
    * Garantizar que todos los elementos interactivos sean accesibles a través de tecnología asistiva (lectores de pantalla).
    * Mejorar la navegación y la interacción para usuarios con movilidad reducida.