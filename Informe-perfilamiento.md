# Informe de perfilamiento

### Se realizará el perfilamiento en 3 dispositivos diferentes, en cada uno de estos se correrá el mismo
proceso:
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
11. Se devuelve al home.
12. Se da clic a la opción “Collectors” y se hace scroll hacia arriba y hacia abajo.
13. Se devuelve al home.

A continuación, los análisis y resultados de cada uno de los perfilamientos:
• Perfilamiento 1
• Perfilamiento 2
• Perfilamiento 3

## Perfilamiento 1

```Dispositivo: Xiaomi Readmi Note 9S
Versión Android: 10 QKQ1.191215.002
Capacidad Memoria Dispositivo: 64 GB
Capacidad RAM Dispositivo: 4 GB
```

**Gráfica completa:**

![image](https://github.com/user-attachments/assets/2d044c70-fb75-4e5e-a4eb-0eb6915d0dec)

CPU:

Bajo uso general: El uso de CPU cercano a 0% durante la mayor parte del tiempo indica que la aplicación no realiza operaciones intensivas en procesador. Esto es positivo para la duración de la batería y el rendimiento general.

Picos puntuales: Es posible que los pequeños picos en el uso de CPU correspondan a momentos específicos del proceso, como la navegación entre pantallas (Artistas, Álbumes, Coleccionistas), la carga de datos de las listas, o la carga de imágenes en los detalles. Sin una vista más granular del timeline de la CPU, es difícil precisar la causa de cada pico.

Memoria:

Incremento inicial y estabilización: El aumento inicial de memoria al correr la aplicación corresponde a la carga de recursos de la pantalla de inicio (Home). La estabilización posterior indica un consumo de memoria constante.

Pequeños incrementos y Garbage Collection: Los dos picos de memoria probablemente se deben a la carga de datos e imágenes al navegar a las secciones de Artistas y Álbumes y a sus detalles. El hecho de que la memoria vuelva a bajar después de los picos indica que el Garbage Collector está funcionando correctamente y liberando memoria que ya no se utiliza. No se observan signos de fugas de memoria, ya que el consumo no crece indefinidamente.

Nivel estable: El consumo de memoria se mantiene relativamente estable alrededor de 128MB después de la carga inicial, lo que indica una buena gestión de memoria durante la navegación y el scroll en las listas.

**Gráfica CPU:**

![image](https://github.com/user-attachments/assets/fe13d3a0-6537-4e67-97a7-c32ee0ace33a)

El gráfico de CPU muestra un uso de CPU relativamente bajo y estable durante el proceso descrito.

Uso general bajo: La línea punteada blanca, que representa el límite del 50% o 100% de uso de CPU, se mantiene muy por encima de la actividad real de la CPU. Esto indica que la aplicación no está consumiendo muchos recursos de CPU. El uso se mantiene mayormente por debajo del 20%.

Picos esporádicos: Se observan algunos picos pequeños y breves de actividad de la CPU. Estos picos probablemente corresponden a las acciones que realizaste, como la navegación entre pantallas, el desplazamiento en las listas y la carga de detalles de artistas y álbumes. Sin embargo, los picos son de corta duración y no representan una carga significativa para la CPU.

Sin uso sostenido alto: No hay periodos prolongados de uso alto de CPU. Esto es positivo, ya que indica que la aplicación no realiza operaciones intensivas en segundo plano que puedan afectar el rendimiento o la duración de la batería.

Distribución del uso: La leyenda en el pico de consumo más alto de la app, indica que la aplicación (App) utiliza un 19% de la CPU, mientras que otros procesos (Others) llegan a utilizar el 38%. El 4% restante se divide entre los 40 hilos activos. Esto sugiere que el sistema operativo y otros procesos en segundo plano están consumiendo la mayor parte de la CPU, mientras que la aplicación en sí tiene un impacto relativamente bajo.

Hilos: La actividad de los hilos de la aplicación parece estar bien distribuida. No hay un solo hilo que domine el uso de la CPU, lo que indica que la aplicación no está realizando tareas largas en un solo hilo que podrían bloquear la interfaz de usuario.


**Gráfica MEMORY**:

![image](https://github.com/user-attachments/assets/7b8a51b9-c927-4223-b1d0-4cf6311639e2)

1. **Crecimiento Gradual del Consumo**:
   - Hay un aumento progresivo del uso de memoria en los primeros 30 segundos, debido a las ejecuciones de los servicios del backend.

2. **Segmentos de Memoria**:
   - Las diferentes capas del gráfico representan:
     - **Heap Activo (Azul)**: Representa la memoria activa asignada a los objetos actuales.
     - **Heap Liberado (Marrón)**: Espacio asignado previamente que está disponible para reutilización.
     - **Memoria Nativa (Verde)**: Uso de memoria fuera del heap administrado.

**Gráfica NETWORK inspector**

![image](https://github.com/user-attachments/assets/64966dae-1b98-4308-be0c-014bffb2f613)

La gráfica muestra el tráfico de red de la aplicación durante el proceso descrito. Se analiza la actividad de red en detalle, relacionándola con los pasos indicados:

Primer pico (alrededor de 7.5s): Este pico se corresponde con la carga inicial de la lista de artistas (paso 2). La petición musicians (de tipo JSON y 2.6 KB) se realiza en este momento, descargando la información de los artistas.

Segundo pico (alrededor de 12.5s): Este pico coincide con la carga de la imagen del artista "Adele" (archivo adele.jpg de 99KB). Esto ocurre después de hacer clic en el artista "Adele Laurie Blue Adkins" (paso 4), ya que se carga la imagen en la pantalla de detalle.

Tercer pico (alrededor de 20s): Este es el pico más grande y corresponde a la carga de la lista de álbumes (paso 7). La petición albums (de tipo JSON y 8.5 KB) se realiza para obtener la información de los álbumes.

Cuarto pico (alrededor de 25s): Este pico se relaciona con la carga de la imagen del álbum "Buscando América" (archivo aa5fed...7cd.jpg de 45.9 KB). Ocurre después de hacer clic en el álbum (paso 9).

Quinto pico (alrededor de 27.5s): Este pico se debe a la carga de la imagen de "Shakira" (archivo Shakira.jpg de 101 KB). No se menciona explícitamente en el proceso, pero es probable que se esté cargando alguna información relacionada con Shakira, posiblemente en la pantalla de detalle de un artista o álbum.

Sexto pico (alrededor de 30s): Este pico se debe a la carga de datos en la sección de coleccionistas (paso 12). La petición collectors (de tipo JSON y 1.5 KB) se realiza para obtener la información.

Peticiones adicionales: Se observan otras peticiones más pequeñas, como la imagen 800px-Ruben_Blades.jpg (154 KB) y a-day-at-the-races.jpg, probablemente relacionadas con la carga de miniaturas de artistas o portadas de álbumes que no son el foco del proceso descrito, pero se cargan en segundo plano para optimizar la experiencia de usuario.

Códigos de estado 200 y 302: La mayoría de las peticiones tienen un código de estado 200 (OK), lo que indica que se completaron correctamente. El código 302 (Found/Redirección) para la petición 300.jpg indica que la imagen se ha movido a una nueva ubicación.

Conclusión:

La gráfica muestra un comportamiento típico de una aplicación que carga datos e imágenes desde un servidor. Los picos coinciden con las acciones que requieren la descarga de información, y los tamaños de las peticiones parecen razonables. El código de estado 302 debería revisarse para asegurarse de que la redirección se maneja correctamente y no afecta el rendimiento.

## Gráfica de bateria:

![image](https://github.com/user-attachments/assets/11b60a89-2060-4ea8-b08a-040bb882ec16)

Análisis considerando el proceso:

Current (Corriente): La línea beige muestra la corriente consumida por el dispositivo. Observa los picos y valles:

Picos: Los picos de corriente coinciden, en general, con las interacciones del usuario, como la navegación entre pantallas (Artistas, Álbumes, Coleccionistas), la carga de datos, y el desplazamiento en las listas.

Valles: Los valles representan momentos de menor actividad, donde la aplicación consume menos energía.

Aunque no podemos medir el impacto en la duración de la batería debido a la carga constante, la gráfica de corriente (Current) nos da información sobre la eficiencia energética de la aplicación:

Interacciones con picos: Las transiciones entre Fragments, la carga de datos, y el scroll generan los mayores picos de consumo. Estos son los puntos clave.

Consumo en detalle: El consumo de energía parece relativamente estable en las pantallas de detalle de artistas y álbumes, lo que sugiere una buena eficiencia en la visualización de información.

## Perfilamiento 2

```Dispositivo: Samsung A34
Versión Android: 14
Capacidad Memoria Dispositivo: 6 GB
Capacidad RAM Dispositivo: 83.5 GB / 128 GB
```

**Gráfica completa:**

![image](https://github.com/user-attachments/assets/98701e3d-23ba-47a4-b11f-0a1a418f8d5b)


### Análisis de Perfilamiento de la App Mobile

**Resumen General:**

1. **Uso de CPU:**
   - **Consumo Relativamente Bajo:** La gráfica muestra un uso de CPU que rara vez supera el 20%, lo que es un buen indicativo de eficiencia. Esto sugiere que la app no sobrecarga el dispositivo, incluso durante la navegación o interacción.
   - **Picos Intermitentes:** Se observan algunos picos breves, probablemente relacionados con interacciones específicas como la navegación entre pantallas o la carga de datos. Estos picos no son sostenidos, lo que implica que las operaciones intensivas son breves.

2. **Hilos Activos:**
   - **Distribución de Tareas en Múltiples Hilos:** Hay una buena distribución de tareas en hilos como `RenderThread` y `FinalizerDaemon`. Esto indica que la app maneja correctamente tareas de fondo sin afectar la interfaz de usuario.
   - **Hilos Totales:** La gráfica muestra que hay 63 hilos en funcionamiento, lo que es manejable para un dispositivo con esta capacidad.

3. **Uso de Memoria:**
   - **Incremento Gradual:** La memoria utilizada por la app crece de manera gradual, sin picos abruptos, indicando que las operaciones son consistentes.
   - **Valor Máximo:** Se observa un consumo de memoria que alcanza aproximadamente 64 MB, lo cual es razonable para aplicaciones de este tipo.

**Gráfica NETWORK inspector**

![image](https://github.com/user-attachments/assets/5f47745b-36da-4e39-88f8-4f0a2799f51d)


### Análisis de Perfilamiento de Red

La gráfica proporcionada detalla el tráfico de red generado por la aplicación durante un periodo de prueba. A continuación, se analiza la actividad en diferentes momentos:

---

#### Primer Pico (aproximadamente 5 segundos):
- **Petición "musicians"**: 
  - **Código de estado**: 304 (Not Modified)
  - **Tiempo de respuesta**: ~1 s
  - **Descripción**: Esta petición probablemente se realiza al cargar la lista de músicos en la aplicación. El código 304 indica que la respuesta no se ha modificado desde la última solicitud, lo que sugiere un uso eficiente del cache.

#### Segundo Pico (alrededor de 10 segundos):
- **Petición "albums"**:
  - **Código de estado**: 304
  - **Tiempo de respuesta**: ~411 ms
  - **Descripción**: Similar al caso anterior, corresponde a la carga de la lista de álbumes. El tiempo de respuesta es adecuado, y el uso del código 304 nuevamente indica una estrategia de caché eficaz.

#### Tercer Pico (aproximadamente 20 segundos):
- **Imágenes cargadas (ej. 300.jpg)**:
  - **Tipo**: JPEG
  - **Códigos de estado**: 200 y 302
  - **Tiempo de respuesta**: 482 ms y 797 ms
  - **Descripción**: En este punto, se cargan imágenes de alta resolución relacionadas con los álbumes o artistas. Las redirecciones (código 302) sugieren que las URLs de las imágenes están redirigiendo correctamente a sus ubicaciones finales.

#### Cuarto Pico (alrededor de 30 segundos):
- **Petición "collectors"**:
  - **Código de estado**: 304
  - **Tiempo de respuesta**: ~309 ms
  - **Descripción**: Relacionado con la carga de la sección de coleccionistas. El tiempo es eficiente y nuevamente muestra un uso efectivo del caché.

---

### Observaciones Generales:
- **Códigos de Estado**: Los códigos 304 y 200 indican que la aplicación maneja adecuadamente el almacenamiento en caché y las solicitudes de recursos.
- **Rendimiento de Red**: Los tiempos de respuesta están en un rango aceptable, incluso para las imágenes de mayor tamaño.
- **Optimización de Redirecciones**: El código 302 para las imágenes indica que la aplicación está redirigiendo recursos, lo que puede ser optimizado para evitar peticiones adicionales.

## Gráfica de batería:

![image](https://github.com/user-attachments/assets/4e1154ba-5473-413f-ba59-37d92d9548d6)

### Análisis de Perfilamiento de Batería con Dispositivo Desconectado del Cargador

Dado que el dispositivo estaba desconectado del cargador durante el perfilamiento, se pueden sacar conclusiones más relevantes sobre el impacto de la aplicación en el consumo de energía del dispositivo.

---

#### **1. Capacidad (Capacity)**  
- **Estado**: 100% constante.
- **Descripción**: La capacidad de la batería se mantuvo al 100% durante toda la prueba, lo que implica que la duración del perfilamiento fue corta o que el consumo energético de la aplicación es mínimo, ya que no se evidenció una disminución notable del porcentaje de carga.

---

#### **2. Carga (Charge)**  
- **Nivel de carga**: 2,000,000 µAh.
- **Descripción**: Este valor representa la capacidad máxima de la batería en microamperios hora (µAh). Durante el periodo de prueba, no se observó un impacto significativo en este valor, indicando un uso eficiente de energía por parte de la aplicación.

---

#### **3. Corriente (Current)**  
- **Consumo**: Fluctuaciones menores alrededor de 0 µA.
- **Descripción**: Las variaciones en la corriente son prácticamente insignificantes, lo que sugiere que la aplicación no ejecuta operaciones intensivas que generen un consumo considerable de batería.

---

### Conclusiones:

1. **Bajo Impacto Energético de la Aplicación**: A pesar de que el dispositivo estaba desconectado del cargador, el perfilamiento muestra que la aplicación tiene un consumo energético mínimo. Esto es ideal para extender la duración de la batería durante el uso de la app.

2. **Estabilidad del Dispositivo**: El hecho de que la capacidad y la carga no disminuyan visiblemente indica que el sistema en general está funcionando de manera eficiente, sin actividades de fondo que afecten la duración de la batería.

3. **Sin Desgaste Energético Aparente**: Dado que la corriente se mantuvo estable y cercana a 0 µA, el comportamiento de la aplicación no hace consumo excesivo de energía incluso cuando el dispositivo no está conectado.


## Perfilamiento 3

```Dispositivo: Samsung Galaxy S22 Ultra
Versión Android: 14
Capacidad Memoria Dispositivo: 256 GB
Capacidad RAM Dispositivo: 12 GB
```

**Gráfica completa:**
![image](https://github.com/user-attachments/assets/a90e218c-277e-4bcc-b7df-03ea10d1f7b7)

**Gráfica CPU:**
![image](https://github.com/user-attachments/assets/0b824315-a51f-47fb-aa04-47e475dca600)

1. **Activity / App Execution** (parte superior):
   - Indica la actividad principal de la aplicación: `com.example.vinilos_app.ui.MainActivity` donde los puntos rosados representan los eventos ejecutados.

2. **CPU Usage** (línea central):
   - La línea discontinua muestra el **porcentaje de uso del CPU**.
   - La línea verde y las áreas verdes reflejan picos y valles en el uso del CPU. Donde se evidencia un promedio de uso por debajo del 20%.

3. **Threads**:
   - Muestra la actividad de los diferentes **hilos** en ejecución.
   - Las barras horizontales, como `RenderThread`, representan actividad en dichos hilos. 

**Gráfica MEMORY**:
![image](https://github.com/user-attachments/assets/530469b7-54dc-4ee5-8c85-1a81ce48798b)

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
