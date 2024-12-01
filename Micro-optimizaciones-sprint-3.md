# **Micro optimizaciones sprint 3**

**1. Hardcoded text**

![image](https://github.com/user-attachments/assets/a83d4fa2-c819-4ba1-bc7e-65fe18ee39f4)

**Solución:** Reemplazamos las cadenas codificadas como "Correo electrónico:", "Teléfono:", "Comentarios:" y "Artistas favoritos:" con recursos de cadena de strings.xml.


**2. Unused resources  Unused resources make applications larger and slow down builds.**

![image](https://github.com/user-attachments/assets/28542fb1-cee9-4051-aeee-7d9f08e66127)

**Solución:** Se eliminan los recursos de color no utilizados para evitar el desorden.

**3. Unused schema declaration**

![image](https://github.com/user-attachments/assets/3330a040-8b42-450c-95f0-d2b86b234b63)

**Solución:** Se elimino el namespace tools que no se usaba, y se dejo el namespace app, que sí es necesario.
