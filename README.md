# HyperOS Gym

## Instalación rápida

### [↓ Descargar instalador para Windows x64 (.exe)](https://github.com/VibeOpenDev/HyperOS-Gym-Open/releases/download/v1.6.2-beta.2/HyperOS-Gym-Setup-v1.6.2-escritorio.1-x64.exe)

**1.6.2-escritorio.1 · beta sin firma digital.** Abre el instalador y sigue el asistente. No necesitas Node.js.

### [↓ Descargar APK firmado para Android](https://github.com/VibeOpenDev/HyperOS-Gym-Open/releases/download/v1.6.2-beta.2/HyperOS-Gym-Public-1.6.2-beta.2.apk)

**1.6.2-beta.2.** Abre el APK desde tu teléfono para instalarlo.

[Ver las descargas y las huellas SHA-256](https://github.com/VibeOpenDev/HyperOS-Gym-Open/releases/tag/v1.6.2-beta.2)

Planifica rutinas de fuerza e hipertrofia, registra tus series y consulta tu progreso en una app gratuita para navegador y Android.

[Instalación rápida](#instalación-rápida) · [Código fuente para PC](#código-fuente-para-pc-zip)

## Qué puedes hacer

| Área | Funciones |
| --- | --- |
| Entrenamiento | Registra series, carga, repeticiones y RIR. Usa el temporizador de descanso y consulta cargas anteriores. |
| Rutina actual | Planifica días de entrenamiento, abre tu rutina activa y elige la sesión que quieres iniciar. Explora el catálogo por ejercicio o músculo. |
| Historial | Consulta sesiones anteriores, volumen, fuerza estimada y medidas corporales. |
| Referencias | Guarda referencias disponibles para consultarlas sin conexión y añade fotos o vídeos propios a ejercicios. |

**En esta beta**, puedes elegir qué sesión iniciar. La sesión conserva los ejercicios elegidos y se guarda con la fecha local en que empezó.

## Flujo de uso

~~~mermaid
flowchart LR
    A[Crear o elegir rutina] --> B[Elegir la sesión]
    B --> C[Registrar series y descansos]
    C --> D[Guardar entrenamiento]
    D --> E[Consultar historial y métricas]
    E --> F[Exportar respaldo si lo necesitas]
~~~

Por ejemplo, registra una serie ficticia de **8 repeticiones con 40 kg y RIR 2**. RIR 2 significa que calculas que te quedaban dos repeticiones en reserva.

## Instalación y recomendaciones

### Código fuente para PC (ZIP)

[Descargar ZIP de código fuente para PC](https://github.com/VibeOpenDev/HyperOS-Gym-Open/archive/refs/tags/v1.6.2-beta.2.zip)

1. Instala Node.js 22 o posterior y usa un navegador moderno.
2. Descarga y descomprime el ZIP.
3. Abre una terminal en la carpeta que contiene `package.json` y ejecuta:

~~~bash
npm ci
npm run dev
~~~

4. Abre la dirección que indica Vite y deja la terminal abierta mientras uses la app.

Usa el mismo perfil y la misma dirección del navegador al volver a abrirla. La app guarda sus datos en el almacenamiento de ese navegador.

### Android

1. Descarga el APK desde el enlace oficial de esta página.
2. Abre el archivo y sigue el diálogo de instalación de Android.
3. Abre HyperOS Gym y elige o crea una rutina.

Antes de desinstalar o cambiar de edición, exporta un respaldo. Haz la primera sesión con datos ficticios si quieres familiarizarte con el flujo.

## Datos y privacidad

Usar la app es gratis. Las rutinas, medidas y entrenamientos se guardan en tu dispositivo. Puedes exportar e importar un respaldo JSON en **Ajustes → Datos**. Guarda el archivo en un lugar privado y conserva por separado las fotos y vídeos personales, que quedan fuera del JSON.

La descarga inicial de referencias requiere conexión y depende de los recursos disponibles. Las fuentes remotas y los enlaces multimedia personalizados pueden conectarse con sus proveedores.

## Tecnologías

- **Interfaz y gráficos** — React, TypeScript, Tailwind CSS y Recharts.
- **Web y PWA** — Vite y Workbox.
- **Datos locales** — IndexedDB con Dexie y Cache Storage.
- **Android** — Capacitor, Java, XML y Gradle.

## Reportes y contribuciones

Si encuentras un error o tienes una idea, abre una [incidencia](https://github.com/VibeOpenDev/HyperOS-Gym-Open/issues). Indica la versión, la plataforma y qué ocurrió. Si puedes, incluye pasos con datos ficticios.

Para proponer un cambio, crea una rama corta y abre un pull request con el motivo y las comprobaciones realizadas. Consulta la [guía de contribución](CONTRIBUTING.md) y la [política de seguridad](SECURITY.md) para conocer el alcance y los datos que conviene incluir. Si encuentras una vulnerabilidad, usa el [formulario privado de GitHub](https://github.com/VibeOpenDev/HyperOS-Gym-Open/security/advisories/new).

## Licencia y créditos

El código propio se distribuye bajo [MIT](LICENSE). Puedes usarlo, modificarlo y redistribuirlo bajo los términos de esa licencia.

- **MuscleMap**, de Melih Colpan, se usó como base del mapa anatómico. [Proyecto](https://github.com/melihcolpan/MuscleMap)
- **Free Exercise DB** figura como fuente de datos del catálogo. La edición distribuida excluye sus fotografías. [Proyecto](https://github.com/yuhonas/free-exercise-db)
- **exercises-dataset** se acredita como referencia de datos. Los medios de Gym visual tienen condiciones propias. [Proyecto](https://github.com/hasaneyldrm/exercises-dataset)

Consulta [los avisos de terceros](THIRD_PARTY_NOTICES.txt) para las atribuciones y condiciones completas.
