# Informe buenas prácticas

### 1. Uso de estrategias de caché en Glide


```kotlin
.diskCacheStrategy(DiskCacheStrategy.ALL) // Caché para un mejor rendimiento
```

El uso de `.diskCacheStrategy(DiskCacheStrategy.ALL)` en Glide implementa una estrategia de caché eficiente que guarda tanto la versión original como la transformada de una imagen en la memoria caché del disco.

### Beneficios:

#### 1. Mejor rendimiento
* Reduce la carga de red al evitar descargar nuevamente las imágenes
* Mejora los tiempos de carga, especialmente en aplicaciones con muchas imágenes o navegación frecuente

#### 2. Optimización de recursos
* Minimiza el uso de ancho de banda al reutilizar las imágenes almacenadas localmente
* Reduce el consumo de CPU, ya que evita volver a procesar transformaciones aplicadas a las imágenes

#### 3. Experiencia de usuario fluida
* Las imágenes cargan más rápido incluso después de cerrar y reabrir la aplicación
* Es ideal para aplicaciones con listas o galerías que requieren desplazamientos rápidos
---

### 2. Uso de buenas practicas en las HU's

#### Consumo de memoria:

* Uso de ViewModel y LiveData para manejar datos de forma eficiente y persistente.
* Data Binding para evitar cálculos innecesarios en la UI.
* Uso de NestedScrollView en lugar de ScrollView
* El uso de CardView con propiedades como elevation y esquinas redondeadas ayuda a mejorar la reutilización del diseño visual 
* Las vinculaciones de datos (@{collector}) eliminan la necesidad de buscar vistas manualmente (evitando llamadas frecuentes a findViewById), lo cual reduce el uso de memoria.

#### Evitar ANRs:

* Operaciones de red delegadas a hilos secundarios (Dispatchers.IO).
* Sincronización adecuada en pruebas (EspressoIdlingResource).
* Manejo de excepciones para prevenir bloqueos.

#### Accesibilidad:

* Notificación de errores con Toast.
* Vinculación dinámica de datos en la UI mediante Data Binding.
* Proveer descripciones para contenido no textual como imágenes (@string/collector_icon_text) mejora la experiencia de usuarios con discapacidades visuales, ya que permite a los lectores de pantalla interpretar los elementos.
* Diferenciación de colores para textos primarios y secundarios (@color/primary_text_color y @color/secondary_text_color) contribuye a un diseño más legible.
* Los textos tienen tamaños claramente definidos (14sp, 16sp, 20sp) que garantizan legibilidad en diferentes dispositivos, mejorando la experiencia de usuarios con dificultades de visión.
* Los márgenes y el padding uniformes hacen que el contenido sea más accesible visualmente, facilitando la interacción y lectura.
* El tamaño mínimo de los componentes gráficos se ajusto a 48dp por 48dp
* Se agregaron [content ](android:contentDescription) a los elementos significativos de la app. 

