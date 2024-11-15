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

Dispositivo: Xiaomi Readmi Note 9S
Versión Android: 10 QKQ1.191215.002
Capacidad Memoria Dispositivo: 64 GB
Capacidad RAM Dispositivo: 4 GB


**Gráfica completa:**

![image](https://github.com/user-attachments/assets/2d044c70-fb75-4e5e-a4eb-0eb6915d0dec)

**Gráfica CPU:**

![image](https://github.com/user-attachments/assets/fe13d3a0-6537-4e67-97a7-c32ee0ace33a)

El gráfico de CPU que proporcionaste muestra un uso de CPU relativamente bajo y estable durante el proceso descrito. Aquí tienes un análisis más detallado:

Uso general bajo: La línea punteada blanca, que representa el límite del 50% o 100% de uso de CPU, se mantiene muy por encima de la actividad real de la CPU. Esto indica que la aplicación no está consumiendo muchos recursos de CPU. El uso se mantiene mayormente por debajo del 20%.

Picos esporádicos: Se observan algunos picos pequeños y breves de actividad de la CPU. Estos picos probablemente corresponden a las acciones que realizaste, como la navegación entre pantallas, el desplazamiento en las listas y la carga de detalles de artistas y álbumes. Sin embargo, los picos son de corta duración y no representan una carga significativa para la CPU.

Sin uso sostenido alto: No hay periodos prolongados de uso alto de CPU. Esto es positivo, ya que indica que la aplicación no realiza operaciones intensivas en segundo plano que puedan afectar el rendimiento o la duración de la batería.

Distribución del uso: La leyenda en el pico de consumo más alto de la app, indica que la aplicación (App) utiliza un 19% de la CPU, mientras que otros procesos (Others) llegan a utilizar el 38%. El 4% restante se divide entre los 40 hilos activos. Esto sugiere que el sistema operativo y otros procesos en segundo plano están consumiendo la mayor parte de la CPU, mientras que la aplicación en sí tiene un impacto relativamente bajo.

Hilos: La actividad de los hilos de la aplicación parece estar bien distribuida. No hay un solo hilo que domine el uso de la CPU, lo que indica que la aplicación no está realizando tareas largas en un solo hilo que podrían bloquear la interfaz de usuario.


**Gráfica MEMORY**:

![image](https://github.com/user-attachments/assets/7b8a51b9-c927-4223-b1d0-4cf6311639e2)

**Gráfica NETWORK inspector**

![image](https://github.com/user-attachments/assets/64966dae-1b98-4308-be0c-014bffb2f613)

La gráfica proporcionada muestra el tráfico de red de la aplicación durante el proceso descrito. Analicemos la actividad de red en detalle, relacionándola con los pasos que indicados:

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

