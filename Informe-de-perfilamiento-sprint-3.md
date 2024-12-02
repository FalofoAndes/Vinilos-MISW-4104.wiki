# Informe de perfilamiento Sprint 3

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

## Perfilamiento 1

```
Dispositivo: Xiaomi Readmi Note 9S
Versión Android: 10 QKQ1.191215.002
Capacidad Memoria Dispositivo: 64 GB
Capacidad RAM Dispositivo: 4 GB
```

**Gráfica completa:**

![image](https://github.com/user-attachments/assets/0e58cdd4-2a5f-41b0-9332-ea38176b9ca1)

Consumo de CPU: El uso de CPU se mantiene relativamente bajo durante la mayor parte del flujo, con picos ocasionales durante las transiciones entre pantallas y al realizar scroll. Es importante investigar qué operaciones causan estos picos para optimizarlas.

Consumo de memoria: El consumo de memoria muestra un incremento gradual a medida que se navega por la aplicación. Se observan caídas en el consumo de memoria al regresar a la pantalla Home, lo que sugiere que la liberación de recursos es generalmente efectiva. Sin embargo, es fundamental analizar si existen fugas de memoria que podrían causar un crecimiento descontrolado del consumo de memoria con el uso prolongado de la aplicación. Se recomienda realizar pruebas de uso extendido para confirmar esto.

Eventos de "Jank": Los puntos rosados en la parte superior de la gráfica indican eventos de "jank" o fotogramas perdidos. Estos eventos interrumpen la fluidez de la animación y afectan la experiencia del usuario. Es crucial identificar la causa de estos eventos de "jank" y optimizar el código para evitarlos. Los "janks" parecen coincidir con la navegación y el scroll, lo que sugiere que la renderización de la UI podría ser un punto a optimizar.

**Gráfica CPU:**

![image](https://github.com/user-attachments/assets/132a17a4-fe7c-4d42-b99b-052b2ac36688)

La aplicación "Vinilos" muestra un buen rendimiento en términos de consumo de CPU. En promedio menor al 20%, la línea azul, que representa el uso de CPU de la app, se mantiene consistentemente baja durante la mayor parte del flujo de uso. Esto indica que la aplicación es eficiente en el uso de recursos de CPU y no debería causar problemas de rendimiento relacionados con el procesador.

Picos menores: Si bien la línea azul muestra algunos picos, estos son relativamente pequeños y de corta duración. No parecen ser motivo de preocupación, ya que no alcanzan niveles altos de uso de CPU.

Hilos: La actividad en los hilos (sección inferior) también parece estar bien gestionada. No se observan bloqueos prolongados en el hilo principal que puedan afectar la capacidad de respuesta de la aplicación.

Conclusión:

En general, el rendimiento de la CPU de la aplicación "Vinilos" es satisfactorio. No se detectan problemas significativos de consumo de CPU que requieran optimización inmediata. Sin embargo, siempre es recomendable monitorear el rendimiento y buscar posibles mejoras, especialmente si se añaden nuevas funcionalidades o se realizan cambios importantes en el código.

**Gráfica MEMORY**:

![image](https://github.com/user-attachments/assets/bd8de79a-ee5c-4a07-99e1-c332901982c7)

Liberación de memoria al regresar a Home: Se observa una disminución notable en el uso de memoria cada vez que el usuario regresa a la pantalla Home. Esto sugiere que la aplicación libera correctamente los recursos al destruir las Activities o Fragments, lo cual es crucial para evitar fugas de memoria. Los iconos de los basureros en la parte inferior indican la actividad del recolector de basura, que parece estar funcionando correctamente.

Uso de memoria estable durante la navegación y el scroll: Durante la navegación entre secciones (Artists, Albums, Collectors) y el scroll dentro de las listas, el consumo de memoria se mantiene relativamente estable. Esto indica una buena gestión de los recursos durante estas operaciones comunes. No se observan incrementos drásticos de memoria que puedan indicar la carga excesiva de datos o la creación innecesaria de objetos.

Picos de memoria controlados: Aunque hay picos de memoria asociados con operaciones como la creación de álbumes y la adición de tracks, estos picos son de magnitud moderada y la memoria se libera posteriormente. Esto sugiere que la aplicación maneja adecuadamente los recursos necesarios para estas operaciones y los libera cuando ya no se necesitan.


**Gráfica NETWORK inspector**

![image](https://github.com/user-attachments/assets/b588c41a-e16a-45f3-b49e-0219c2426a23)

Observaciones del Monitoreo de Red
Rendimiento de Carga:

La carga de recursos como imágenes (cover.jpg, jpeg) y contenido HTML presentó tiempos aceptables. La mayoría de las solicitudes fueron servidas con estados HTTP 200 (éxito) o 304 (no modificado, respuesta desde caché).

Los tiempos de respuesta de algunos recursos oscilaron entre 300 ms y 800 ms, lo cual es razonable en escenarios sin alta carga de usuarios.
Eficiencia en el Uso de Caché:

El uso de respuestas 304 indica que la aplicación está aprovechando la caché del navegador para evitar recargar recursos estáticos innecesariamente, optimizando el rendimiento.

Redirecciones HTTP (302):

Algunas solicitudes incluyeron redirecciones, lo que podría impactar levemente en el tiempo total de carga si no son esenciales. Es recomendable evaluar la necesidad de estas redirecciones.

Carga de Recursos en la Navegación:

Durante el scroll en las listas y el cambio entre vistas (artistas, álbumes, coleccionistas), los recursos adicionales fueron cargados de manera progresiva, asegurando una experiencia fluida.

## Perfilamiento 2

```
Dispositivo: Samsung Galaxy S22 Ultra
Versión Android: 14
Capacidad Memoria Dispositivo: 256 GB
Capacidad RAM Dispositivo: 12 GB
```

**Gráfica completa:**
![image](https://github.com/user-attachments/assets/90b30736-2d19-4ee2-8b62-5cb3e85a8356)

**Gráfica CPU:**
![image](https://github.com/user-attachments/assets/c62c54da-c3b6-4d43-8232-90ba84eff0d1)

1. **Activity / App Execution** (parte superior):
   - Indica la actividad principal de la aplicación: `com.example.vinilos_app.ui.MainActivity` donde los puntos rosados representan los eventos ejecutados.

2. **CPU Usage** (línea central):
   - La línea discontinua muestra el **porcentaje de uso del CPU**.
   - La línea verde y las áreas verdes reflejan picos y valles en el uso del CPU. Donde se evidencia un promedio de uso por debajo del 20%.

3. **Threads**:
   - Muestra la actividad de los diferentes **hilos** en ejecución.
   - Las barras horizontales, como `RenderThread`, representan actividad en dichos hilos. 

**Gráfica MEMORY**:
![image](https://github.com/user-attachments/assets/a5ccacf0-51a4-416f-b10f-5438b421aa6f)

1. **Crecimiento Gradual del Consumo**:
   - Hay un aumento progresivo del uso de memoria en los primeros 30 segundos, debido a las ejecuciones de los servicios del backend.

2. **Segmentos de Memoria**:
   - Las diferentes capas del gráfico representan:
     - **Heap Activo (Azul)**: Representa la memoria activa asignada a los objetos actuales.
     - **Heap Liberado (Marrón)**: Espacio asignado previamente que está disponible para reutilización.
     - **Memoria Nativa (Verde)**: Uso de memoria fuera del heap administrado.

**Gráfica NETWORK inspector**
![image](https://github.com/user-attachments/assets/2598c1df-29d0-4b00-973d-e42053dfc466)

1. **Picos de Actividad**:
   - Se observan picos que representan los consumos al backend.

2. **Estabilidad General**:
   - La actividad de red es estable con pequeñas solicitudes a solicitud del usuario cuando navega en las secciones de la aplicación.

3. **Detalles de las Solicitudes**:
   - La mayoría de las solicitudes tienen un tamaño de transferencia mínimo, debido a las respuestas ligeras del backend.
   - Los códigos de estado **304** indican que los recursos solicitados no han cambiado (respuesta "Not Modified"), optimizando el tráfico de red.
   - Se identifican varios tiempos de transferencia por solicitud, que oscilan entre **200 ms y 800 ms**, dependiendo de la solicitud.

## Perfilamiento 3

```
Dispositivo: Xiaomi Redmi Note 13 pro 5G
Versión Android: 14
Capacidad Memoria Dispositivo: 256 GB
Capacidad RAM Dispositivo: 8 GB
```

**Gráfica completa:**
![image](https://github.com/user-attachments/assets/dd3b6b74-f579-4916-b475-b27a111afffa)

**Gráfica CPU:**
![image](https://github.com/user-attachments/assets/0a40ccb1-f982-4b0c-adea-3febd450e7bf)

Se observó un uso eficiente y estable de la CPU, con un consumo bajo de la app y picos moderados relacionados con operaciones normales, como consultas al catálogo y actualizaciones de la UI. Los hilos activos se mantuvieron constantes en 49, reflejando una buena gestión de recursos.

**Gráfica MEMORY**:
![image](https://github.com/user-attachments/assets/668f572e-7a93-474f-bc11-b4a22d515015)

El uso de memoria de la app alcanzó un total de 184.7 MB, distribuidos principalmente entre memoria Native (75.8 MB), Graphics (57.9 MB) y Java (24 MB). El gráfico muestra un incremento gradual y constante en el uso de memoria, lo cual es esperado en pruebas que implican carga de datos y renderizado de interfaces gráficas. No se evidencian picos significativos ni fugas de memoria aparentes, lo que indica una gestión adecuada de recursos.

**Gráfica NETWORK inspector**
![image](https://github.com/user-attachments/assets/d288dcd0-23cb-46d4-b811-0fbd032192b9)

Se registraron múltiples solicitudes de red, destacándose la consulta de recursos "musicians", "albums" y "tracks". Los tamaños de respuesta variaron entre 1.2 KB y 69.5 KB, todas en formato JSON con un tiempo de respuesta promedio de entre 455 ms y 811 ms, lo cual es aceptable para una aplicación móvil. El estado HTTP 200 indica que las respuestas fueron exitosas, y los picos en el gráfico reflejan momentos específicos de carga de datos, como cuando se consultaron catálogos o detalles de álbumes. En resumen, el uso de red fue eficiente.