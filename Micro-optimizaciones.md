## Inspección inicial

![image](https://github.com/user-attachments/assets/1036c3c9-7314-4383-94bd-d5d91c253a68)

## 1er ciclo de micro optimizaciones 

### Replace the <fragment> tag with FragmentContainerView

![image](https://github.com/user-attachments/assets/55fbb793-2b6b-4f48-8255-cb94c7637b73)

**Solución:** Se reemplazo < fragment > con <androidx.fragment.app.FragmentContainerView> en activity_main.xml

### Image without contentDescription 

![image](https://github.com/user-attachments/assets/fdeccf26-3be3-4ee6-923a-31ee32b820b5)

![image](https://github.com/user-attachments/assets/bb01972b-6ae3-4f4a-8062-4abab8679670)


**Solución:** El atributo contentDescription se configura con @{album.name}, que proporcionará el nombre del álbum como descripción de la imagen de portada.

### Missing contentDescription attribute on image, Hardcoded string "Agregar nuevo álbum", should use @string resource

![image](https://github.com/user-attachments/assets/141e1449-9358-498d-8167-e53ed2707bcf)

![image](https://github.com/user-attachments/assets/384a07d9-9468-41d3-9729-9a070c5b0770)

**Solución:** El atributo contentDescription se establece con el texto "Agregar nuevo álbum", que describe la función del botón como "Agregar nuevo álbum". Ajusta este texto según el propósito específico de tu botón. Se añade el texto a strings.xml y se usa el recurso de cadena en el FloatingActionButton

### Missing contentDescription attribute on image

![image](https://github.com/user-attachments/assets/42b3446a-80d7-416b-aeab-aad991fcfd12)

**Solución:** Se añade una descripción a contentDescription utilizando @{album.name}, para que tome el nombre del álbum como descripción.

### Hardcoded string "Banner Vinilos", should use @string resource, Missing contentDescription attribute on image

![image](https://github.com/user-attachments/assets/83663e03-d278-4b87-a87e-e8ef730c49c7)

![image](https://github.com/user-attachments/assets/a1680dcd-d376-4270-8de3-64c33f21de35)

**Solución:** String hardcoded: Se mueve el texto "Banner Vinilos" a un recurso de cadena (strings.xml), de modo que se pueda reutilizarlo y traducirlo fácilmente. 
Falta de contentDescription en ImageView: Se añade un contentDescription para describir la imagen, lo que ayuda a la accesibilidad.

### Missing contentDescription attribute on image

![image](https://github.com/user-attachments/assets/24680ead-52de-45f9-8134-872d577b9f02)

**Solución:** Se define un recurso de cadena en res/values/strings.xml, luego se usa este recurso en el atributo contentDescription del FloatingActionButton

### Missing contentDescription attribute on image, Hardcoded string "Acerca de la app", should use @string resource

![image](https://github.com/user-attachments/assets/94e40d50-50cd-4546-a0a0-590f9a9ed056)

![image](https://github.com/user-attachments/assets/7f53f554-e8da-4cdf-956b-9e0c119b536d)

**Solución:** Se añade contentDescription a la ImageView, se convierte la cadena "Acerca de la app" en un recurso de cadena.

### Missing contentDescription attribute on image

![image](https://github.com/user-attachments/assets/c0839ce1-5d5d-4b44-892e-d73794771a83)

![image](https://github.com/user-attachments/assets/78bef72b-e9fb-4365-a701-a0f6cdd05bef)

**Solución:** Agregar un recurso de cadena para la descripción de la imagen, se aplica el recurso de cadena al contentDescription de ImageView.
          Convertir el texto del botón "Ver" en un recurso de cadena, y luego, actualiza el botón para que use el recurso.

### Invalid vector paths

![image](https://github.com/user-attachments/assets/5f014aad-c1c9-4dca-9b4b-a9012977fc99)

**Solución:** 
```-.27 por -0.27
-.28 por -0.28
-.59 por -0.59
-.79 por -0.79
.27 por 0.27
.28 por 0.28
.79 por 0.79
```
### It will always be more efficient to use more specific change events if you can. Rely on notifyDataSetChanged as a last resort.
![image](https://github.com/user-attachments/assets/5e5e4db0-9255-43e9-8076-31d38a655759)

![image](https://github.com/user-attachments/assets/4decb230-475a-47c0-8664-251dd4dd2891)

**Solución:** Se optimiza la actualización de elementos en un RecyclerView evitando el uso de notifyDataSetChanged(), que refresca toda la lista, y en su lugar utiliza métodos específicos como notifyItemRangeInserted, notifyItemRangeRemoved, y notifyItemChanged. Esto detecta si hay nuevos elementos, elementos eliminados o cambios individuales y actualiza solo las partes necesarias, mejorando el rendimiento y la animación de la lista.

### It will always be more efficient to use more specific change events if you can. Rely on 'notifyDataSetChanged' as a last resort.

![image](https://github.com/user-attachments/assets/60fc43a9-fa36-48b2-a0ad-b93c095eb9ba)

**Solución:** Function "updateAlbum" is never used, se procede a eliminar la función. 

### It will always be more efficient to use more specific change events if you can. Rely on notifyDataSetChanged as a last resort.

![image](https://github.com/user-attachments/assets/e2adb5b3-c29a-41c0-a190-f4467251981d)

![image](https://github.com/user-attachments/assets/6e89eb7b-cd58-4cbf-88e7-7537a4548fd8)

**Solución:** Se eliminó esta llamada de notifyDataSetChanged() en el Observer y se modificó el método updateTracks para que notifique cambios específicos (como inserciones, eliminaciones o modificaciones de items), mejorando así el rendimiento y la fluidez de las animaciones en la interfaz.

### It will always be more efficient to use more specific change events if you can. Rely on 'notifyDataSetChanged' as a last resort.

![image](https://github.com/user-attachments/assets/a1d5698a-504d-49aa-9538-9025e80c3134)

![image](https://github.com/user-attachments/assets/3871e5ad-7511-4b9e-a0ad-6c3f32519671)

**Solución:** Se mejora la eficiencia del adaptador CollectorsAdapter al reemplazar notifyDataSetChanged() con métodos específicos de RecyclerView

### It will always be more efficient to use more specific change events if you can. Rely on 'notifyDataSetChanged' as a last resort.

![image](https://github.com/user-attachments/assets/3053d0d6-4e16-46a1-8170-be0fc2f1e9c9)

![image](https://github.com/user-attachments/assets/c62c9aef-3803-4df3-84de-71b7833370ca)

**Solución:** Se usan métodos específicos de notificación (notifyItemInserted, notifyItemRemoved, etc.) para optimizar la actualización de un RecyclerView al manejar cambios en la lista de performers. 

### Harcoded text, should use a @string resource

![image](https://github.com/user-attachments/assets/737fc6f5-0b40-4bab-9ba7-9c41aec5f3bf)


**Solución:** Se define los textos a usar en el recurso @string y se los remplaza en los respectivos archivos.


### The resource appears to be unused

![image](https://github.com/user-attachments/assets/799feaac-765a-457c-baaa-f99dbfd540e4)

**Solución:** Se eliminaron los recursos que no están siendo utilizados y se marcó como de uso implícito a las advertencias en recursos como album_detail_fragment.xml, menu_main.xml, performer_detail_fragment.xml

## Inspección final tras 1er ciclo

![image](https://github.com/user-attachments/assets/362f7a82-f177-4bcd-a02c-350746bfdee9)

### **Antes de las Optimizaciones**:
- **Errores y Advertencias**:  
  - **7 errores** y **104 advertencias**.
  - Notable en "Correctness" con 26 advertencias y 7 errores.  
  - **Performance** presenta **37 advertencias**.

### **Después de las Optimizaciones**:
- **Errores Reducidos**:  
  - **Sin errores reportados**.
  - Advertencias reducidas a **67 advertencias**.  

### **Conclusiones**:
1. **Mejoras Evidentes**: 
   Se han eliminado todos los errores y se redujo significativamente el número de advertencias.
   
2. **Impacto en Desempeño y Usabilidad**: 
   La disminución de errores en "Correctness" y "Performance" asegura una mejor experiencia.

3. **Estrategia para Corrección**:
   Identificar la eliminación progresiva de advertencias restantes.