# Welcome to the scaffolding_android_main wiki!

### Este repositorio tiene la finalidad de ser una base para proyectos a realizar, en sí es algo muy parecido a lo que Android Studio genera cuando se crea un proyecto desde cero, el detalle con este repo es que brinda todas las configuraciones previas necesarias para poder enfocarse netamente en el desarrollo.
### Algunas de las configuracion previas son:
* Kotlin DSL.
* Estructura MVVM.
* Configuracion de Github Actions.
* Configuracion de NDK para agregar api_keys en el proyecto.
* Configuracion de maven para obtener librerias publicas o privadas.
* Soporte para SonarQube.
* Soporte para Jacoco.
* Modulos de inyeccion comunes para acceder a ws.
* Archivo Dependencies como submodule.
* BuildType configurado para 3 ambientes (release, wa, debug).
* Detekt para realizar el analisis de estrutura de codigo.
* Ktlin para realizar el formato del codigo.
* Ejemplo de test.

### Los pasos para hacer uso del repo son:
* Paso1: Crear repositorio en Github de tipo template.
* Paso2: Ubicarse en el proyecto y ejecutar: `git submodule init` / `git submodule update`.
* Paso3: Crear la rama develop `git checkout -b develop`.
* Paso4: Abrir el proyecto en AndroidStudio.
* Paso5: Cambiar la estructura de android a proyecto y modificar el nombre del package `app/src/main/java/com.hacybeyer.main` de acuerdo al proyecto.
* Paso6: Modificar los archivos `ConfigureApp.kt` y `README.md` correspondientes al proyecto.
* Paso7: Cerrar el proyecto y volverlo abrir.
* Paso8: Regresar a la vista tipo Android y crear algun activity para refrescar los recursos con el nuevo package.
* Paso9: Revisar los test y ejecutarlos para verificar que todo este ok.
* Paso10: Realizar commit, subir el codigo y listo!.

Aquí comparto el [video](https://drive.google.com/file/d/1lxerBvRyyvEfvVgcugAiG01jiy85n-pW/view?usp=sharing).