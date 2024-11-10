# Estrategia de Pruebas - Sprint 2 - HU03, HU04, HU05

## 1. Objetivos de la Estrategia

- Validar el correcto funcionamiento de las nuevas funcionalidades de listado de artistas y coleccionistas
- Asegurar que no hay regresiones en funcionalidades existentes
- Verificar el rendimiento en diferentes dispositivos Android
- Garantizar una experiencia de usuario fluida y sin errores

## 2. Tipos de Pruebas

### 2.1 Pruebas exploratorias manuales
### HU03: Consultar el listado de artistas

#### Verificar la carga inicial del listado
 - Acceder a la página principal.
 - Comprobar que se muestra el listado completo de artistas.
 - Verificar que no hay demoras excesivas en la carga.

#### Validar elementos de la lista
 - Comprobar que cada artista muestra información básica (nombre, imagen si aplica).
  - Verificar que los artistas están ordenados según algún criterio (alfabético, relevancia, etc.).
- Comprobar que no hay artistas duplicados.

#### Pruebas de navegación
- Verificar la paginación si existe.
- Comprobar funcionamiento de scroll si es infinito.
- Probar botones de navegación entre páginas.

### HU04: Consultar información detallada de un artista

#### Acceso al detalle
 - Verificar transición desde el listado al detalle.
 - Comprobar que cambia de vista apropiadamente.
 - Validar que se puede volver al listado.

#### Contenido del detalle
 - Verificar que se muestra toda la información del artista.
 - Comprobar que las imágenes cargan correctamente.
 - Validar enlaces relacionados si existen.

#### Pruebas de navegación
 - Probar navegación entre diferentes artistas.
 - Verificar funcionamiento del botón "volver".
 - Comprobar historial de navegación.

### HU05: Consultar listado de coleccionistas

#### Visualización del listado
 - Verificar carga inicial del listado de coleccionistas.
 - Comprobar que se muestran todos los datos relevantes.
 - Validar organización y estructura del listado.

#### Interacción con el listado
 - Probar ordenamiento si existe.
 - Verificar funcionamiento de filtros.
 - Comprobar búsqueda de coleccionistas.

#### Navegación y selección
 - Verificar proceso de selección de un coleccionista.
 - Comprobar que se puede acceder a más detalles.
 - Validar feedback visual al seleccionar.


### 2.2 Pruebas E2E con Espresso
- Flujos completos de usuario
- Validación de UI y navegación
- Pruebas de integración de componentes
- Verificación de estados de la aplicación

### 2.3 Pruebas de Regresión
- Validación de funcionalidades core pre-existentes

### 2.4 Pruebas de Rendimiento
- Medición de tiempos de carga
- Consumo de memoria
- Uso de CPU
- Comportamiento con conexiones lentas

## 3. Dispositivos de Prueba
- Móvil 1
- Móvil 2
- Móvil 3


## 4. Escenarios de Prueba por Historia de Usuario

### HU03 - Consultar listado de artistas

#### Escenario 1: Visualización exitosa del listado de artistas
```gherkin
Dado que soy un usuario visitante
Cuando accedo a la sección de artistas
Entonces debo ver un listado de artistas
Y cada artista debe mostrar su información personal
Y los artistas deben estar ordenados alfabéticamente
```

**Pasos de prueba Espresso:**
1. Iniciar la aplicación
2. Navegar a la sección de artistas
3. Verificar que se muestra la lista de artistas
4. Validar que cada ítem contiene la información por artista
5. Comprobar el orden alfabético
6. Verificar scroll suave de la lista
7. Validar tiempo de carga 

#### Escenario 2: Completitud de la lista
```gherkin
Dado que estoy en la lista completa de artistas
Cuando hago scroll hasta el último artista
Entonces debo ver la información del último artista de la lista
Y la información del artista debe ser completa y correcta
```

**Pasos de prueba Espresso:**
1. Abrir la lista de artistas
2. Tocar el selector de categorías
3. Seleccionar una categoría específica
4. Verificar que la lista se actualiza
5. Comprobar el contador de resultados
6. Validar tiempo de actualización 

### HU04 - Consultar información detallada de artista

#### Escenario 1: Ver detalles completos de un artista
```gherkin
Dado que estoy en la lista de artistas
Cuando selecciono un artista específico
Entonces debo ver su perfil completo con toda la información
Y debo ver su galería musical 
```

**Pasos de prueba Espresso:**
1. Abrir lista de artistas
2. Seleccionar un artista específico
3. Verificar carga de perfil completo
4. Validar presencia de información principal
5. Comprobar carga de imágenes
6. Validar navegación entre secciones
7. Medir tiempo de carga del perfil 

#### Escenario 2: Manejo de error en carga de perfil
```gherkin
Dado que selecciono un artista
Cuando hay un error de conexión
Entonces debo ver un mensaje de error apropiado
Y debo tener la opción de reintentar
```

**Pasos de prueba Espresso:**
1. Activar modo avión
2. Seleccionar un artista
3. Verificar mensaje de error
4. Desactivar modo avión
5. Tocar botón reintentar
6. Verificar carga exitosa del perfil

### HU05 - Consultar listado de coleccionistas

#### Escenario 1: Visualización del listado de coleccionistas
```gherkin
Dado que soy un usuario visitante
Cuando accedo a la sección de coleccionistas
Entonces debo ver un listado de coleccionistas activos
Y cada coleccionista debe mostrar su información básica
```

**Pasos de prueba Espresso:**
1. Navegar a sección de coleccionistas
2. Verificar carga de lista
3. Validar información básica por coleccionista
4. Comprobar scroll de lista
5. Verificar paginación si existe
6. Validar tiempo de carga inicial 
7. Comprobar cache de imágenes

#### Escenario 2: Coleccionista sin perfil
```gherkin
Dado que estoy en la lista de coleccionistas
Cuando intento seleccionar un coleccionista que no tiene perfil detallado disponible
Entonces debo ver un mensaje de error indicando que el perfil no está disponible
Y debo permanecer en la lista de coleccionistas
```

**Pasos de prueba Espresso:**
1. Abrir la lista de coleccionistas.
2. Intentar seleccionar un coleccionista cuyo perfil detallado no está disponible (simular este estado en el backend o con datos de prueba).
3. Verificar que se muestre un mensaje de error indicando que el perfil no está disponible.
4. Comprobar que no se realiza ninguna transición y el usuario permanece en la lista de coleccionistas.
5. Validar que el mensaje de error desaparezca después de unos segundos o tras cerrar la notificación.

## 5. Métricas de Calidad

- Cobertura de código
- Tiempo de respuesta API 
- Tiempo de carga de listas 
- Tiempo de carga de detalles 

## 6. Criterios de Aceptación

- Todas las pruebas automatizadas pasan al 100%
- No hay regresiones en funcionalidades existentes
- Performance dentro de los límites establecidos
- Pruebas exitosas en todos los dispositivos objetivo
- No hay errores bloqueantes o críticos
- Documentación actualizada

## 7. Herramientas

- **Testing E2E:** Espresso
- **Testing API:** Retrofit + MockWebServer
- **Performance:** Android Profiler
