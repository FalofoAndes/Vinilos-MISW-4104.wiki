# Pruebas manuales
En las pruebas manuales realizadas se realizaron pruebas de la aplicación en diferentes dispositivos, con versiones diferentes de android.

## Pruebas en Android L (Lollipop):

La aplicación se despliega correctamente. Sin embargo, se identificaron problemas en la visualización de las imágenes tanto en la pantalla principal como en las canciones asociadas a un álbum, especialmente en áreas donde no hay scroll.

![image](https://github.com/user-attachments/assets/9a25aa1a-b006-46bf-be6a-afaa4113d97b)
![image](https://github.com/user-attachments/assets/e66189a6-18ce-4c14-b891-72c94f0854bd)

## Pruebas en Android 15 (Vanilla Ice Cream)

En esta versión de Android, la aplicación funciona de manera fluida. No obstante, se encontraron errores en la visualización de los iconos en modo nocturno, donde el fondo oscuro hace que algunos iconos pierdan visibilidad debido a problemas con los colores.

![image](https://github.com/user-attachments/assets/3f9af9de-9a2b-4aee-b688-863413589931)
![image](https://github.com/user-attachments/assets/f7933b6d-6343-4e2f-b549-753d20171059)
![image](https://github.com/user-attachments/assets/67e87469-212b-4215-9fbb-02b772ab65cf)

---

# Pruebas e2e - Interacción con Álbumes
## Test 1
### Objetivo
1. Verificar que el primer álbum en la lista de álbumes contiene los elementos de interfaz album_name, album_release_date, y album_description visibles en pantalla, sin necesidad de desplazarse a un álbum específico.

### Pasos del Test
1. **Navegar al fragmento de álbumes desde la pantalla principal.**
   - Realizar un clic en el botón o menú con el ID selector_albums.
2. **Verificar que el RecyclerView de la lista de álbumes esté visible en pantalla.**
   - Utilizar el método check de Espresso para confirmar que el RecyclerView con el ID recycler_view_albums está presente y visible.
3. **Comprobar que los elementos album_name, album_release_date y album_description están visibles en el primer álbum de la lista (posición 0).**
   - Utilizar el método atPosition para verificar la existencia de cada uno de estos elementos en el primer elemento del RecyclerView.

## Test 2
### Objetivo
2. Validar que el usuario puede navegar sin problemas a través del catálogo de álbumes, desplazarse y seleccionar un álbum específico. La prueba verifica que el `RecyclerView` que muestra los álbumes se desplaza adecuadamente y que se puede interactuar con un elemento específico (álbum) sin que la aplicación se ralentice o bloquee.

### Pasos del Test

1. **Navegación al Fragmento de Álbumes**  
   - Simula un clic en el botón o elemento de navegación `selector_albums` que lleva al catálogo de álbumes.
   - Este paso asegura que el usuario esté en la vista adecuada para interactuar con el catálogo de álbumes.

2. **Esperar la Carga del Catálogo**
   - Espera brevemente (2 segundos) para asegurar que los datos del catálogo se hayan cargado en el `RecyclerView` antes de continuar con el test.
   - Esto ayuda a evitar fallos de sincronización en la prueba.

3. **Verificación de Visibilidad del RecyclerView**
   - Verifica que el `RecyclerView` con el ID `recycler_view_albums` esté visible en la pantalla.
   - Esta verificación asegura que la vista se ha cargado correctamente antes de intentar interactuar con sus elementos.

4. **Desplazarse hasta un Álbum Específico**
   - Desplaza el `RecyclerView` hasta el elemento que contiene un álbum con el nombre específico "ejemplo 2".
   - Este paso valida que el usuario puede desplazarse y encontrar un álbum en el catálogo.

5. **Clic en el Botón "Ver" del Álbum Seleccionado**
   - Realiza un clic en el botón `button_ver` dentro del mismo elemento del `RecyclerView` que contiene el álbum con el nombre "ejemplo 2".
   - Este paso asegura que se puede interactuar con elementos específicos dentro de un ítem en el `RecyclerView`.

### Notas Adicionales
- Se utiliza un `ViewAction` personalizado `clickChildViewWithId(id: Int)` para permitir clics en subelementos dentro de un `ViewHolder` en el `RecyclerView`, en este caso, el botón `button_ver`.
- La función `atPosition` permite realizar verificaciones sobre un elemento específico en una posición dentro del `RecyclerView`, aunque no se usa en este test en particular.

Esta prueba e2e simula el flujo de interacción del usuario con el catálogo de álbumes, verificando la visibilidad, la capacidad de desplazamiento, y la interacción con los elementos específicos del `RecyclerView`.


## Test 3: Retorno a la Pantalla Principal
### Objetivo:
Validar que el usuario pueda regresar a la pantalla principal sin inconvenientes después de navegar al catálogo de álbumes.

### Pasos del Test:  
1. Desde la pantalla principal, navegar al fragmento de álbumes.
2. Hacer clic en el botón o menú con el ID `selector_albums` para ingresar al catálogo de álbumes.
3. Verificar que el botón de regreso a la pantalla principal (`selector_home`) esté visible en pantalla.
4. Hacer clic en el botón `selector_home`.
5. Confirmar que la pantalla principal se muestra nuevamente después de la acción.


---

# Pruebas e2e - Interacción con detalle Albúm

## Test 1
### Objetivo:
Simular la navegación desde el catálogo de álbumes hasta la vista de detalle de un álbum, validando que todos los elementos (nombre del álbum, fecha de lanzamiento, portada y descripción) se muestren correctamente.

### Pasos del Test:
1. Desde la pantalla principal, navegar al catálogo de álbumes.
2. Realizar clic en `selector_albums` para mostrar la lista de álbumes.
3. Verificar que el `RecyclerView` con el ID `recycler_view_albums` esté visible en pantalla.
4. Seleccionar el primer álbum en la lista, asegurándose de que el botón `button_ver` sea visible y pueda hacer clic.
5. Confirmar que los elementos `album_name`, `album_release_date`, `album_cover` y `album_description` están visibles en el detalle del álbum seleccionado.
6. Confirmar que el `RecyclerView` `recycler_view_tracks` para las pistas del álbum esté visible.


## Tests 2 y 3
### Objetivo
Validar que el usuario puede navegar sin problemas a través del catálogo de álbumes, desplazarse, seleccionar un álbum específico y retornar a la sección del listado y el home. La prueba verifica que el `RecyclerView` que muestra los álbumes se desplaza adecuadamente y que se puede interactuar con un elemento específico (álbum) sin que la aplicación se ralentice o bloquee. Se implementa un `EspressoIdlingResource` para que la aplicación espere las interacciones con el API del backend.

### Pasos del Test

1. **Navegación al Fragmento de Álbumes**  
   - Simula un clic en el botón o elemento de navegación `selector_albums` que lleva al catálogo de álbumes.
   - Este paso asegura que el usuario esté en la vista adecuada para interactuar con el catálogo de álbumes.

2. **Verificación de Visibilidad del RecyclerView**
   - Verifica que el `RecyclerView` con el ID `recycler_view_albums` esté visible en la pantalla.
   - Esta verificación asegura que la vista se ha cargado correctamente antes de intentar interactuar con sus elementos.

3. **Clic en el Botón "Ver" del primer Álbum**
   - Realiza un clic en el botón `button_ver` dentro del mismo elemento del `RecyclerView` que contiene el álbum en la posición 0.
   - Este paso asegura que se puede interactuar con elementos específicos dentro de un ítem en el `RecyclerView`.

4. **Clic en el selector "Home"
   - Realiza un clic en el selector `selector_home`.
   - Valida la presencia de la imagen del home `central_image` con un parent `nav_host_fragment`.

Esta prueba e2e simula el flujo de interacción del usuario con el catálogo de álbumes, verificando la visibilidad, ver el detalle de un albúm, y la navegación desde los detalles al Home.

---

# Resultados:
![image](https://github.com/user-attachments/assets/504f9897-d889-4b99-9d87-61c94c1e0c59)
 



