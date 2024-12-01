# Resultado de pruebas Sprint 3
## Pruebas de reconocimiento
### 1. Prueba aleatoria Monkey

#### Codigo ejecutado:

    adb shell monkey -p com.example.vinyls_jetpack_application -c android.intent.category.LAUNCHER --ignore-crashes --ignore-timeouts --monitor-native- 
    crashes 500

* adb shell monkey
Ejecuta la herramienta Monkey en el dispositivo conectado o emulador. Monkey genera eventos aleatorios en la aplicación para probar su robustez.

* -p com.example.vinyls_jetpack_application
Especifica el paquete de la aplicación objetivo. En este caso, la prueba solo se realiza en la aplicación com.example.vinyls_jetpack_application.

* -c android.intent.category.LAUNCHER
Indica que Monkey debe iniciar la aplicación como si fuera abierta desde el lanzador del sistema.

* --ignore-crashes
Ignora los errores por fallos en la aplicación (crashes) y continúa generando eventos.

* --ignore-timeouts
Ignora los errores de tiempo de espera y sigue ejecutando la prueba.

* --monitor-native-crashes
Monitorea fallos nativos (crashes a nivel de sistema o librerías nativas) y reporta esta información.

* 500
Indica el número de eventos aleatorios que Monkey generará. Los eventos pueden ser clics, toques, gestos, entradas de teclado, entre otros.

#### Log de resultados:
[Logs Monkey](logMonkey)

#### Video de la prueba:
[Video](https://uniandes-my.sharepoint.com/:v:/g/personal/f_lozanof_uniandes_edu_co/EaRr2IJwsmtLlaA3xGmDLJYBfp54fb1cYK7GeG1BWUE0Ww?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=pp3d0b)
### Pruebas exploratorias sistemática
Codigo:


    class RipperTest {

    @Test
    fun ripperTest() {
        val device = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation())

        // Obtener el contexto de la aplicación y crear un directorio para capturas
        val context = InstrumentationRegistry.getInstrumentation().targetContext
        val screenshotDir = File(context.filesDir, "test_screenshots")
        if (!screenshotDir.exists()) {
            screenshotDir.mkdirs()
        }

        // Abre la aplicación desde el launcher
        device.pressHome()
        val appIcon = device.findObject(UiSelector().description("Vinyls_Jetpack_Application"))
        if (appIcon.exists()) {
            appIcon.clickAndWaitForNewWindow()
        } else {
            println("No se encontró el icono de la aplicación. Finalizando prueba.")
            return
        }

        // Encuentra y recorre elementos interactivos
        val elementCount = 20 // Define un número más alto para exploración amplia
        for (i in 0 until elementCount) {
            try {
                val element = device.findObject(UiSelector().instance(i))
                if (element.exists() && element.isEnabled) {
                    println("Interactuando con el elemento: ${element.className}")

                    // Realiza la acción dependiendo del tipo de elemento
                    when {
                        element.className.contains("Button", ignoreCase = true) -> {
                            element.clickAndWaitForNewWindow()
                        }
                        element.className.contains("EditText", ignoreCase = true) -> {
                            element.text = "Texto de prueba"
                        }
                        else -> {
                            element.click()
                        }
                    }

                    // Captura de pantalla después de la interacción
                    val screenshot = File(screenshotDir, "ripper_test_step_$i.png")
                    device.takeScreenshot(screenshot)
                } else {
                    println("Elemento no interactivo o inexistente en la posición: $i")
                }
            } catch (e: Exception) {
                println("Error interactuando con el elemento: ${e.message}")
            }
        }

        // Captura final de la pantalla al terminar la exploración
        val finalScreenshot = File(screenshotDir, "ripper_test_final.png")
        device.takeScreenshot(finalScreenshot)

        println("Prueba de ripper testing completada. Las capturas de pantalla están en: ${screenshotDir.absolutePath}")
    }
    }


Resultado:

![image](https://github.com/user-attachments/assets/fa41bbc7-dbb5-4c59-be95-e501b993ff74)


## Pruebas e2e 
### Pruebas e2e HU06 - Detalle de coleccionistas

#### Test 1: `collectorsCatalogToFirstCollectorDetailTest`

#### Objetivo
Verificar que al navegar al catálogo de coleccionistas y seleccionar el primer coleccionista, se muestran correctamente los detalles del coleccionista en la siguiente pantalla.

#### Pasos del test
1. Navegar al catálogo de coleccionistas haciendo clic en el botón `selector_collectors`
2. Verificar que el `RecyclerView` de coleccionistas es visible y tiene al menos un elemento
3. Seleccionar el primer elemento del `RecyclerView` de coleccionistas
4. Verificar que los detalles del coleccionista (nombre, correo electrónico, teléfono) se muestran correctamente
5. Regresar al inicio haciendo clic en el botón `selector_home`
6. Verificar que hemos regresado a la pantalla de inicio, asegurándonos de que la imagen central (`central_image`) es visible

### Test 2: `collectorsCatalogToLastCollectorDetailTest`

#### Objetivo
Verificar que al navegar al catálogo de coleccionistas y seleccionar el último coleccionista, se muestran correctamente los detalles del coleccionista en la siguiente pantalla.

#### Pasos del test
1. Navegar al catálogo de coleccionistas haciendo clic en el botón `selector_collectors`
2. Verificar que el `RecyclerView` de coleccionistas es visible y tiene al menos un elemento
3. Obtener la última posición del `RecyclerView`
4. Seleccionar el último elemento del `RecyclerView` de coleccionistas
5. Verificar que los detalles del coleccionista (nombre, correo electrónico, teléfono) se muestran correctamente
6. Regresar al catálogo de coleccionistas haciendo clic en el botón `selector_collectors`
7. Verificar que hemos regresado al catálogo, asegurándonos de que el `RecyclerView` de coleccionistas es visible

#### Resultados

![image](https://github.com/user-attachments/assets/61f7addd-4e1c-4b45-8066-8f77640e2800)


---

## Resultado tests
![image](https://github.com/user-attachments/assets/99f515f7-7047-4b8c-8531-747228e913df)
![image](https://github.com/user-attachments/assets/45724710-d2a5-4a51-a02c-de0839fbd5e0)

