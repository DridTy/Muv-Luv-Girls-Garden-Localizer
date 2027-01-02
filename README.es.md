<p align="center">
  <img src="assets/project-cover.png" alt="Muv-Luv Girls Garden Localizer — PT-BR / Español" width="460">
</p>

<p align="center">
  <a href="README.md"><img src="assets/pt.svg" alt="Português BR" width="150" height="36"></a>
  <a href="README.es.md"><img src="assets/es.svg" alt="Español" width="150" height="36"></a>
</p>

<h1 align="center">Muv-Luv Girls Garden Localizer</h1>

<p align="center">
  <strong>TRADUCCIÓN COMUNITARIA Y GRATUITA · PT-BR / ESPAÑOL · WINDOWS X64 · STEAM + PATCH X / EROLABS X</strong><br>
  <code>v3.0.3</code> <code>COBERTURA Y REVISIÓN PARCIALES</code>
</p>

<p align="center">
  <a href="https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/download/v3.0.3/MuvLuv-Girls-Garden-Localizer-v3.0.3-STEAM-EROLABS-PTBR-ES.zip"><strong>⬇ DESCARGAR v3.0.3 — ZIP COMPLETO (302 MiB)</strong></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/tag/v3.0.3">📦 NOTAS DE LA VERSIÓN</a>
  &nbsp;•&nbsp;
  <a href="https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/issues">💬 INFORMAR DE UN PROBLEMA</a>
</p>

Traducción comunitaria de **Muv-Luv Girls Garden** al **español y portugués brasileño**. El proyecto cubre partes de la interfaz, escenas de la historia, opciones y subtítulos de voz, incluidas las conversaciones de **TALK**. La cobertura y la revisión siguen en curso.

