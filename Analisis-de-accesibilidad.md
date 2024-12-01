### Lista de Oportunidades para Mejorar la Accesibilidad de Vinyls_Jetpack_Application

A continuación, se presenta una lista de oportunidades para mejorar la accesibilidad de **Vinyls_Jetpack_Application**. Cada elemento corresponde a un área señalada en la captura de pantalla.

---
## Pantalla Home

![screen1](https://github.com/user-attachments/assets/52a13095-3201-4bc1-9d41-3f9976c21c61)
#### Tamaño de Área Táctil

1. **Elemento**: `com.example.vinyls_jetpack_application:id/selector_artists`  
   - **Recomendación**: Considere hacer este elemento clicable más grande.  
   - **Altura actual**: 43dp.  
   - **Sugerencia**: Hacer que la altura de este objetivo táctil sea de 48dp o mayor.

2. **Elemento**: `com.example.vinyls_jetpack_application:id/selector_albums`  
   - **Recomendación**: Considere hacer este elemento clicable más grande.  
   - **Altura actual**: 43dp.  
   - **Sugerencia**: Hacer que la altura de este objetivo táctil sea de 48dp o mayor.

3. **Elemento**: `com.example.vinyls_jetpack_application:id/selector_collectors`  
   - **Recomendación**: Considere hacer este elemento clicable más grande.  
   - **Altura actual**: 43dp.  
   - **Sugerencia**: Hacer que la altura de este objetivo táctil sea de 48dp o mayor.

4. **Elemento**: `com.example.vinyls_jetpack_application:id/selector_home`  
   - **Recomendación**: Considere hacer este elemento clicable más grande.  
   - **Altura actual**: 43dp.  
   - **Sugerencia**: Hacer que la altura de este objetivo táctil sea de 48dp o mayor.

#### Contraste del Texto

1. **Coordenadas del Elemento**: `[0,75][446,244]`  
   - **Recomendación**: Considere aumentar la relación de contraste entre el texto y el fondo.  
   - **Relación de Contraste Actual**: 1.77.  
   - **Colores Estimados**:  
     - Texto: `#FFFFFF`.  
     - Fondo: `#03DAC5`.  
   - **Sugerencia**: Aumentar la relación de contraste del texto a 3.00 o superior.

---
## Pantalla Detalle artista
![screen5](https://github.com/user-attachments/assets/59b0e2b8-add4-4b43-ae43-145ee91156c5)
#### Descripciones de los Elementos

1. **Elemento**: `com.example.vinyls_jetpack_application:id/performer_name`  
   - **Problema**: Varios elementos tienen la misma descripción.  
   - **Texto actual no clicable**: `"Gilberto Santa Rosa"`.  
   - **Recomendación**: Este texto es idéntico al de 1 elemento más. Considere proporcionar descripciones únicas para mejorar la claridad y accesibilidad.

---

## Pantalla lista Albúms

![screen6](https://github.com/user-attachments/assets/7357a6a9-b1d2-40ce-aee3-5411a1be4ff8)

#### Contraste de Imágenes

1. **Elemento**: `com.example.vinyls_jetpack_application:id/fab_add_album`  
   - **Recomendación**: Considere aumentar la relación de contraste entre el primer plano de la imagen y el fondo.  
   - **Relación de Contraste Actual**: 1.77.  
   - **Colores Estimados**:  
     - Primer plano: `#FFFFFF`.  
     - Fondo: `#03DAC6`.  
   - **Sugerencia**: Aumentar la relación de contraste a 3.00 o superior.

#### Contraste del Texto

1. **Coordenadas del Elemento**: `[0,75][446,244]`  
   - **Recomendación**: Considere aumentar la relación de contraste entre el texto y el fondo.  
   - **Relación de Contraste Actual**: 1.77.  
   - **Colores Estimados**:  
     - Texto: `#FFFFFF`.  
     - Fondo: `#03DAC5`.  
   - **Sugerencia**: Aumentar la relación de contraste del texto a 3.00 o superior.

#### Texto No Expuesto

1. **Elemento**: `com.example.vinyls_jetpack_application:id/button_ver`  
   - **Texto Detectado**: `"1984-08-01T00:00:00.000Z"`.  
   - **Recomendación**: Asegúrese de que la etiqueta de accesibilidad incluya este texto visible.

2. **Elemento**: `com.example.vinyls_jetpack_application:id/button_ver`  
   - **Texto Detectado**: `"Rubén Blades y Seis"`.  
   - **Recomendación**: Asegúrese de que la etiqueta de accesibilidad incluya este texto visible.

3. **Coordenadas del Elemento**: `[72,1605][1008,1827]`  
   - **Texto Detectado**: `"Elektra, fusiona diferentes ritmos musicales"`.  
   - **Recomendación**: Asegúrese de que la etiqueta de accesibilidad incluya este texto visible.

4. **Coordenadas del Elemento**: `[72,1605][1008,1827]`  
   - **Texto Detectado**: `"tales como la salsa, reggae, rock, y el jazz"`.  
   - **Recomendación**: Asegúrese de que la etiqueta de accesibilidad incluya este texto visible.

---

## Pantalla detalle albúm
![screen7](https://github.com/user-attachments/assets/ae10efab-94e5-4390-906d-2e6ce022fa7c)

#### Contraste del Texto

1. **Coordenadas del Elemento**: `[0,75][446,244]`  
   - **Recomendación**: Considere aumentar la relación de contraste entre el texto y el fondo.  
   - **Relación de Contraste Actual**: 1.77.  
   - **Colores Estimados**:  
     - Texto: `#FFFFFF`.  
     - Fondo: `#03DAC5`.  
   - **Sugerencia**: Aumentar la relación de contraste del texto a 3.00 o superior.

2. **Elemento**: `com.example.vinyls_jetpack_application:id/album_release_date`  
   - **Recomendación**: Considere aumentar la relación de contraste entre el texto y el fondo.  
   - **Relación de Contraste Actual**: 3.54.  
   - **Colores Estimados**:  
     - Texto: `#888888`.  
     - Fondo: `#FFFFFF`.  
   - **Sugerencia**: Aumentar la relación de contraste del texto a 4.50 o superior.

#### Descripciones de Elementos

1. **Elemento**: `com.example.vinyls_jetpack_application:id/album_name`  
   - **Texto Detectado**: `"Poeta del pueblo"`.  
   - **Recomendación**: Este texto no clicable tiene una descripción hablada idéntica a otro elemento. Considere proporcionar descripciones únicas para cada elemento para mejorar la accesibilidad.

---

## Pantalla agregar canción
![screen8](https://github.com/user-attachments/assets/9ce869ed-ddf1-469d-89d4-67703954771e)

#### Contraste del Texto

1. **Coordenadas del Elemento**: `[0,75][446,244]`  
   - **Recomendación**: Considere aumentar la relación de contraste entre el texto y el fondo.  
   - **Relación de Contraste Actual**: 1.77.  
   - **Colores Estimados**:  
     - Texto: `#FFFFFF`.  
     - Fondo: `#03DAC5`.  
   - **Sugerencia**: Aumentar la relación de contraste del texto a 3.00 o superior.

---

## Pantalla agregar canción
![screen10](https://github.com/user-attachments/assets/9ee3ad95-9bd1-468e-b24e-9e5543aad94b)

#### Tamaño de Área Táctil

1. **Elemento**: `com.example.vinyls_jetpack_application:id/albumName`  
   - **Recomendación**: Considere hacer este elemento clicable más grande.  
   - **Altura actual**: 45dp.  
   - **Sugerencia**: Aumentar la altura de este objetivo táctil a 48dp o más.

2. **Elemento**: `com.example.vinyls_jetpack_application:id/albumCover`  
   - **Recomendación**: Considere hacer este elemento clicable más grande.  
   - **Altura actual**: 45dp.  
   - **Sugerencia**: Aumentar la altura de este objetivo táctil a 48dp o más.

3. **Elemento**: `com.example.vinyls_jetpack_application:id/albumReleaseDate`  
   - **Recomendación**: Considere hacer este elemento clicable más grande.  
   - **Altura actual**: 45dp.  
   - **Sugerencia**: Aumentar la altura de este objetivo táctil a 48dp o más.

4. **Elemento**: `com.example.vinyls_jetpack_application:id/albumDescription`  
   - **Recomendación**: Considere hacer este elemento clicable más grande.  
   - **Altura actual**: 45dp.  
   - **Sugerencia**: Aumentar la altura de este objetivo táctil a 48dp o más.

5. **Elemento**: `com.example.vinyls_jetpack_application:id/albumGenre`  
   - **Recomendación**: Considere hacer este elemento clicable más grande.  
   - **Altura actual**: 24dp.  
   - **Sugerencia**: Aumentar la altura de este objetivo táctil a 48dp o más.

6. **Elemento**: `com.example.vinyls_jetpack_application:id/albumRecordLabel`  
   - **Recomendación**: Considere hacer este elemento clicable más grande.  
   - **Altura actual**: 24dp.  
   - **Sugerencia**: Aumentar la altura de este objetivo táctil a 48dp o más.

7. **Elemento**: `com.example.vinyls_jetpack_application:id/selector_home`  
    - **Recomendación**: Considere hacer este elemento clicable más grande.  
    - **Altura actual**: 43dp.  
    - **Sugerencia**: Aumentar la altura de este objetivo táctil a 48dp o más.

#### Contraste del Texto

1. **Coordenadas del Elemento**: `[0,75][446,244]`  
   - **Recomendación**: Considere aumentar la relación de contraste entre el texto y el fondo.  
   - **Relación de Contraste Actual**: 1.77.  
   - **Colores Estimados**:  
     - Texto: `#FFFFFF`.  
     - Fondo: `#03DAC5`.  
   - **Sugerencia**: Aumentar la relación de contraste del texto a 3.00 o superior.

---

## Pantalla coleccionistas

![screen11](https://github.com/user-attachments/assets/f383ec9c-e9bb-4ac2-8935-0c967fa84b37)
#### Contraste de Imágenes

1. **Elemento**: `com.example.vinyls_jetpack_application:id/album_cover`  
   - **Recomendación**: Considere aumentar la relación de contraste entre el primer plano de la imagen y el fondo.  
   - **Relación de Contraste Actual**: 2.19.  
   - **Colores Estimados**:  
     - Primer plano: `#AFAFAF`.  
     - Fondo: `#FFFFFF`.  
   - **Sugerencia**: Aumentar esta relación a 3.00 o superior.

2. **Elemento**: `com.example.vinyls_jetpack_application:id/fab_add_album`  
   - **Recomendación**: Considere aumentar la relación de contraste entre el primer plano de la imagen y el fondo.  
   - **Relación de Contraste Actual**: 1.77.  
   - **Colores Estimados**:  
     - Primer plano: `#FFFFFF`.  
     - Fondo: `#03DAC6`.  
   - **Sugerencia**: Aumentar esta relación a 3.00 o superior.

#### Contraste del Texto

1. **Coordenadas del Elemento**: `[0,75][446,244]`  
   - **Recomendación**: Considere aumentar la relación de contraste entre el texto y el fondo.  
   - **Relación de Contraste Actual**: 1.77.  
   - **Colores Estimados**:  
     - Texto: `#FFFFFF`.  
     - Fondo: `#03DAC5`.  
   - **Sugerencia**: Aumentar la relación de contraste del texto a 3.00 o superior.

2. **Elemento**: `com.example.vinyls_jetpack_application:id/collector_telephone`  
   - **Recomendación**: Considere aumentar la relación de contraste entre el texto y el fondo.  
   - **Relación de Contraste Actual**: 3.54.  
   - **Colores Estimados**:  
     - Texto: `#888888`.  
     - Fondo: `#FFFFFF`.  
   - **Sugerencia**: Aumentar la relación de contraste del texto a 4.50 o superior.

---


