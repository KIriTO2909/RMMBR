# RMMBR - Minimal Android project (Kotlin + Compose)

Este proyecto es un **esqueleto funcional** de la app RMMBR (modo oscuro profundo, icono campana).
Incluye configuración mínima para Jetpack Compose, Room y WorkManager en `app/build.gradle.kts`.

## Qué contiene
- Código base en `app/src/main/kotlin/com/rmmbr/app`
- Icono minimalista (`ic_bell.xml`)
- Tema oscuro (#121212)
- Gradle files: `build.gradle.kts` (root y app) y `settings.gradle.kts`

## Próximos pasos (subir a GitHub y compilar con Actions)
1. Crea un repositorio nuevo en GitHub (público o privado).
2. Sube **todo** el contenido de esta carpeta al repo (no subas el zip).
3. Añade el workflow de GitHub Actions (te daré el `.yml` en el siguiente mensaje).
4. Al hacer push, GitHub ejecutará Actions y generará el APK en Artifacts.

## Compilar localmente (opcional)
1. Abre Android Studio.
2. File > Open > selecciona la carpeta donde descomprimiste el proyecto.
3. Espera a que sincronice (puede descargar dependencias).
4. Conecta tu teléfono (depuración USB) o usa un emulador.
5. Run ▶ en Android Studio para instalar el APK.

---
Si quieres, ahora te paso el workflow `.yml` listo para GitHub Actions y las instrucciones PRECISAS (con capturas pequeñas) para crear el repo y obtener el APK.