[Compatibilidad](#-versiones-compatibles) · [Instalación](#-cómo-instalar) · [Desactivar traducción automática](#-desactivar-la-traducción-automática)

## 🌸 Novedades de la versión 3.0.3

El Localizer incorpora un sistema de recuperación pensado para las actualizaciones oficiales de Muv-Luv Girls Garden.

### 🛠️ Reparación de menús

La edición de Steam incorpora un nuevo botón llamado **Reparar menús**, diseñado para solucionar problemas de interfaz provocados por incompatibilidades entre los archivos traducidos y las actualizaciones oficiales, incluidos conflictos de CRC.

La reparación permite restaurar los archivos originales de la interfaz y mantener el sistema de traducción en memoria en las versiones compatibles.

### 🛡️ Protección frente a las actualizaciones

Al detectar una versión incompatible, el launcher interrumpe la aplicación y orienta al usuario sobre cómo proceder.

El botón de reparación parpadea para facilitar su localización. Si la versión aún no es compatible, el launcher indicará cómo verificar la integridad de los archivos mediante Steam.

### 🌐 Traducción y compatibilidad

- Actualización de los archivos de traducción para Steam y Erolabs.
- Nuevas entradas de interfaz en portugués de Brasil y español.
- Conservación del traductor automático sin conexión.
- Recuperación de instalaciones anteriores compatibles.
- Mejoras en la identificación de archivos modificados.

> El sistema de recuperación ayuda a reducir los problemas tras las actualizaciones. Las nuevas compilaciones aún pueden requerir una actualización del Localizer.

## 🎮 Versiones compatibles

| Edición | Versión compatible |
| :--- | :--- |
| **Steam + Patch X** | Build 27665348 con el [Patch X oficial](https://discord.com/channels/1392439567293878282/1560208781613342812) instalado |
| **Erolabs X** | Windows 1.0.82 |

## ✨ Novedades de la v3.0.0

La versión 3.0.0 representa una de las mayores evoluciones del proyecto hasta la fecha, con cambios importantes en la interfaz, las actualizaciones y, sobre todo, en la forma de traducir los textos del juego.

Esta actualización también reúne las mejoras desarrolladas durante la versión 2.0.2.

### 🎨 Nuevo launcher

El launcher se ha rediseñado por completo.

- Nueva identidad visual con fondo personalizado.
- Interfaz oscura con detalles en turquesa y lila.
- Nuevo panel de actualizaciones.
- Panel dedicado a identificar el juego y los mods.
- Indicador de traducción activa, idioma instalado y fecha de aplicación.
- Mejor organización de los controles.
- Interfaz disponible en portugués y español.
- Mejor rendimiento al cambiar el tamaño de la ventana.
- Corrección de superposiciones de botones y elementos gráficos.

### 🧠 Nuevo sistema de traducción automática sin conexión

En versiones anteriores, la traducción automática de textos ausentes dependía de configurar un motor externo y modelos locales.

A partir de la versión 3.0.0, el paquete incluye el motor y los modelos necesarios para traducir textos adicionales directamente en el ordenador.

El sistema procesa internamente los componentes de texto del juego, sin depender de OCR ni de capturas de pantalla.

#### Características principales

- Traducción automática del inglés al portugués de Brasil y al español.
- Procesamiento local mediante la CPU.
- Funcionamiento en segundo plano.
- Caché persistente independiente por idioma.
- Reutilización de traducciones ya procesadas.
- Protección de variables, números y formato.
- Preservación de campos sensibles, como nombres de jugadores y mensajes de chat.
- Prioridad para las traducciones ya incluidas en el proyecto.

El sistema no requiere claves de API, suscripciones ni instalación manual de Python.

### 📚 Ampliación de las traducciones

Desde la versión 2.0.1, se han añadido nuevas entradas al diccionario de traducción.

| Contenido | Nuevas entradas |
|---|---:|
| Diálogos y narraciones | 682 |
| Subtítulos de voz | 117 |
| Opciones de diálogo | 70 |
| Respuestas | 16 |
| Publicaciones | 365 |
| Etiquetas de interfaz | 13 |
| **Total** | **1.263** |

Parte de estas traducciones se preparó automáticamente y sigue en proceso de revisión.

### 🖥️ Ampliación de la cobertura de la interfaz

El nuevo sistema también se diseñó para reconocer textos que antes permanecían en inglés. Entre los componentes contemplados se incluyen:

- Menús y botones.
- Perfiles de personajes.
- Descripciones de habilidades.
- Objetivos de misiones.
- Condiciones de desbloqueo.
- Eventos y desafíos.
- Descripciones de objetos.
- Diálogos y narraciones adicionales.
- Textos con valores dinámicos y numeración de fases.

#### 📊 Resultados de las pruebas

Durante el desarrollo se analizaron **27.859 textos únicos en inglés**, considerando el catálogo en inglés, los componentes de interfaz y las escenas disponibles localmente. Las pruebas utilizaron componentes de Unity y escenas reproducidas antes de iniciar sesión, en copias aisladas.

En las pruebas específicas de textos con traducciones pendientes se obtuvieron estos resultados:

| Idioma | Textos analizados | Con sustitución de palabras | Resultado |
|---|---:|---:|---:|
| 🇧🇷 Portugués (Brasil) | 1.864 | 1.520 | 81,5% |
| 🇪🇸 Español | 1.920 | 1.479 | 77,0% |

Estos porcentajes corresponden exclusivamente a la muestra de textos pendientes analizada. La cobertura total del juego sigue siendo desconocida y algunas sustituciones aún necesitan revisión.

El proyecto también recibió mejoras tras estudiar otras iniciativas de traducción de la comunidad, incluida la referencia rusa. La instalación funciona de manera independiente.

<details>
<summary>Historial: v2.0.1</summary>

- **Steam + Patch X oficial:** compatibilidad con la compilación **27401527**. Corrige los menús que dejaron de abrir tras la actualización del 15 de diciembre. **Aplicar** detecta los archivos de la traducción anterior y recupera la instalación antes de volver a aplicar el idioma.
- **Erolabs X:** compatibilidad con **Windows 1.0.81**. El Localizer usa el catálogo de su propia instalación, así que ambas ediciones pueden tener idiomas distintos en el mismo PC.
- **Actualización automática del Localizer:** al abrirse, busca versiones estables en GitHub, descarga la nueva versión en segundo plano y verifica el SHA-256.
- **Traducción automática de diálogos:** en las pruebas de esta versión, tradujo una línea fuera del paquete al español en Steam y al portugués brasileño en Erolabs. Es opcional y usa el perfil local de cada instalación.

</details>

## 🌸 Estado de la traducción

La v2.0.0 añadió **334 líneas de diálogo y fragmentos narrados en tres guiones**, incluidas dos escenas de **Rami**. Parte de esos textos aún está pendiente de revisión.

**v1.0 publicada el 28/11/2026.** Incluye menús, diálogos y contenidos seleccionados, con revisión de las pantallas y frases señaladas durante las pruebas.

| Contenido | Incluido en la v1.0, en cada idioma |
| :--- | :--- |
| Interfaz | Menús, ajustes, descripciones y avisos, con revisión puntual de etiquetas |
| Guiones seleccionados | **1.226 diálogos y fragmentos narrados** en 16 escenas, incluidos el prólogo y fragmentos de Meru’s Cooking |
| Voces, pantalla de inicio y TALK | **2.753 textos de subtítulos de voz** |
| Opciones de escenas | **1.563 opciones** |
| Tweety | **5.135 mensajes** y **390 respuestas** |
| Incursión en el Laberinto | **649 textos** de eventos y reliquias |
| Perfiles e información | Biografías, aficiones, títulos y descripciones seleccionados |

> **El proyecto sigue en traducción y revisión.** Parte de los textos utiliza traducción automática y todavía puede contener errores, términos inconsistentes o problemas de ajuste. Las cifras describen el contenido del paquete, no un porcentaje de todo el juego. Aún hay escenas, diálogos y textos en imágenes en el idioma original. Los nuevos contenidos del servidor pueden aparecer sin traducir.

Se han probado muestras de menús, diálogos, pantalla de inicio y TALK dentro del juego. El siguiente paso es continuar la revisión y ampliar los guiones cubiertos con ayuda de los comentarios de los jugadores.

## 🖥️ Conoce el instalador

<p align="center">
  <img src="https://github.com/user-attachments/assets/174fe7d3-69a1-42b2-849c-98ca75b4799c" alt="Launcher v3.0.0 en portugués, con selección de edición e idioma y traducción activa" width="1000">
</p>

*Captura de la v3.0.0. La interfaz también está disponible en español.*

- **Português (Brasil) / Español:** elige el idioma de la traducción.
- **Aplicar:** comprueba la compatibilidad, crea la copia de seguridad e instala los archivos.
- **Restaurar todo:** recupera los originales y desactiva la traducción, conservando el Patch X oficial.
- **Reparar menús (Steam):** restaura el catálogo y los paquetes originales, manteniendo la traducción en memoria si la compilación es compatible.
- **Actualizaciones:** consulta versiones estables y prepara la descarga en segundo plano.
- **Juego y mods:** muestra los detalles de la instalación y los mods detectados.
- **Indicador de traducción activa:** muestra el idioma instalado y la fecha de aplicación.
- **Tutorial del Patch X / Cómo descargar todo:** abre las instrucciones y la guía con capturas.
- **Abrir juego en Steam / Abrir Erolabs X:** inicia la edición seleccionada.

## 🚀 Cómo instalar

> **¿Los menús dejaron de abrir tras actualizar Steam?** Consulta [cómo recuperar los menús](#-actualizar-o-restaurar) antes de intentar usar **Descargar todo** dentro del juego.

1. En el juego, abre **Descargar todo / Download All**. Si hay contenido pendiente, espera a que termine la descarga. Si no hay datos para descargar, puedes continuar.
2. Cierra ambas ediciones del juego, extrae el ZIP completo de la v3.0.3 en una carpeta nueva y abre `MuvLuvGirlsGardenLocalizer.exe`.
3. Elige la edición y selecciona la carpeta que contiene el ejecutable del juego. En **Erolabs X**, es la carpeta donde extrajiste el ZIP oficial.
4. Elige **Português (Brasil)** o **Español**, pulsa **Aplicar** y espera la confirmación de que la traducción está activa.
5. Abre el juego y mantén el idioma en **English**.

Para volver a los archivos originales, cierra el juego y usa **Restaurar todo** en la misma carpeta. En Steam, si el Localizer detecta **Cockpit de Renari**, retira el mod antes de aplicar la traducción. El [Localizer v1.0.3](https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/tag/v1.0.3) admitía ese mod en la compilación de entonces.

**Extrae el ZIP completo.** El ejecutable, la configuración, el manifiesto, los archivos de traducción y el runtime deben permanecer juntos. Los archivos **Source code** que GitHub genera automáticamente no son el instalador.

## 📋 Requisitos y primer inicio

- **Windows de 64 bits y .NET Framework 4.8.** Si Windows solicita este componente, instala el **Runtime** desde la [página oficial de Microsoft](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48).
- **Edición compatible y recursos internos descargados.** En Steam es obligatorio el Patch X oficial.
- Espacio libre para extraer el paquete (~302 MiB de descarga), los modelos locales y la copia de seguridad de los archivos originales.
- Internet en el primer inicio: el cargador puede descargar bibliotecas de apoyo de Unity y generar los archivos necesarios. Espera a que termine; en equipos menos potentes, la preparación puede tardar **más de tres minutos**.

**No necesitas Python, Visual Studio, el SDK de .NET, cockpit ni mods externos.** El cargador y el runtime utilizados por la traducción vienen incluidos en el ZIP.

## 🔄 Actualizar o restaurar

**En Steam, si una actualización bloquea los menús o provoca errores de traducción:**

1. Cierra el juego y abre el Localizer v3.0.3. Selecciona **Steam + Patch X** y comprueba la carpeta del juego.
2. Pulsa **Reparar menús** y sigue las indicaciones. En una compilación compatible, se recuperan el catálogo y los paquetes originales de la interfaz, conservando la traducción en memoria; la comprobación CRC sigue activa. Algunos textos pueden aparecer en inglés.
3. Para volver a la traducción completa, usa **Aplicar** con el juego cerrado. El launcher detecta las copias de seguridad anteriores compatibles y conserva los nuevos archivos de Steam.
4. Si quieres jugar en inglés o los menús no permiten acceder a **Download All**, usa **Restaurar todo** en la v3.0.3; después completa las descargas internas y cierra el juego antes de aplicar de nuevo.

> **Compilación desconocida o incompatible:** no fuerces la aplicación. Sigue la indicación de verificar la integridad de los archivos en Steam, comprueba el Patch X oficial y espera una versión compatible. Conserva las copias de seguridad.

**Si vienes de la v2.0.1 o anterior**, descarga el [ZIP completo de la v3.0.3](https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/download/v3.0.3/MuvLuv-Girls-Garden-Localizer-v3.0.3-STEAM-EROLABS-PTBR-ES.zip), extráelo en una carpeta nueva y sigue los pasos de instalación anteriores. No es necesario instalar la v2.0.2 antes.

El launcher consulta automáticamente las versiones estables en GitHub y descarga los paquetes compatibles en segundo plano. Verifica el SHA-256, prepara la nueva versión en una carpeta separada y conserva la anterior si se interrumpe la descarga. Cuando esté lista, pulsa **Abrir versión nueva** o vuelve a abrir el mismo ejecutable o acceso directo. **Actualizar el launcher no actualiza la traducción instalada:** cierra el juego y pulsa **Aplicar**.

Para deshacer los cambios, cierra el juego y pulsa **Restaurar todo**. **Conserva la copia de seguridad creada por el instalador** mientras la traducción esté aplicada. Si una instalación de la traducción está incompleta, restaura y vuelve a aplicar desde una extracción completa.

Si el juego se actualiza y el instalador indica una incompatibilidad, consulta las [versiones del proyecto](https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases). Vuelve a consultar **Download All** después de actualizar el juego.

## 🛡️ Compatibilidad y seguridad de la instalación

Se han conservado los mecanismos de protección desarrollados en las versiones anteriores.

- Comprobación de la versión del juego antes de la instalación.
- Identificación de archivos incompatibles.
- Detección de instalaciones anteriores.
- Recuperación de archivos originales compatibles.
- Conservación de las copias de seguridad.
- Identificación de otros mods instalados.
- Configuraciones separadas para Steam y Erolabs.

Si vas a mover el juego, restaura antes y vuelve a aplicar en la nueva carpeta.

## ⚙️ Desactivar la traducción automática

Si prefieres utilizar únicamente las traducciones incluidas en el diccionario, cierra el juego y crea un archivo vacío llamado `desativar-auto.txt` dentro de esta carpeta del juego:

```text
.DridTy_GG_Native\BepInEx\plugins\DridTy.GirlsGarden
```

Para reactivarla, elimina el archivo y reinicia el juego. Las respuestas se guardan por idioma en `.DridTy_GG_Native/Auto300`. Se conserva el perfil antiguo, pero ya no se utiliza.

## ⚠️ Observaciones importantes

- La traducción sigue en desarrollo.
- Los textos nuevos pueden permanecer en inglés durante unos segundos o hasta la próxima vez que se muestren.
- Las traducciones automáticas pueden contener errores de contexto, género o terminología. Comprueba los datos de compra en el idioma original.
- Los textos integrados en imágenes pueden seguir en el idioma original.
- El procesamiento automático puede aumentar el consumo de CPU y memoria.
- La preparación inicial puede tardar más de tres minutos en equipos menos potentes.
- La instalación inicial puede requerir conexión para obtener bibliotecas de Unity.
- Las futuras actualizaciones del juego pueden requerir nuevas adaptaciones del Localizer.

## ✅ Pruebas y archivos de la versión

Las pruebas históricas del [paquete v3.0.0](https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/tag/v3.0.0), registradas en `TESTES.json`, se realizaron antes de iniciar sesión en copias aisladas de Windows, con ambos idiomas y ambas ediciones. Incluyen instalación, comprobación de archivos, reproducción de escenas y restauración. `COBERTURA.json` detalla la muestra de textos y las variantes numéricas. No equivalen a una evaluación visual de todas las pantallas ni a una validación completa dentro del juego.

En las pruebas documentadas de la v1.0, la instalación en español y portugués, el cambio de idioma, la restauración, la actualización desde versiones anteriores y **diez escenarios de fallo** superaron las pruebas en copias aisladas. También se probó la primera generación de archivos de apoyo sin Python ni SDK en el entorno de ejecución. Estas pruebas no sustituyen una validación en un Windows recién instalado ni la revisión completa dentro del juego.

Las notas de la v1.0.8 registran pruebas de recuperación de la instalación de Steam, reaplicación en ambos idiomas y restauración de los archivos originales de la compilación **27082494**. La revisión completa dentro del juego sigue en curso.

El [archivo SHA-256 de la v3.0.3](https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/download/v3.0.3/MuvLuv-Girls-Garden-Localizer-v3.0.3-STEAM-EROLABS-PTBR-ES.zip.sha256) permite comprobar la integridad de la descarga.

SHA-256 (ZIP): `761e35adf706677af4ff9d5973b68026ec4efdb0b05529365b1905fd1e57902b`

## 💬 Ayuda a mejorar

[Envía un informe en GitHub](https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/issues) con el idioma, la versión del instalador, el nombre de la escena o menú y una captura o la frase exacta. Indica si ocurrió después de actualizar el juego o la traducción. También se agradecen sugerencias de traducción; no incluyas contraseñas ni datos de acceso.

## ❤️ Créditos

Proyecto e identidad visual por [DridTy](https://github.com/DridTy). Gracias a quienes prueban, envían capturas y ayudan con la revisión.

El paquete utiliza [BepInEx](https://github.com/BepInEx/BepInEx) y [UnityDoorstop](https://github.com/NeighTools/UnityDoorstop). El punto de traducción de las voces y el ajuste de fuente se adaptaron de [MLGG-EnTL, de sorakee](https://github.com/sorakee/MLGG-EnTL), bajo licencia MIT. La distribución incluye los avisos y las licencias.

<p align="center">
  <strong>Proyecto comunitario, independiente y no oficial.</strong><br>
  Muv-Luv Girls Garden, sus personajes y sus recursos originales pertenecen a sus respectivos titulares.
</p>

## ❤️ Apoya el proyecto

El proyecto se desarrolla de forma independiente y se ofrece gratuitamente a la comunidad. Si te gusta el trabajo y deseas apoyar el desarrollo de nuevas traducciones, puedes contribuir en [Ko-fi](https://ko-fi.com/dridty).

¡Gracias a quienes acompañan, prueban, informan de problemas y ayudan a mejorar el proyecto!

**DridTy Traducciones: haciendo los juegos más accesibles a nuestra comunidad.**

<p align="center">
  <a href="https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/latest">⬇ Versión más reciente</a>
  &nbsp;•&nbsp;
  <a href="https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases">📦 Todas las versiones</a>
  &nbsp;•&nbsp;
  <a href="https://ko-fi.com/dridty">☕ Apoya en Ko-fi</a>
</p>
