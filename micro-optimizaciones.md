# Micro optimizaciones

## Inspección inicial

![image](https://github.com/user-attachments/assets/1036c3c9-7314-4383-94bd-d5d91c253a68)

## 1er ciclo de micro optimizaciones 

### Replace the <fragment> tag with FragmentContainerView

![image](https://github.com/user-attachments/assets/55fbb793-2b6b-4f48-8255-cb94c7637b73)

Solución: Se reemplazo < fragment > con <androidx.fragment.app.FragmentContainerView> en activity_main.xml

### Image without contentDescription 

![image](https://github.com/user-attachments/assets/fdeccf26-3be3-4ee6-923a-31ee32b820b5)

![image](https://github.com/user-attachments/assets/bb01972b-6ae3-4f4a-8062-4abab8679670)


Solución: El atributo contentDescription se configura con @{album.name}, que proporcionará el nombre del álbum como descripción de la imagen de portada.

### Missing contentDescription attribute on image, Hardcoded string "Agregar nuevo álbum", should use @string resource

![image](https://github.com/user-attachments/assets/141e1449-9358-498d-8167-e53ed2707bcf)

![image](https://github.com/user-attachments/assets/384a07d9-9468-41d3-9729-9a070c5b0770)

Solución: El atributo contentDescription se establece con el texto "Agregar nuevo álbum", que describe la función del botón como "Agregar nuevo álbum". Ajusta este texto según el propósito específico de tu botón. Se añade el texto a strings.xml y se usa el recurso de cadena en el FloatingActionButton

### Missing contentDescription attribute on image

![image](https://github.com/user-attachments/assets/42b3446a-80d7-416b-aeab-aad991fcfd12)

Solución: Se añade una descripción a contentDescription utilizando @{album.name}, para que tome el nombre del álbum como descripción.

### Hardcoded string "Banner Vinilos", should use @string resource, Missing contentDescription attribute on image

![image](https://github.com/user-attachments/assets/83663e03-d278-4b87-a87e-e8ef730c49c7)

![image](https://github.com/user-attachments/assets/a1680dcd-d376-4270-8de3-64c33f21de35)

Solución: String hardcoded: Se mueve el texto "Banner Vinilos" a un recurso de cadena (strings.xml), de modo que se pueda reutilizarlo y traducirlo fácilmente. 
Falta de contentDescription en ImageView: Se añade un contentDescription para describir la imagen, lo que ayuda a la accesibilidad.



