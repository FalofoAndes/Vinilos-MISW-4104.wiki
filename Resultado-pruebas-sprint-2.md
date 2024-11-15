# Resultado pruebas sprint 2

# Pruebas e2e - testDisplayArtistsListAlphabetically
## Test 1: Verificar orden alfabético de la lista de artistas

### Objetivo

Comprobar que la lista de artistas en la sección "Artistas" se muestra en orden alfabético.

### Pasos del test

1. **Navegación a la sección de artistas:** Se realiza un clic en el elemento con ID `selector_artists` para navegar a la sección de artistas.

2. **Verificación de visibilidad del RecyclerView:** Se verifica que el `RecyclerView` con ID `recycler_view_performers`, que contiene la lista de artistas, sea visible en la pantalla.

3. **Obtención de los nombres de los artistas:**
    - Se itera sobre cada elemento (vista hija) dentro del `RecyclerView`.
    - En cada elemento, se busca el `TextView` con ID `text_performer_name`, que contiene el nombre del artista.
    - Se extrae el texto del `TextView` y se añade a una lista `artistNames`.

4. **Verificación del orden alfabético:**
    - Se crea una copia ordenada de la lista `artistNames` llamada `sortedArtistNames`.
    - Se compara la lista original `artistNames` con la lista ordenada `sortedArtistNames`.
    - Si las listas son iguales, la prueba pasa, lo que significa que los artistas se muestran en orden alfabético. Si las listas son diferentes, la prueba falla y se muestra el mensaje "La lista de artistas no está ordenada alfabéticamente".

# Pruebas e2e - testScrollToLastArtistAndCheckDetails
## Test 2: Desplazamiento al último artista y verificación de detalles

### Objetivo

Verificar que la aplicación puede desplazarse correctamente hasta el último artista de la lista y que los detalles del artista (nombre, descripción y botón "Ver") se muestran correctamente.

### Pasos del test

1. **Navegación a la sección de artistas:** Se realiza un clic en el elemento con ID `selector_artists` para navegar a la sección de artistas. Se espera 2 segundos para que la lista se cargue completamente.

2. **Desplazamiento al último artista:** Se realiza un desplazamiento automático en el `RecyclerView` (`recycler_view_performers`) hasta encontrar el elemento que contiene el nombre "Shakira Isabel Mebarak Ripoll" en el `TextView` con ID `text_performer_name`.

3. **Verificación de la visibilidad del nombre del artista:** Se comprueba que el nombre "Shakira Isabel Mebarak Ripoll" sea visible en el `RecyclerView` después del desplazamiento.

4. **Verificación de la visibilidad de la descripción y el botón:**
    - Se verifica que el `TextView` con ID `text_performer_description` (que contiene la descripción del artista) sea visible en el `RecyclerView`.
    - Se verifica que el botón con ID `button_ver` (botón "Ver") sea visible en el `RecyclerView`.


---

# Resultados:

![image](https://github.com/user-attachments/assets/f54e7710-dd7d-4349-a8b6-31c028d5bec5)
