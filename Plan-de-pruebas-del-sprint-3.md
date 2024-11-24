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
* Una herramienta para realizar pruebas sistemáticas de UI. Ejemplo:

#### UI Automator
* Para pruebas sistemáticas en múltiples aplicaciones y configuraciones del sistema. Ejemplo:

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
