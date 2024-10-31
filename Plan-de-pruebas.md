## **1. Introducción**
   - **Objetivo del Plan de Pruebas**: Validar la correcta implementación y funcionamiento de la app mobile "Vinilos", asegurando que la arquitectura MVVM se implemente adecuadamente y que las funcionalidades clave se comporten como se espera.
   - **Alcance del Proyecto**: Evaluar la calidad del código utilizando análisis estático con Lint, verificar funcionalidades críticas mediante pruebas de reconocimiento, y realizar pruebas de flujo completo (E2E) usando Espresso.

## **2. Elementos a Probar**
   - **Características del Producto**:
     - Gestión y visualización de álbumes y tracks.
     - Interacción con colecciones y artistas.
     - Navegación en la aplicación.
   - **Requisitos Específicos**:
     - La app debe cumplir con las guías de diseño del patrón MVVM.
     - La app debe mantener un rendimiento óptimo sin errores críticos.
     - El manejo de errores debe ser adecuado y mostrar mensajes informativos al usuario.

## **3. Criterios de Aceptación**
   - **Inicio de Pruebas**: Las pruebas comenzarán una vez que las diferentes funcionalidad estén implementadas.
   - **Finalización de Pruebas**: Las pruebas se considerarán completas cuando todas las funcionalidades críticas hayan sido verificadas y no se encuentren errores.
   - **Criterios de Aceptación**: Se espera que todas las funcionalidades clave funcionen sin errores, y que la arquitectura MVVM esté correctamente implementada.

## **4. Estrategia de Pruebas**
   - **Técnicas de Pruebas**:
     - Análisis estático para revisar la calidad del código.
     - Pruebas de reconocimiento para asegurarse de que las funcionalidades básicas funcionen tras cualquier actualización.
     - Pruebas automatizadas E2E para simular escenarios reales de usuario.

## **5. Recursos**
   - **Herramientas**:
     - **Lint**: Para análisis estático.
     - **Falta definir**: Para pruebas de reconocimiento.
     - **Espresso**: Para pruebas E2E automatizadas.
     - **Android Studio**: Ambiente de desarrollo.
     - **GitHub Actions**: Para la integración continua y ejecución automatizada de pruebas.

## **6. Cronograma**

## **7. Riesgos y Mitigación**
   - **Riesgos Identificados**:
     - Código no optimizado puede generar problemas de rendimiento.
     - Fallos en la comunicación ViewModel-Vista debido a implementación inadecuada del patrón MVVM.
     - Problemas en la ejecución de pruebas E2E por dependencias externas.
   - **Planes de Mitigación**:
     - Realizar análisis estático periódico con Lint para identificar problemas de código temprano.
     - Asegurarse de que los ViewModels no tengan lógica de UI para mantener la separación correcta de responsabilidades.

## **8. Casos de Prueba**
   - **Análisis Estático con Lint**:
     - Correcto uso de convenciones y estándares de codificación.
     - Revisar posibles problemas de rendimiento y código no utilizado.
     - Verificar la correcta separación de responsabilidades en la arquitectura MVVM.
   - **Pruebas End-to-End con Espresso**:
     - **HU01 - Consultar catálogo de álbumes**
         - **Visualización de albumes**: Validar que los álbum muestren toda la información en la vista de lista de álbumes.
         - **Interacción con Álbumes**: Simular el scroll y selección de un álbum desde el catálogo, asegurando que el usuario puede visualizar más álbumes sin que la aplicación se ralentice o bloquee.
         - **Retorno a la Pantalla Principal**: Validar que el usuario pueda regresar sin inconvenientes a la pantalla principal tras consultar el catálogo.
      - **HU02 - Consultar la información detallada de un álbum**
         - **Navegación desde el Catálogo hasta el Detalle**: Simular la interacción completa en la que el usuario accede al catálogo, selecciona un álbum y visualiza la información detallada, asegurando que todos los elementos de la vista de detalle se muestran sin problemas.
         - **Navegación desde detalle de Álbum a catálogo**: Simular el flujo completo del usuario al ingresar a la aplicación: navega al catálogo de álbumes, selecciona un álbum para ver su detalle y luego regresa al catálogo.
         - **Retorno a la Pantalla Principal**: Validar que el usuario pueda regresar sin inconvenientes a la pantalla principal tras consultar la información detallada de un álbum.


## **9. Resultados**
   - **Herramientas de Seguimiento**: Utilización de **GitHub Issues** y **GitHub Projects** para el seguimiento de errores encontrados.
   - **Documentación de Resultados**:
     - Resultados de análisis estático se documentarán en reportes generados automáticamente por Lint.
     - Los resultados de las pruebas de reconocimiento y E2E serán registrados y documentados en **GitHub Actions**. (Revisar uso de GH Actions)
     - Los errores críticos serán revisados y corregidos.