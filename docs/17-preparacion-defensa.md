# 17 · Preparación de la defensa

> **Cómo usar este documento.** Parte 1: las preguntas de la **hoja de evaluación**, una por una, en su orden. Para cada una: **qué comprueban**, **qué decir** (corto), **qué enseñar** en el móvil, **dónde está** en el código y **posibles repreguntas**. Los recuadros **Kotlin** explican el trozo de lenguaje que aparece en esa respuesta. **Parte 2**: las preguntas propias (código, Kotlin, parser, 3D, seguridad…) para el *«explica tu código»*. **Parte 3**: las del equipo (proceso, reparto, uso de IA), el **guion de demostración**, el plan B y cómo entrenar.
>
> Leyenda: ✅ cumplido · ⚠️ riesgo o algo que falta · 🎯 qué enseñar.

## Índice

- [Antes de la defensa: lista de comprobación](#antes-de-la-defensa-lista-de-comprobación)
- [Parte 1 · La hoja de evaluación](#parte-1--la-hoja-de-evaluación)
  - [1. Requisitos previos](#1-requisitos-previos) · [2. Icono y *launch screen*](#2-icono-y-launch-screen) · [3. Compilación y maquetación](#3-compilación-y-maquetación)
  - [4. Biometría](#4-biometría) · [5. Fallo de la biometría](#5-fallo-de-la-biometría) · [6. Seguridad de las contraseñas](#6-seguridad-de-las-contraseñas) · [7. Sin biometría](#7-sin-biometría) · [8. Seguridad: siempre el login](#8-seguridad-siempre-el-login)
  - [9. Lista](#9-lista) · [10. Búsqueda](#10-búsqueda) · [11. Fallo de carga](#11-fallo-de-carga) · [12. Indicador de carga](#12-indicador-de-carga)
  - [13. Render 3D](#13-render-3d) · [14. Bolas y varillas, CPK](#14-bolas-y-varillas-cpk) · [15. Gestos y ficha del átomo](#15-gestos-y-ficha-del-átomo) · [16. Compartir y guardar](#16-compartir-y-guardar)
  - [17. Bonus: modelos de visualización](#17-bonus-modelos-de-visualización) · [18. Bonus adicionales (0–5)](#18-bonus-adicionales-05)
- [Parte 2 · Preguntas propias](#parte-2--preguntas-propias): [P2.1 recorrido](#p21-el-recorrido-de-dos-minutos) · [P2.2 mapa](#p22-el-mapa-del-código) · [P2.3 Kotlin](#p23-kotlin-en-quince-conceptos) · [P2.4 parser](#p24-el-parser-de-cif) · [P2.5 geometría](#p25-la-geometría-del-3d) · [P2.6 escena](#p26-la-escena-sceneview-filament-toques-y-fps) · [P2.7 seguridad](#p27-cuentas-huella-y-bloqueo-la-seguridad-a-fondo) · [P2.8 red](#p28-red-caché-y-errores) · [P2.9 pruebas](#p29-pruebas) · [P2.10 alternativas](#p210-por-qué-x-y-no-y-alternativas) · [P2.11 sin comprobar](#p211-lo-que-no-está-comprobado) · [P2.12 ejercicios](#p212-ejercicios-de-lee-este-código)
- [Parte 3 · Preguntas del equipo](#parte-3--preguntas-del-equipo): [P3.1 cómo trabajamos](#p31-cómo-habéis-trabajado-y-el-uso-de-herramientas-de-ia) · [P3.2 reparto](#p32-el-reparto-en-pareja) · [P3.3 proceso](#p33-el-proceso-lo-que-se-hizo-y-en-qué-orden) · [P3.4 fallos](#p34-lo-que-salió-mal-y-cómo-se-arregló) · [P3.5 visión](#p35-preguntas-de-visión) · [P3.6 guion de demo](#p36-guion-de-demostración-en-el-a33) · [P3.7 plan B](#p37-plan-b-si-algo-falla-delante-del-evaluador) · [P3.8 inglés](#p38-si-piden-la-defensa-en-inglés) · [P3.9 entrenar](#p39-cómo-entrenar)

---

## Antes de la defensa: lista de comprobación

| # | Qué | Por qué |
|---|-----|---------|
| 1 | **Guardar en la galería** probado en el A33 (SHARE → Save to gallery → álbum «Swifty Proteins») | Punto 16 es **obligatorio** (documento 18) |
| 2 | Compilar en el ordenador donde se va a defender (`./gradlew assembleDebug`) | Punto 3: si no compila, la evaluación **se para** |
| 3 | Un **emulador** creado y probado (Android Studio → Device Manager) | Punto 3 dice «launches the simulator»; el 1 pide además el móvil real |
| 4 | El A33 cargado, con **huella** registrada, la app instalada y **una cuenta creada** | Puntos 4, 5, 7, 8 |
| 5 | Saber poner el **modo avión** y abrir un ligando **nunca abierto** | Punto 11 (la caché abre sin red los ya vistos) |
| 6 | Volumen a media altura o modo silencio, según la sala | Los sonidos (documento 14) |
| 7 | La **release** instalada en el A33 (`assembleRelease`, documento 27) y una cuenta creada en ella | Más fluida que la debug: el FPS que se enseña es el real |
| 8 | El repositorio del **campus** compila en una copia limpia (`git clone` + `./gradlew :app:testDebugUnitTest :app:assembleDebug`) | Lo que se evalúa es ese repositorio (documento 27, §9) |

---

# Parte 1 · La hoja de evaluación

## 1. Requisitos previos

> *Git; el estudiante explica su código; Swift/Xcode o Android SDK actual; datos `.cif` de RCSB; probado en un dispositivo real. Si algo falla, la evaluación se para.*

**Qué decir.**
- **Repositorio:** `github.com/Knowledge82/swifty-proteins` (el de entrega del campus es una instantánea, ver Parte 3, §P3.1).
- **Plataforma:** Android **nativo** en **Kotlin**. `compileSdk` y `targetSdk` **37** (lo último), `minSdk` 24 (Android 7.0). Gradle con AGP 9.4.1, Kotlin 2.4.21. Interfaz en **Jetpack Compose**, 3D con **SceneView 4.69.4** sobre **Filament** (el motor de Google).
- **Datos:** `https://files.rcsb.org/ligands/view/{ID}.cif`, exactamente la URL del enunciado (`LigandRepository.DEFAULT_BASE_URL`).
- **Dispositivo real:** Samsung **Galaxy A33** (con lector de huella).

🎯 Abrir la app en el A33.

⚠️ **«No cheating: the student can explain their code»** no se enseña: se **demuestra** contestando. Es lo que prepara la **Parte 2** (el mapa del código, Kotlin, parser, 3D, seguridad y ejercicios de «lee este código») y lo delicado de contar cómo se trabajó está en la **Parte 3, §P3.1**.

**Si preguntan…**
- *¿Por qué Kotlin y no Swift?* El enunciado permite Android; Kotlin es el lenguaje oficial de Android desde 2019.
- *¿Por qué `.cif`?* Es el formato de referencia del enunciado y el que RCSB publica para cada ligando (diccionario CCD).

## 2. Icono y *launch screen*

> *Icono en la pantalla de inicio y una pantalla de lanzamiento visible al menos 1 segundo.*

**Qué decir.**
- **Icono adaptativo** (Android 8+): dos capas, fondo y primer plano, en todas las densidades (`mipmap-mdpi` … `xxxhdpi`), más una versión **monocroma** para los iconos temáticos de Android 13. Para Android 7 hay PNG clásicos.
- ***Launch screen***: la **pantalla de arranque del cogitador** (`BootScreen`), **4,2 s**: líneas de consola, una barra de progreso y «> DONE». Se puede saltar con un toque, pero **solo pasado 1 s**: el mínimo de la hoja se cumple siempre.
- La ***splash* del sistema** (obligatoria desde Android 12) existe, pero es **invisible**: mismo color de fondo e icono transparente. Si se viera, saldrían dos logotipos seguidos.

🎯 Cerrar la app desde Recientes, tocar el icono: arranque completo con sonido.

**Dónde.** `ui/BootScreen.kt`, `boot/BootSequence.kt` (los tiempos, con pruebas), `res/mipmap-*`, `res/values/themes.xml`. Documentos 07b, 08c, 08d.

**Si preguntan…** *¿Por qué no usar la splash del sistema para el segundo?* Desde Android 12 la splash del sistema dura lo que tarda la app en dibujar su primer fotograma: retenerla a propósito va contra las guías de Android y solo puede mostrar un icono. Una pantalla propia puede durar lo que queramos y contar algo.

## 3. Compilación y maquetación

> *Compila, usa técnicas modernas de maquetación, arranca en el simulador. Si no, se para.*

**Qué decir.**
- **Compila** con `./gradlew assembleDebug` (o ▶ en Android Studio). **632** pruebas automáticas: `./gradlew testDebugUnitTest`.
- **Maquetación moderna: Jetpack Compose**, la forma **declarativa** de hacer interfaces en Android (la que Google recomienda hoy). En vez de XML con `ConstraintLayout`, la interfaz se **describe** con funciones: `Column` (vertical), `Row` (horizontal), `Box` (superpuesto), `Modifier.weight(1f)` (reparte el espacio sobrante), `fillMaxWidth()`, etc. Se adapta a cualquier tamaño de pantalla y a la rotación.
- En Android el «simulador» se llama **emulador**.

🎯 Girar el móvil en la lista y en la molécula: todo se recoloca y **nada se pierde** (búsqueda, selección, modelo).

> **Kotlin / Compose.** Una función con `@Composable` **dibuja** una parte de la pantalla. Cuando cambia un dato que lee (un *state*), Compose la vuelve a ejecutar (**recomposición**) y solo se redibuja lo que cambió.
> ```kotlin
> Row(verticalAlignment = Alignment.CenterVertically) {   // en fila, centrados en vertical
>     BackKey(onClick = onBack)                           // 48 dp
>     Column(modifier = Modifier.weight(1f)) { … }        // ocupa todo lo que sobra
>     ConsoleKey(text = "SHARE", …)
> }
> ```

**Si preguntan…** *¿Dónde está el `ConstraintLayout`?* No hace falta: en Compose las filas, columnas y `weight` cubren lo mismo, y hay un `ConstraintLayout` para Compose si se necesitara.

## 4. Biometría

> *Crear una cuenta e iniciar sesión con biometría (BiometricPrompt en Android). Tras el éxito, se carga la vista siguiente.*

**Qué decir.**
1. **Crear cuenta**: nombre (3–20 caracteres, minúsculas, cifras, `_.-`) y contraseña (8–64, con letra y cifra, sin contener el nombre). Los requisitos se ven **en vivo** mientras se escribe.
2. Al crearla, la app **ofrece activar la huella** para esa cuenta (voluntario, por cuenta).
3. En el inicio de sesión aparece el botón de **huella**: abre el **`BiometricPrompt`** del sistema (biblioteca `androidx.biometric` 1.4).
4. Éxito → la **lista** de ligandos.

**El detalle de seguridad** (lo que distingue una huella «de verdad»): se exige biometría **Clase 3** (fuerte) y un **`CryptoObject`**. El éxito no es un `true` que cualquiera podría falsificar: la huella **desbloquea una clave del Keystore** que descifra un *token* de esa cuenta. Sin huella válida, la clave no se puede usar. Si cambian las huellas del móvil, la clave **se invalida sola** (`setInvalidatedByBiometricEnrollment`) y hay que volver a activarla con la contraseña.

🎯 Crear una cuenta nueva → aceptar la huella → bloquear (Home y volver) → entrar con la huella → lista.

**Dónde.** `auth/AuthController.kt` (todas las reglas, probadas), `auth/AndroidSecurity.kt` (Keystore, `Cipher`), `MainActivity.kt` (`registerForAuthenticationResult`), `ui/AuthScreens.kt`. Documentos 05 y 05a.

**Si preguntan…**
- *¿La huella se guarda en la app?* **No.** La huella nunca sale del sensor ni del hardware seguro del móvil; la app solo recibe «sí» o «no» (y, con `CryptoObject`, el uso de una clave).
- *¿Y Face ID?* En Android es «biometría»: la cara también vale si el móvil la tiene como **Clase 3**. El A33 solo tiene huella de clase fuerte.

## 5. Fallo de la biometría

> *Si la biometría falla, un popup avisa del fallo.*

**Qué decir.**
- **Un dedo que no coincide:** el propio diálogo del sistema dice «No reconocido» y deja reintentar (así funciona `BiometricPrompt`: los fallos sueltos no cierran el diálogo).
- **Cuando el intento termina en error**, la app enseña **su** popup: «Too Many Attempts» (5 fallos: bloqueo de 30 s), «Biometrics Locked» (bloqueo permanente: hay que desbloquear el móvil con PIN), «Time Out», «Sensor Unavailable», «Fingerprints Changed», o «Authentication Failed» para cualquier otro.
- **Cancelar a propósito** (botón «Use password» o Atrás) **no** es un fallo: no sale popup, se queda el formulario.

🎯 Poner un dedo no registrado **5 veces**: popup «Too Many Attempts». (Después la huella queda bloqueada 30 s: hacerlo **al final** de la parte de biometría.)

⚠️ **Riesgo:** un evaluador que espere «un popup **nuestro** tras **un** fallo» verá el «No reconocido» del sistema dentro de su diálogo. Explicar que ese ES el aviso de fallo de Android, y enseñar el popup propio con los 5 intentos.

**Dónde.** `auth/BiometricText.kt` (los textos y cuándo hay popup, probados).

## 6. Seguridad de las contraseñas

> *Cómo se guardan; nunca en claro; hash adecuado o almacén seguro (KeyStore, bcrypt…).*

**Qué decir.** Hacemos **las dos cosas** que nombra la hoja:
1. **Hash Argon2id** (Bouncy Castle), el ganador de la Password Hashing Competition y el primero que recomienda OWASP. Parámetros de OWASP: **19 MiB** de memoria, **2** pasadas, paralelismo 1, **sal aleatoria de 16 bytes por cuenta**, hash de 32 bytes. Se guarda el hash, la sal y los parámetros; **nunca** la contraseña.
2. **El fichero de cuentas está cifrado** con **AES-256-GCM** y una clave que vive en el **Android Keystore** (no se puede sacar del móvil). Está en `noBackupFilesDir`: fuera de las copias en la nube.

Detalles que suman: la comparación del hash es de **tiempo constante** (no revela cuántos bytes coinciden); la contraseña se borra del estado nada más usarla; tras 5 fallos, freno de 30 s que se duplica hasta 5 minutos; el mensaje de error es **el mismo** para «no existe» y «contraseña mala» (no revela qué cuentas hay).

**Dónde.** `auth/PasswordHasher.kt` (con el vector de prueba oficial del RFC 9106), `auth/AccountStore.kt`, `auth/Policies.kt`. Documento 05.

**Si preguntan…**
- *¿Por qué no SHA-256?* Es **rápido**: una tarjeta gráfica prueba miles de millones por segundo. Argon2id es **lento a propósito** y gasta **memoria**, lo que encarece los ataques con GPU.
- *¿Qué es la sal?* Bytes aleatorios distintos por cuenta, mezclados con la contraseña: dos personas con la misma contraseña tienen hashes distintos, y las tablas precalculadas no sirven.

## 7. Sin biometría

> *Si el móvil no tiene biometría, se puede entrar con usuario y contraseña.*

**Qué decir.** La contraseña funciona **siempre**. La huella es un extra **por cuenta**. Si el móvil no tiene sensor, no tiene huellas registradas o el sensor no está disponible, el botón de huella **no aparece** y una línea explica por qué («Add a fingerprint in the phone settings…», «This phone has no strong biometric sensor…»).

🎯 En el **emulador** (sin huella configurada) o con una cuenta sin huella: entrar con la contraseña.

**Dónde.** `BiometricText.availabilityNote`, `AuthController`.

## 8. Seguridad: siempre el login

> *Pedir siempre el login al volver a la app (Home y volver), aunque no se haya cerrado sesión.*

**Qué decir.** La app se **bloquea cada vez que pasa a segundo plano**: botón Home, otra app, pantalla apagada e incluso la hoja de «compartir». Se escucha el ciclo de vida **de todo el proceso** (`ProcessLifecycleOwner`): su evento `ON_STOP` llega cuando **ninguna** pantalla de la app está visible. **Girar** el móvil **no** bloquea (Android espera un momento antes de decidir) y el diálogo de la huella tampoco. Al volver se pide el login y luego la app **sigue donde estaba**. Además, en Recientes (Android 13+) la miniatura no enseña el contenido.

🎯 Los 4 pasos de la hoja: abrir → login → lista → Home → abrir → **login**.

**Dónde.** `ui/AuthViewModel.kt`:

> **Kotlin.**
> ```kotlin
> private val lockOnBackground = LifecycleEventObserver { _, event ->
>     if (event == Lifecycle.Event.ON_STOP) controller.lock()
> }
> init { ProcessLifecycleOwner.get().lifecycle.addObserver(lockOnBackground) }
> ```
> `{ _, event -> … }` es una **lambda** (función anónima). `_` = «este parámetro no lo uso». `init { }` es el bloque que se ejecuta al crear el objeto (como el cuerpo de un constructor).

## 9. Lista

> *Se muestran todos los ligandos de `ligands.txt`.*

**Qué decir.** `ligands.txt` va dentro de la app (`assets/`): **1243** ids. Se leen una vez al arrancar. La lista es un **`LazyColumn`**, el equivalente Compose del `RecyclerView`: solo **crea las filas que se ven** (unas 10), no las 1243. El contador de arriba dice «PATTERNS FOUND: 1,243».

🎯 Desplazarse hasta el final (ZZS).

**Dónde.** `catalog/LigandCatalog.kt`, `ui/LigandListScreen.kt`.

> **Kotlin.** `items(results, key = { it }) { id -> PatternRow(…) }`: una fila por id. La **clave** (`key`) identifica cada fila por su id, para que Compose las reutilice bien cuando la lista cambia al buscar.

## 10. Búsqueda

> *Buscar un ligando; al elegirlo, se carga el correcto.*

**Qué decir.** Búsqueda **en tiempo real** (cada tecla filtra), **sin distinguir mayúsculas**, primero los que **empiezan** por el texto y después los que lo **contienen**. Al tocar una fila se descarga **ese** id; el título de la pantalla 3D es «Pattern ATP» y la tarjeta enseña su nombre químico y su fórmula.

🎯 Escribir «atp» en minúsculas → tocar ATP → «Pattern ATP», «ADENOSINE-5'-TRIPHOSPHATE», C₁₀H₁₆N₅O₁₃P₃.

**Dónde.** `LigandCatalog.search`:

> **Kotlin.**
> ```kotlin
> val (startingWith, containing) = ids
>     .filter { it.contains(wanted, ignoreCase = true) }
>     .partition { it.startsWith(wanted, ignoreCase = true) }
> ```
> `partition` parte una lista en **dos** según una condición; `val (a, b) = …` es una **desestructuración** (recibe las dos a la vez). `it` es el nombre implícito del único parámetro de una lambda. `ignoreCase = true` compara sin depender del idioma del móvil.

## 11. Fallo de carga

> *Si falla la carga, un popup indica el motivo (sin red, URL mala…).*

**Qué decir.** Cada fallo tiene **su** popup con dibujo, título, el motivo y «Retry» cuando tiene sentido. Los cuatro del enunciado, con **sus palabras exactas** (hay una prueba que lo comprueba): sin conexión, tiempo agotado, ligando no encontrado (404), fichero corrupto. Además: error del servidor, descarga cortada, fichero demasiado grande, id no válido. Todo lo que llega de la red **se valida**: un HTML de un wifi de hotel con «200 OK» no se toma por un ligando.

🎯 **Modo avión** + un ligando **nunca abierto** → «No internet connection. Please check your network.» con Retry. (⚠️ Uno **ya abierto** se abre sin red, desde la caché: es el bonus de rendimiento, enseñarlo también.)

**Dónde.** `net/LigandRepository.kt` (clasifica el fallo), `ui/LoadErrorText.kt` (textos), `ui/LoadDialogs.kt`. Documentos 06 y 13.

> **Kotlin.** `sealed interface LoadError { data object NoConnection : LoadError; data object Timeout : LoadError; … }`. Una interfaz **sellada**: el compilador conoce **todos** los casos posibles, así que un `when` sobre ella sin `else` **no compila** si falta uno. Imposible olvidar un error nuevo.

## 12. Indicador de carga

> *Una rueda giratoria (o una animación de carga limpia) mientras carga.*

**Qué decir.** Un **diálogo modal** con una animación propia (el cráneo servidor que flota), «Invoking the Machine Spirit», «Downloading ligand ATP» y **Cancel**; suena el módem. Es la «animación limpia» que acepta la hoja. **Siempre desaparece**: la pantalla tiene **un único** estado de carga (`Idle`, `Loading`, `Loaded`, `Failed`), así que es imposible quedarse con el indicador y un error a la vez.

🎯 Un ligando nuevo con red (si la red es muy rápida, el diálogo dura un instante).

**Dónde.** `loading/LoadState.kt`, `ui/LoadDialogs.kt`, `ui/LigandsViewModel.kt`.

> **Kotlin.** `sealed interface LoadState { data object Idle; data class Loading(val id: String); data class Loaded(…); data class Failed(…) }`. `data class` = clase de datos: Kotlin genera `equals`, `toString` y `copy`. `data object` = un único valor sin datos.

## 13. Render 3D

> *Render 3D dentro de la app (marco 3D adecuado en Android); zoom y rotación.*

**Qué decir.** **SceneView** (biblioteca Compose) sobre **Filament**, el motor de render físico de Google; el enunciado **nombra Filament** entre los permitidos. Cada átomo es una esfera (`SphereNode`) y cada enlace un cilindro (`CylinderNode`), orientados con trigonometría probada con matrices. Arrastrar = girar; pellizcar = zoom, con límites en **ångström** (nunca más cerca de 4 Å, para no meterse dentro de un átomo). Iluminación de **tres puntos** (principal, relleno, contraluz) más luz ambiental: volumen, no un dibujo plano. Un contador de **FPS** arriba (60 al moverse, IDLE en reposo: Filament solo dibuja cuando algo cambia).

🎯 Girar y hacer zoom con ATP; luego con 15P (256 átomos): el contador sigue en 60.

**Dónde.** `ui/MoleculeScene.kt`, `scene/BondGeometry.kt`, `scene/SceneFraming.kt`. Documentos 02, 07, 12.

## 14. Bolas y varillas, CPK

> *Modelo bolas y varillas con colores CPK.*

**Qué decir.** Bolas pequeñas (el H más pequeño, los pesados más grandes) y varillas finas grises: se ve la **conectividad**. Colores **CPK** de la tabla de Jmol: H blanco, C gris, N azul, O rojo, S amarillo, P naranja, halógenos verdes… Abajo, la **leyenda** con el color y la **letra** de cada elemento dibujado (el color nunca va solo).

🎯 La leyenda y los colores; con el botón **H** se ocultan los hidrógenos.

**Dónde.** `scene/ElementStyle.kt` (colores y radios, probados).

## 15. Gestos y ficha del átomo

> *Al tocar un átomo, una ficha con su tipo (símbolo); desaparece al tocar en cualquier otro sitio. Girar, pellizcar, (opcional) mover con dos dedos; fluido.*

**Qué decir.**
- Tocar un átomo: un **halo** verde lo rodea (el átomo **conserva** su color: pintarlo de amarillo mentiría, el amarillo es el azufre) y la ficha de abajo dice «**C01 · Carbon (C)**» con sus coordenadas X, Y, Z.
- **Desaparece** al tocar el vacío, otro átomo o **cualquier panel** de la pantalla (literalmente «cualquier otro sitio»).
- **Girar** (un dedo), **zoom** (pellizco), **mover** (dos dedos): los tres. Con inercia y a 60 FPS.
- La zona que responde al toque nunca es más pequeña que 0,35 Å: un dedo es más ancho que un hidrógeno.

🎯 Tocar un átomo → ficha → tocar el vacío → desaparece. Arrastrar con dos dedos.

**Dónde.** `ui/MoleculeScreen.kt` (`select`, `deselect`), `scene/ScenePick.kt`.

## 16. Compartir y guardar

> *Compartir el modelo con el botón de compartir **y guardarlo en el álbum de fotos**.*

**Qué decir.** **SHARE** abre el menú «PICT-CAPTURE // EXPORT» (documento 18):
- **Share image** (PNG o JPEG): captura la escena 3D con `PixelCopy` (la escena es una superficie de GPU; una captura normal saldría negra), añade una banda «Swifty Proteins · ATP · C10H16N5O13P3 · 47 atoms · 49 bonds» y abre la **hoja de compartir** de Android con un `FileProvider` (un enlace `content://` con permiso de lectura temporal, nunca una ruta del disco). El mensaje lleva nombre, fórmula y tamaño.
- **Save to gallery**: la imagen al **álbum «Swifty Proteins»** de la galería. En Android 10+ con **`MediaStore`**, sin permisos (una app siempre puede añadir sus imágenes), creando la entrada **pendiente** (`IS_PENDING`) y publicándola cuando está entera. En Android 7–9 pide el permiso de almacenamiento.
- Y además, ficheros: `.cif` original, `.mol` y modelo 3D `.glb` (bonus, punto 18).

🎯 SHARE → Save to gallery → «Saved to Pictures/Swifty Proteins» → abrir la **Galería** del móvil: álbum Swifty Proteins. Luego SHARE → Share image (PNG) → la hoja de compartir.

**Dónde.** `share/MoleculeSharer.kt`, `share/GallerySaver.kt`, `share/ExportFormat.kt`. Documentos 09 y 18.

**Si preguntan…** *¿Por qué no basta la hoja de compartir para guardar?* Que aparezca «guardar imagen» depende de las apps instaladas en cada móvil; la app lo hace por sí misma.

## 17. Bonus: modelos de visualización

> *Otros modelos además de bolas y varillas, con un control para cambiar, sin recargar, correctos según los estándares.*

**Qué decir.** **Cuatro** modelos en la lista desplegable **MODEL…** (documentos 15 y 19):

| Modelo | Cómo | Estándar |
|--------|------|----------|
| Bolas y varillas | El obligatorio | — |
| **Espacio lleno** (*space-filling*, CPK) | Esferas del **radio de van der Waals**, sin varillas: los vecinos se **solapan** (eso es el enlace) | Radios de **Mantina et al. 2009** (extensión de Bondi 1964); H = 1,10 Å |
| **Varillas** (*sticks*) | Varillas gruesas, **cada mitad del color de su átomo** | Como PyMOL o Jmol |
| **Alambre** (*wireframe*) | Líneas finas, también en dos colores | Ídem |

**Sin recargar:** cambiar el modelo solo vuelve a dibujar la misma molécula en memoria; no se descarga ni se interpreta nada (no aparece el diálogo de carga). El modelo con el que se abre cada molécula se elige en **Ajustes**.

🎯 MODEL… → los cuatro en ATP; en espacio lleno, tocar el **borde** de una esfera grande: se selecciona.

**Dónde.** `scene/Representation.kt`, `scene/VanDerWaals.kt`. Documento 15.

## 18. Bonus adicionales (0–5)

> *UI/UX avanzada; interacciones; rendimiento; compartir ampliado. Puntos según calidad y utilidad.*
>
> ⚠️ La hoja termina con *«Bonuses are only evaluated if the mandatory part is perfect»*: **primero los puntos 2–16 sin un solo fallo**, y solo entonces el bonus. Por eso el guion de demostración (P3.6) deja el bonus para después de la parte obligatoria.

| Categoría de la hoja | Lo que hay |
|----------------------|------------|
| **UI/UX avanzada** (celdas, animaciones, modo oscuro) | Diseño propio completo «Culto de la Máquina»: **celdas ricas** (fórmula, átomos, ARCHIVED, barra de composición), paneles con esquinas cortadas, arranque animado, cráneo flotante, cursor de consola, **destello** sobre el nombre de la app, **encendido del tubo CRT** al arrancar y **cambio de canal entrelazado** (200 ms) entre pantallas (documentos 23 y 26); **tema oscuro (por defecto) y claro «pergamino», también en el 3D**; si preguntan: el enunciado pide «modo oscuro», la app lo es y además se puede cambiar (documento 21, §17.1); **tutorial** de 4 páginas; **ajustes** (tema, colores Jmol/RasMol, tutorial); **sonidos sintetizados** propios (documento 14). Documento 21 |
| **Interacciones** (resaltar átomos, medir) | **Seleccionar un átomo resalta todos los de su elemento** (o elegirlo en la leyenda); **información de enlaces** (orden, longitud); **regla**: distancia, ángulo y **torsión**; **etiquetas** de elementos en 3D (LABELS); **doble toque** para orbitar un átomo; ocultar hidrógenos |
| **Rendimiento** (caché, 60 FPS) | **Caché** de `.cif` 30 días, funciona **sin conexión** (documento 13); **60 FPS comprobados en el A33** (no bajan), con su **contador** siempre visible; *parsing* fuera del hilo principal con **etapas de carga** y porcentaje; **nivel de detalle** según el tamaño, anclado a lo medido; **montaje de la escena por lotes** con barra ASSEMBLY (documento 20); lista perezosa |
| **Compartir ampliado** (mensajes, varios formatos) | **Mensaje propio** con nombre, fórmula, átomos y enlaces; **seis formatos**: PNG, JPEG, galería, `.cif` original, **`.mol`** (validado con RDKit en los 1242) **modelo 3D `.glb`** (glTF 2.0, validador de Khronos: 0 errores) — documento 18; y **vídeo MP4** de una vuelta completa (6 s, 30 fps, con el `SceneRecorder` de SceneView, sin grabar la pantalla), para compartir o a la galería — documento 22; **comparación de dos moléculas** (CMP): dos escenas lado a lado con su FPS, giro sincronizado y tabla con masa (comprobada contra el CCD), anillos, carga, tamaño y elementos — documento 24 |
| Además | **Favoritos por cuenta**; nombre y **fórmula** del ligando (comprobada contra RCSB en los 1242); **632 pruebas** automáticas y pruebas de mutación (hechas a mano con un script: se rompe una línea a propósito y se comprueba que alguna prueba falla) |

🎯 En dos minutos: leyenda «C» (resaltado) → RULER con 3 átomos (ángulo) → MODEL → SHARE → `.glb` → modo avión con un ligando ya visto → ★ y filtro → ajustes.

---

# Parte 2 · Preguntas propias

> **Para qué sirve esta parte.** La hoja de evaluación empieza con una línea que no es una pregunta, sino una condición: ***«No cheating: the student can explain their code and demonstrate their understanding of it»***. Si no se cumple, **la evaluación se para** (punto 1). Y la última línea dice que **los bonus solo se evalúan si la parte obligatoria es perfecta**. Así que lo más probable es que el evaluador, en algún momento, **abra un fichero al azar y diga «explícame esto»**. Esta parte te prepara para eso: primero el mapa completo, después los conceptos de Kotlin que salen en el código, y luego las preguntas técnicas por temas, con **la respuesta corta que se dice en voz alta**, **la profunda por si insisten** y **la repregunta trampa**.
>
> **Regla de oro para contestar** (sirve para todo el código, incluido el que no recuerdes):
> 1. **Primero el *qué*, después el *cómo*.** «Esta clase decide cuándo se pide el login» antes de «tiene un observador del ciclo de vida».
> 2. **Lee los nombres.** En este código casi todo se explica solo: `LigandLoader`, `CifTokenizer`, `PasswordPolicy`, `BondGeometry`. Un nombre bien puesto es media respuesta.
> 3. **Si no lo sabes, dilo y razona.** «Esa línea concreta no la recuerdo; por el tipo y el nombre, hace X». Es mucho mejor que inventar. Y **no se miente nunca sobre cómo se hizo el proyecto** (ver Parte 3, §1).
> 4. **Cada decisión tiene su número.** El README tiene la tabla **D1–D96** con el motivo de cada decisión: «lo decidimos por X, y la alternativa era Y».

## Índice de la Parte 2

- [P2.1 El recorrido de dos minutos](#p21-el-recorrido-de-dos-minutos)
- [P2.2 El mapa del código](#p22-el-mapa-del-código)
- [P2.3 Kotlin en quince conceptos](#p23-kotlin-en-quince-conceptos)
- [P2.4 El parser de CIF](#p24-el-parser-de-cif)
- [P2.5 La geometría del 3D](#p25-la-geometría-del-3d)
- [P2.6 La escena: SceneView, Filament, toques y FPS](#p26-la-escena-sceneview-filament-toques-y-fps)
- [P2.7 Cuentas, huella y bloqueo: la seguridad a fondo](#p27-cuentas-huella-y-bloqueo-la-seguridad-a-fondo)
- [P2.8 Red, caché y errores](#p28-red-caché-y-errores)
- [P2.9 Pruebas](#p29-pruebas)
- [P2.10 «¿Por qué X y no Y?»: alternativas](#p210-por-qué-x-y-no-y-alternativas)
- [P2.11 Lo que **no** está comprobado (decirlo antes de que lo descubran)](#p211-lo-que-no-está-comprobado)
- [P2.12 Ejercicios de «lee este código»](#p212-ejercicios-de-lee-este-código)

---

## P2.1 El recorrido de dos minutos

Si te piden «cuéntame cómo funciona la app», esto es el guion. Cada paso nombra el fichero, para que puedas abrirlo si te lo piden.

```
 toque en el icono
      │
      ▼
 MainActivity.onCreate ──► installSplashScreen() (la splash del sistema, invisible)
      │                    setContent { SwiftyApp(...) }   ← aquí empieza Compose
      ▼
 SwiftyApp  ── pregunta a Navigation (función pura) «¿qué pantalla toca?» ──►
      │
      ├─► BootScreen (arranque del cogitador, 4,2 s)  ── solo una vez por arranque
      ├─► Tutorial (la primera vez)
      ├─► Access: crear cuenta / iniciar sesión (contraseña o huella)   ← AuthController
      ▼
 Index (lista de 1243 ligandos + buscador)        ← LigandCatalog.search
      │  toque en una fila
      ▼
 LigandsViewModel.open(id) ─► LigandLoader.load(id)   (corrutina en segundo plano)
                                   │
                                   ▼
                        LigandRepository.load(id)
                           1. ¿caché fresca (< 30 días)? → sí: la usa
                           2. no: descarga https://files.rcsb.org/ligands/view/ID.cif
                           3. CifParser.parse(texto)  → Molecule (átomos + enlaces)
                           4. guarda en caché solo si se interpretó bien
                                   │
              LoadState: Idle → Loading → Loaded(molecule)  /  Failed(error)
                                   ▼
 MoleculeScreen ─► MoleculeScene: una esfera por átomo, un cilindro por enlace (SceneView / Filament)
      │
      ├─ gestos: girar, pellizcar, dos dedos, tocar átomo → ficha
      ├─ MODEL…  (4 modelos)   H   RULER   LABELS   CMP (comparar)
      └─ SHARE → imagen (PixelCopy) · galería (MediaStore) · .cif · .mol · .glb · vídeo MP4
```

**Dos ideas que lo ordenan todo** (si solo recuerdas dos cosas, que sean estas):

1. **Las decisiones viven en Kotlin puro; Android solo las ejecuta.** La regla «¿qué texto sale cuando falla la huella?», «¿cuándo se bloquea?», «¿qué hay en caché?», «¿cuántos FPS?» están en clases **sin una sola línea de Android** (`import android.*`), y por eso se prueban en el ordenador en milisegundos. Lo que sí toca Android (Keystore, `BiometricPrompt`, `PixelCopy`, `MediaStore`) es una capa fina que se prueba en el móvil.
2. **Todo lo que puede fallar es un valor, no una excepción.** `ParseResult`, `FetchResult`, `LigandLoadResult`, `LoadState`: son tipos cerrados (`sealed interface`) con los casos «bien» y «mal». El compilador te **obliga** a tratar todos. Por eso la app no se cierra de golpe ante un fichero raro.

## P2.2 El mapa del código

Medido en el repositorio: **98 ficheros Kotlin, 11 514 líneas** de aplicación y **65 ficheros, 7 188 líneas, 632 pruebas** de test.

| Paquete | Ficheros / líneas | Qué hace | ¿Toca Android? |
|---------|-------------------|----------|----------------|
| `cif` | 7 / 569 | El **parser**: texto `.cif` → `Molecule`. Tres capas (§P2.4) | No |
| `molecule` | 4 / 316 | El **modelo**: `Atom`, `Bond`, `Molecule`; fórmula de Hill; masas; comparación | No |
| `catalog` | 2 / 87 | La lista `ligands.txt`, la búsqueda, el índice de las celdas | No |
| `net` | 5 / 443 | Descarga (`HttpUrlConnection`), clasificación de errores, **caché** de `.cif` | No (solo `java.*`) |
| `loading` | 4 / 180 | `LigandLoader`: carga en segundo plano y estado `LoadState` | No |
| `scene` | 17 / 1046 | Las **reglas** del 3D: colores CPK, radios, geometría de enlaces, encuadre, regla de medir, FPS, nivel de detalle | No |
| `auth` | 8 / 1291 | Cuentas: políticas, Argon2id, libro de cuentas, fichero cifrado, controlador, biometría | Solo `AndroidSecurity.kt` |
| `prefs` | 4 / 316 | Ajustes y favoritos | Solo un fichero |
| `export` | 3 / 409 | `.mol` y `.glb` escritos a mano | No |
| `share` | 5 / 620 | Captura (`PixelCopy`), galería (`MediaStore`), hoja de compartir (`FileProvider`) | En parte (2 de 5 ficheros) |
| `sound` | 4 / 264 | Reproducción de los sonidos | En parte (1 de 4 ficheros) |
| `boot` | 1 / 84 | Tiempos de la pantalla de arranque | No |
| `ui` + `ui/theme` | 33 / 5 807 | Pantallas Compose, ViewModels, navegación, tema | Sí (es la interfaz) |
| `MainActivity` | 1 / 82 | Punto de entrada | Sí |

**Cómo leer esta tabla en la defensa:** «ocho paquetes (más de 3 100 líneas) no tienen **ni un `import android`**, y en `auth`, `prefs`, `share` y `sound` solo lo tienen uno o dos ficheros; la interfaz *pinta* lo que esas reglas deciden». Es **arquitectura por capas con el dominio en el centro**: `cif`, `molecule`, `loading`, `scene` y `auth` no dependen de la pantalla; la pantalla depende de ellas.

**Si preguntan…** *¿Es MVVM?* Sí, en versión ligera: **Model** = `molecule`/`cif`/`net`; **ViewModel** = `LigandsViewModel`, `AuthViewModel`, `PreferencesViewModel` (envoltorios finos: crean las piezas reales y reenvían llamadas); **View** = las funciones `@Composable`. La lógica de verdad está en clases normales (`LigandLoader`, `AuthController`) para poder probarlas sin Android.

## P2.3 Kotlin en quince conceptos

El 90 % del código usa estas quince piezas. Cada una con **un ejemplo real del proyecto**.

| # | Concepto | Ejemplo del código | Qué significa |
|---|----------|--------------------|---------------|
| 1 | `val` / `var` | `val tilt = acos(...)` | `val` = no se reasigna (como `const` de una variable). `var` = sí. Se usa `val` siempre que se puede |
| 2 | **Nulos explícitos** | `val name: String? = null`, `molecule.name ?: "Ligand ${molecule.id}"` | `String?` = «puede ser nulo». `?:` (*Elvis*) = «si es nulo, usa esto». `?.` = «solo si no es nulo». El compilador **no deja** olvidarse de un nulo |
| 3 | `data class` | `data class Atom(val name: String, val element: String, val x: Float, …)` | Clase para guardar datos: genera `equals`, `toString`, `copy(...)`, desestructuración |
| 4 | `sealed interface` | `sealed interface ParseResult { data class Success…; data class Failure… }` | Un tipo con **un número cerrado de casos**. Un `when` sobre él sin `else` **no compila** si falta un caso |
| 5 | `object` | `object CifParser { fun parse(…) }` | Un **único** objeto (singleton) sin estado; se llama `CifParser.parse(texto)` sin crear nada |
| 6 | `companion object` | `HashParams.OWASP`, `LigandRepository.DEFAULT_BASE_URL` | Lo «estático» de Kotlin: pertenece a la clase, no a cada instancia |
| 7 | **Funciones como valores** | `typealias LigandSource = (id: String, …) -> LigandLoadResult`; `{ !isActive }` | Una función se pasa como un dato. `{ … }` es una **lambda** (función anónima). Así se sustituye la red por un doble en las pruebas |
| 8 | **Funciones de extensión** | `fun PromptRequest.toAuthenticationRequest()` | Añade una función a un tipo sin tocarlo: se llama como si fuera suya (`prompt.toAuthenticationRequest()`) |
| 9 | `when` como expresión | `fun level(r: FpsReading) = when { r !is FpsReading.Running -> IDLE; r.fps >= 55 -> GOOD; r.fps >= 30 -> FAIR; else -> POOR }` | Un `switch` que **devuelve** un valor y que el compilador revisa. Después de `r !is Running ->`, Kotlin **ya sabe** que `r` es `Running` y deja leer `r.fps` (*smart cast*) |
| 10 | **Parámetros por defecto y con nombre** | `LigandRepository(fetcher, cache = NoLigandCache)` | Evita sobrecargas; las pruebas solo pasan lo que les importa |
| 11 | **Corrutinas** | `scope.launch { … withContext(workDispatcher) { source(id) } … delay(rest) }` | Trabajo en segundo plano **escrito como código normal, de arriba abajo**. `withContext` cambia de hilo; `delay` espera **sin bloquear**; `launch` lo arranca |
| 12 | `StateFlow` | `val state: StateFlow<LoadState>` | Un valor **observable**: la pantalla se suscribe y se redibuja cuando cambia. Siempre tiene un valor actual |
| 13 | **Compose** | `@Composable fun …`, `remember`, `LaunchedEffect(key)` | La interfaz **se describe** con funciones. Cuando cambia un estado que leen, se **recomponen**. `remember` conserva un valor entre recomposiciones; `LaunchedEffect` lanza trabajo atado a la vida de la pantalla |
| 14 | **ViewModel** | `private val viewModel: LigandsViewModel by viewModels { … }` | Un objeto que **sobrevive a la rotación** (la actividad se destruye y se vuelve a crear; el ViewModel no). `by` = delegado: Android lo crea la primera vez y lo reutiliza |
| 15 | `require` / `init` | `init { require(atoms.isNotEmpty()) }` en `Molecule` | Una molécula **inválida no se puede construir**: el fallo salta junto a su causa, no más tarde dentro del 3D |

### Las dos que más preguntan: corrutinas y estado

**Corrutina, con una analogía.** Pides un café en la barra. Un camarero *bloqueante* se queda mirando la máquina hasta que acaba y nadie más es atendido (el hilo principal congelado: la app «no responde»). Una corrutina es el camarero que **deja el café en marcha, atiende a otros y vuelve cuando suena la máquina**. En `LigandLoader.load`: se arranca la descarga en otro hilo (`withContext(workDispatcher)`) y mientras tanto la pantalla sigue dibujando el cráneo que flota.

**Por qué `catch (e: CancellationException) { throw e }`** (sale en `LigandLoader`): cuando el usuario pulsa *Cancel*, la corrutina se cancela lanzando esa excepción **a propósito**. Si la atrapáramos y siguiéramos, el trabajo cancelado seguiría vivo y publicaría un resultado que nadie pidió. Regla de oro de las corrutinas: **cancelación se relanza siempre**.

**Estado con una sola fuente de verdad.** La pantalla no tiene un `loading: Boolean` y un `error: String?` por separado (que podrían estar los dos «activos» a la vez). Hay **un solo** `LoadState`, y es imposible estar en `Loading` y `Failed` a la vez. Esto es lo que garantiza que el indicador de carga **siempre desaparece**.

## P2.4 El parser de CIF

### ¿Qué es un `.cif` y por qué lo hacemos a mano?

**CIF** (*Crystallographic Information File*) es un formato de texto de la cristalografía. RCSB publica, para cada ligando, su ficha del **Chemical Component Dictionary**: nombre, fórmula, **átomos con coordenadas** y **enlaces con su orden**. Hay librerías, pero **escribirlo es parte del aprendizaje** (D2, D9) y permite probarlo en el ordenador sin Android.

La estructura que importa (reducida a lo que lee el parser; **misma forma que los ficheros de nuestras pruebas**):

```
data_HOH                                  ← nombre del bloque = id del ligando
_chem_comp.name  WATER                    ← pares «etiqueta valor»
loop_                                     ← tabla: primero las COLUMNAS…
_chem_comp_atom.atom_id
_chem_comp_atom.type_symbol
_chem_comp_atom.pdbx_model_cartn_x_ideal
_chem_comp_atom.pdbx_model_cartn_y_ideal
_chem_comp_atom.pdbx_model_cartn_z_ideal
O   O   0.000  0.000  0.000               ← …y luego las FILAS, de 5 en 5
H1  H   0.960  0.000  0.000
H2  H  -0.240  0.930  0.000
loop_
_chem_comp_bond.atom_id_1
_chem_comp_bond.atom_id_2
_chem_comp_bond.value_order
O  H1  SING                               ← SING/DOUB/TRIP/AROM = orden del enlace
O  H2  SING
```

### Las tres capas (y por qué tres)

| Capa | Fichero | Sabe de… | Entrada → salida |
|------|---------|----------|------------------|
| 1 · **Sintaxis** | `CifTokenizer` | comillas, comentarios `#`, campos de texto `;…;` | texto → lista de *tokens* (etiqueta, valor, `loop_`, `data_`) |
| 2 · **Estructura** | `CifTableReader` | qué columnas y filas forman cada tabla | tokens → tablas (`CifBlock`) |
| 3 · **Química** | `CifExtractor` | qué columna es el elemento, qué es `SING` | tablas → `Molecule` |

**Por qué separarlas:** cada capa se prueba sola, y un error se localiza: si falla una comilla es la capa 1; si faltan columnas, la 2; si el elemento no existe, la 3. La puerta pública es `CifParser.parse`, que **nunca lanza excepción por la entrada**: devuelve `ParseResult.Success` o `ParseResult.Failure(motivo)`.

### Simulación paso a paso con el ejemplo del agua

1. **Tokenizador.** Recorre el texto carácter a carácter. `data_HOH` → token de bloque `HOH`. `_chem_comp.name` → etiqueta; `WATER` → valor. `loop_` → token `loop_`. Cada `_chem_comp_atom.*` → etiqueta. `O`, `O`, `0.000`… → valores. Los `#` (comentarios) se ignoran; los `;` en la columna uno abren un campo de texto de varias líneas (el nombre de `001` es uno: ocupa dos líneas).
2. **Lector de tablas.** Tras `loop_` junta las etiquetas seguidas (5 columnas) y luego reparte los valores **de 5 en 5**: cada grupo es una fila. Resultado: tabla de átomos con 3 filas y tabla de enlaces con 2.
3. **Extractor.**
   - Mira la columna `atom_id` y la columna `type_symbol`; normaliza el elemento (`CL` → `Cl`, `FE` → `Fe`).
   - Construye el mapa **nombre → índice**: `O→0`, `H1→1`, `H2→2` (si un nombre se repite: fallo `DuplicateAtomName`).
   - Lee los enlaces **por nombre** y los guarda **por índice**: `Bond(0, 1, SINGLE)`, `Bond(0, 2, SINGLE)`. Después, `atoms[bond.from]` es acceso directo.
   - Elige las coordenadas (ver abajo) y **centra la molécula en el origen**: el centroide es `((0+0,96−0,24)/3, (0+0+0,93)/3, 0) = (0,24; 0,31; 0)`. Se resta a cada átomo: `O(−0,24; −0,31; 0)`, `H1(0,72; −0,31; 0)`, `H2(−0,48; 0,62; 0)`.
   - Crea `Molecule("HOH", atoms, bonds, name = "WATER")`. En su `init`, `require` comprueba que todo enlace apunta a átomos que existen.

### Las decisiones del parser que más se preguntan

| Pregunta | Respuesta | Decisión |
|----------|-----------|----------|
| **¿Por qué dos juegos de coordenadas?** | Cada átomo trae unas coordenadas **«ideales»** (calculadas) y otras de **«modelo»** (de un cristal real). Se prefiere el primer juego **completo y creíble** | D10, D13 |
| **¿Qué es «creíble»?** | Ningún enlace de más de **5 Å**. Un enlace covalente mide 1–2,5 Å. Cinco ligandos (`HEM`, `HEC`, `HEA`, `B12`, `AV2`) tienen las ideales rotas (hidrógenos a 8–14 Å de su oxígeno): se dibujaría una molécula deshecha. Se comprobó con los 54 527 enlaces del corpus: todos miden **0,86–2,65 Å** | D13 |
| **¿Por qué centrar?** | Algunos ficheros tienen la molécula a 226 Å del origen. Centrada, la cámara siempre enfoca | D10 |
| **¿Y si el dato es raro?** | Política **estricta**: ante la duda, `Failure` con motivo. Una molécula incompleta dibujada en silencio es peor que un «fichero corrupto» honesto | D12 |
| **¿Qué límites tiene?** | 2000 átomos, 5000 enlaces, 2 000 000 caracteres, coordenadas < 10 000 Å, cargas −15…+15. Lo que viene de la red **no se fía** | D12, D15 |
| **¿Funciona con todos?** | Se probó con el corpus de **1242** ligandos: 0 fallos de interpretación. `ligands.txt` tiene **1243** ids: el que sobra es **`UNL`**, que **no existe en el diccionario de RCSB** (el servidor no lo tiene). Al abrirlo sale el aviso «Ligand not found (404)…»: es el punto 11 de la hoja, **sin modo avión**. Aparte, `UNX` sí existe, pero es un único átomo de elemento `X` («desconocido»), por eso hay un color rosa «de comodín» y no tiene masa | Docs 03 y 25 |

**Trampa típica:** *«¿Y si el nombre del átomo tiene un apóstrofo, como `O5'`?»* → El fichero lo escribe entre comillas dobles, `"O5'"`. El tokenizador solo da por cerrada una comilla si **va seguida de un espacio**, y la `'` de dentro va seguida de `"`, así que el nombre se lee entero. Hay una prueba (`CifTokenizerTest`, con un nucleótido real).

## P2.5 La geometría del 3D

### Un enlace es un cilindro: cómo se coloca

Un cilindro nace **de pie** (su eje es el eje Y) y **centrado en el origen**. Para que una a dos átomos hay que **colocarlo en el punto medio, darle la longitud correcta e inclinarlo** hasta que apunte de uno al otro. `BondGeometry.poseOf(a, b)` calcula tres números:

```kotlin
val length = sqrt(dx*dx + dy*dy + dz*dz)                 // distancia entre los átomos (Pitágoras en 3D)
val tilt   = acos((dy / length).coerceIn(-1.0, 1.0))      // cuánto se aparta el eje de la vertical
val spin   = atan2(dz, -dx)                               // hacia dónde se inclina (alrededor de la vertical)
```

**Por qué `acos` y `atan2`.** Un vector en 3D se puede describir por **dos ángulos** (como latitud y longitud): *`tilt`* es el ángulo con el eje Y, y *`spin`* el ángulo del giro alrededor de Y. `dy / length` es el **coseno** del ángulo con la vertical, y `acos` lo deshace. `atan2(z, x)` es la tangente inversa **con el signo correcto en los cuatro cuadrantes** (un `atan(z/x)` normal no distingue `(1,1)` de `(−1,−1)`).

**Comprobación a mano** (para enseñarlo en la pizarra):

| Enlace de `a` a `b` | `length` | `tilt` | `spin` | ¿Apunta bien? |
|---------------------|----------|--------|--------|---------------|
| `a=(0,0,0)`, `b=(1,1,0)` | √2 | `acos(1/√2)` = **45°** | `atan2(0, −1)` = **180°** | Inclinar 45° alrededor de Z lleva el eje a `(−0,71; 0,71; 0)`; girar 180° alrededor de Y lo lleva a `(0,71; 0,71; 0)` ✔ |
| `a=(0,0,0)`, `b=(0,0,1)` | 1 | `acos(0)` = **90°** | `atan2(1, 0)` = **90°** | Inclinado 90° queda en `(−1,0,0)`; girar 90° alrededor de Y lo lleva a `(0,0,1)` ✔ |

Hay una prueba (`BondGeometryTest`) que **multiplica las matrices** y comprueba que el cilindro apunta exactamente de un átomo al otro para muchas posiciones.

**Por qué `coerceIn(-1, 1)`:** `acos` de un número mayor que 1 da `NaN` y el enlace **desaparecería**. Con `Double` no puede pasar, pero era una red de seguridad del *spike* con `Float` y se dejó, **comentada** (honestidad: «hoy no cambia nada»).

**Si preguntan…** *¿Por qué no usar cuaterniones?* Es la alternativa moderna (se evitan los bloqueos de ejes y las singularidades). Aquí hay un caso concreto: con `dy/length = ±1` (enlace exactamente vertical) `spin` es indiferente y no hay problema, porque no hay dirección horizontal que perder. Los ángulos de Euler bastan y están **validados en el móvil y probados con matrices**; con cuaterniones habría que verificar lo mismo otra vez. Es una alternativa razonable, no una carencia.

### El resto de las matemáticas (para saber que existe)

| Qué | Dónde | Cómo |
|-----|-------|------|
| **Distancia** entre dos átomos | `Measurement.distance` | Norma del vector diferencia |
| **Ángulo** de tres átomos | `Measurement.angle` | `acos` del producto escalar normalizado de los dos vectores desde el átomo central |
| **Torsión** de cuatro átomos | `Measurement.torsion` | Ángulo entre los dos **planos**, con el signo del convenio de la IUPAC (`atan2`) |
| **Encuadre** de la cámara | `SceneFraming` | Radio de la molécula → distancia de la cámara (5,5 × radio al inicio), según la forma de la ventana libre entre paneles |
| **Fórmula de Hill** | `MolecularFormula` | Se cuentan los átomos; C primero, H segundo y el resto alfabético |

## P2.6 La escena: SceneView, Filament, toques y FPS

**Pila:** `MoleculeScene` (nuestro) → **SceneView 4.69.4** (biblioteca Compose para 3D) → **Filament** (motor de render físico de Google, en C++). El enunciado nombra Filament entre los marcos permitidos.

**Cómo se dibuja una molécula.** Por cada átomo, un `SphereNode`; por cada enlace, uno o dos `CylinderNode` (dos mitades de colores en *sticks* y *wireframe*). Cada nodo tiene un **nombre** (`"atom 12"`, `"bond 3"`).

| Pregunta | Respuesta |
|----------|-----------|
| **¿Cómo sabe qué átomo has tocado?** | Cada átomo tiene una **forma de colisión esférica** (`collision.Sphere`) de radio al menos 0,35 Å. SceneView, al tocar, lanza un **rayo** desde la cámara y devuelve el **nodo** que lo corta. `ScenePick.of("atom 12")` convierte el nombre en `ScenePick.Atom(12)` (función pura con pruebas) |
| **¿Se pueden tocar los enlaces?** | Sí (bonus VII.3: orden y longitud). Cada cilindro de enlace tiene su nombre, `"bond 3"`, y `ScenePick.of` lo convierte en `ScenePick.Bond(3)`. En cambio, los **halos** (selección, elemento resaltado), las líneas de la regla y las etiquetas llevan `isTouchable = false`: son **más grandes** que lo que rodean y un toque sobre ellos debe llegar al átomo (o al vacío) de detrás; si no, contaría como «tocar en nada» y borraría la selección |
| **¿Y 256 átomos más 260 enlaces no son muchos nodos?** | Es la decisión **D23**: un nodo por átomo y dos por enlace, lo más simple, con selección gratis. Se midió **60 FPS en el A33 con `15P`** (256 átomos). Si no hubiera llegado, el plan B era **una sola malla**. Además hay **nivel de detalle** (`MeshDetail`): menos triángulos por esfera cuantos más átomos, con un presupuesto fijo, y la escena se **monta por lotes** (barra ASSEMBLY) para no congelar la pantalla |
| **¿Por qué «IDLE» en el contador de FPS?** | Filament dibuja **a demanda**: si nada cambia, no hay fotogramas. Un contador por tiempo diría «0 FPS» en una escena sana y parada. `FpsMeter` mide **fotogramas realmente presentados** y dice IDLE si pasa un rato sin ninguno |
| **¿Cómo se captura el 3D para compartir?** | `PixelCopy` sobre el `SurfaceView` de SceneView. Un `view.draw()` normal da **un rectángulo negro**, porque el 3D se pinta en una superficie de GPU separada de la jerarquía de vistas |
| **¿La iluminación?** | **Tres puntos**: luz principal, de relleno y contraluz (`LightNode`), más luz ambiental (IBL). Da volumen; sin ella las esferas parecen círculos planos |
| **¿Por qué `autoCenterContent = false`?** | La molécula **ya viene centrada** del parser; el centrado automático de la biblioteca, combinado con el montaje por lotes, la **descentraba** a mitad de la construcción (D76, visto en el A33) |

> **Kotlin / Compose (en la escena).** Compose **se salta** una función si ninguno de sus parámetros cambió. Por eso un valor que cambia a menudo (el FPS) **no** se lee arriba: se pasa como una **lambda** y se lee solo dentro de su propio texto. Leído arriba, recomponía toda la escena, las luces pedían fotogramas y el contador **nunca llegaba a IDLE** (D79, D82; se descubrió en el A33).

## P2.7 Cuentas, huella y bloqueo: la seguridad a fondo

### Qué se guarda y dónde

| Dato | Dónde | Cómo |
|------|-------|------|
| Contraseña | **En ningún sitio** | Solo su **hash** |
| Hash | `noBackupFilesDir/accounts.bin` | **Argon2id**, 19 MiB, 2 pasadas, 1 hilo, sal de 16 B por cuenta, 32 B de hash; los parámetros van **con cada cuenta** (se pueden subir sin romper las viejas) |
| El fichero entero | Idem | Cifrado **AES-256-GCM**. La clave `swifty_accounts` vive en el **Android Keystore** (hardware seguro): la app tiene un *handle*, no los bytes |
| Clave de la huella | Keystore, una por cuenta (`swifty_bio_<usuario>`) | AES-256-GCM, `setUserAuthenticationRequired(true)`, **cada uso** exige huella de **clase 3**, `setInvalidatedByBiometricEnrollment(true)` |
| Favoritos | Un fichero por cuenta (`favorites/`), nombre = SHA-256 del usuario | No revela qué cuentas existen (D55) |

### El flujo de la huella, paso a paso (la pregunta técnica más probable)

**Al activarla (`ENROL`):**
1. `enrolCipher(usuario)` crea una **clave nueva** en el Keystore que solo funciona justo después de una huella, y devuelve un `Cipher` listo para **cifrar**.
2. El `BiometricPrompt` se abre con ese `Cipher` metido en un **`CryptoObject`**.
3. Tú pones el dedo. **Solo entonces** el hardware permite usar la clave.
4. La app genera un **token aleatorio de 32 bytes**, lo cifra con esa clave y guarda: token cifrado, vector `iv` y **SHA-256 del token**.

**Al iniciar sesión (`SIGN_IN`):**
1. `signInCipher(usuario, iv)` prepara un `Cipher` para **descifrar** con esa clave.
2. `BiometricPrompt` + `CryptoObject`: huella.
3. Si es válida, `cipher.doFinal(tokenCifrado)` **devuelve el token**. Sin huella, la clave no se puede usar: `doFinal` falla.
4. `signInWithToken` compara `SHA-256(token)` con el guardado, en **tiempo constante**. Coincide → cuenta desbloqueada.

**Por qué es seguro:** el «éxito» de la huella **no es un `true` que se pueda falsificar** (un atacante con la app modificada podría devolver siempre `true` a un `onSuccess`). Aquí el éxito es **«la clave de hardware ha descifrado algo»**, y eso solo ocurre con una huella real.

**Qué pasa si añades un dedo al móvil:** la clave se **invalida sola** (`KeyPermanentlyInvalidatedException`) y la app dice «Fingerprints Changed»: hay que volver a activarla con la contraseña.

### El bloqueo al volver (punto 8)

`AuthViewModel` registra un `LifecycleEventObserver` en **`ProcessLifecycleOwner`** (el ciclo de vida de **todo el proceso**, no de una pantalla). Cuando llega `ON_STOP` (ninguna pantalla de la app visible: Home, otra app, pantalla apagada, hoja de compartir), llama a `controller.lock()`. **Girar** el móvil no lo dispara: Android espera un instante antes de decidir que el proceso se paró.

### Las preguntas trampa de seguridad

| Pregunta | Respuesta honesta |
|----------|-------------------|
| **¿Por qué hash *y* cifrar el fichero? Con el hash bastaba** | **Defensa en profundidad.** El hash protege la contraseña si roban el fichero; el cifrado además oculta nombres de usuario, contadores y tokens, y ata el fichero **a este móvil** (la clave no sale del Keystore). Una capa no sustituye a la otra |
| **¿Qué ataca Argon2 que no ataca SHA-256?** | Un atacante con el fichero prueba contraseñas. SHA-256 es **rápido**: una GPU prueba miles de millones por segundo. Argon2id es **lento a propósito** (cientos de ms estimados) y gasta **memoria** (19 MiB por intento), y la memoria no se paraleliza barata en una GPU |
| **¿Y si alguien tiene el móvil con *root*?** | Con *root* y el móvil **desbloqueado**, puede leer cualquier fichero privado de la app, pero sigue sin poder **sacar** las claves del Keystore. El fichero cifrado es inútil sin ellas, y el hash resiste fuerza bruta. No decimos «invulnerable»: decimos qué protege cada capa |
| **¿Hay `FLAG_SECURE` (bloquear capturas de pantalla)?** | **No, a propósito**: también dejaría **negra nuestra propia captura para compartir**. En su lugar, `setRecentsScreenshotEnabled(false)` (Android 13+) evita que la miniatura de «Recientes» enseñe la molécula sin iniciar sesión (D43). Es un compromiso declarado |
| **¿Qué evita que alguien adivine contraseñas a mano?** | Freno tras 5 fallos: 30 s que se **duplican** hasta 5 min (`Policies`: `FIRST_WAIT_MILLIS`, `MAX_WAIT_MILLIS`); se **guarda** en el fichero, así que **cerrar y abrir la app no lo reinicia** |
| **¿Por qué el mismo mensaje para «no existe» y «contraseña mala»?** | Para no revelar qué usuarios existen. Y el botón de huella **solo depende del móvil, nunca del nombre escrito**: un botón que se encendiera solo con ciertos nombres delataría cuentas (D44) |
| **¿Por qué la comparación es de «tiempo constante»?** | `MessageDigest.isEqual` mira **todos** los bytes. Una comparación normal se detiene en el primer byte distinto y el tiempo revelaría cuántos coinciden |
| **¿Por qué normalizar la contraseña a NFC?** | «é» se puede escribir como **un** carácter o como «e» + acento. Se ven igual y deben dar el mismo hash (lo recomienda el RFC 8265) |
| **¿La prueba oficial de Argon2?** | `PasswordHasher` se prueba con el **vector oficial del RFC 9106**: si nuestro uso de Bouncy Castle se desviara del estándar, esa prueba falla |

## P2.8 Red, caché y errores

**Las cuatro reglas de `LigandRepository.load`** (D47). Si lo explicas con estas cuatro, lo has explicado entero:

1. **Copia fresca (< 30 días)** → se usa **al instante, sin red**. Funciona sin conexión.
2. **Si no**, se descarga; **solo se guarda lo que se interpretó bien**. Un «200 OK» de un wifi de hotel con una página HTML **nunca** acaba en la caché.
3. **Si la red falla** (sin conexión, tiempo, error 5xx, descarga cortada) y hay una copia vieja, se usa esa: mejor un ligando de hace un mes que ninguno.
4. **Un 404 es la respuesta del servidor, no un fallo de red**: se borra la copia y se muestra «no encontrado».

| Tema | Valor | Por qué |
|------|-------|---------|
| Tiempos | 10 s de conexión, 10 s de lectura, **30 s en total** | Un servidor lento no deja el indicador de carga girando para siempre (D15; valores estimados, no medidos) |
| Tamaño máximo | 2 000 000 bytes, y se comprueba `Content-Length` | Un servidor que miente no llena la memoria. Sin `Content-Length`, el parser dejaría pasar el 10,4 % de los cortes posibles del `001` (medido) |
| Caché | `cacheDir/ligands/`, 30 días, tope de 20 MB (se borra lo más viejo) | Android puede vaciar `cacheDir` si falta espacio: no es grave, se vuelve a descargar |
| El id va en una URL | Solo `[A-Z0-9]{1,5}` | `"../x"` o `"a?b"` nunca llegan a la red |
| Cliente HTTP | `HttpURLConnection` (de la JVM) | Sin dependencias nuevas, detrás de la interfaz `HttpFetcher`, así que se prueba sin red. OkHttp es la alternativa si hiciera falta (cambiar **una clase**) |

**Un fallo de carga real, sin modo avión:** `UNL` está en `ligands.txt` pero **no existe en RCSB** (comprobado contra el servidor, documento 03). Al tocarlo sale el aviso **«Ligand not found (404). This ligand may not exist in the database.»**: sirve para el punto 11 aunque el wifi del aula funcione. (Distinto del modo avión, que prueba «sin conexión».)

**Si preguntan…** *¿Y si dos toques seguidos piden dos ligandos?* `LigandLoader.load` **cancela** el trabajo anterior y descarta su resultado; un resultado tardío de la carga cancelada **no puede** convertir `Idle` en `Loading` ni pisar el nuevo (solo se escribe el estado desde el hilo principal y solo si esa carga sigue siendo la actual).

## P2.9 Pruebas

| Dato | Valor |
|------|-------|
| Pruebas | **632** (`@Test`), en 65 ficheros, **todas en la JVM** (sin móvil). La carpeta `androidTest` solo tiene la plantilla vacía de Android Studio |
| Qué cubren | Todo el Kotlin puro: parser (con `001.cif` real y casos pequeños; el corpus completo de 1242 ligandos se validó aparte, no va en el repositorio), reglas de la carga, políticas y cuentas (con un *hasher* rápido falso), geometría con matrices, formatos `.mol` y `.glb`, textos de error, navegación, frases de la interfaz |
| **Pruebas de mutación (manuales)** | Se **rompe una línea a propósito** (por ejemplo, `>` por `>=`) con un script y se comprueba que **alguna prueba falla**. Si el «mutante» sobrevive, la prueba no estaba vigilando esa línea: se mejora. No usamos una herramienta como PIT: es un script propio, fuera del repositorio; las listas de mutantes de cada pieza están en los documentos (por ejemplo, el 26) |
| Qué **no** cubren | Lo que depende del móvil: Keystore real, `BiometricPrompt`, `PixelCopy`, `MediaStore`, Filament. Eso se probó **en el A33**, a mano, y la lista de comprobaciones está en los documentos 25 §11, 26 §8 y 27 §9 |

**Por qué importa:** «el 100 % de las reglas está en código que se puede probar sin móvil» no es un adorno: es **la razón por la que se pueden cambiar cosas sin romper otras**.

## P2.10 «¿Por qué X y no Y?»: alternativas

| Decisión | Elegida | Alternativas posibles | Por qué esta |
|----------|---------|---------------------------|--------------|
| Plataforma | Android nativo, Kotlin (D1) | Flutter, React Native | Biometría, Keystore, ciclo de vida y compartir son APIs nativas; el 3D multiplataforma está inmaduro; un fallo equivale a suspender |
| Interfaz | Jetpack Compose (D3) | Vistas XML + `ConstraintLayout` | Muchos estados (login, carga, error, temas); declarativo; el 3D se integra sin fricción |
| 3D | SceneView / Filament (D4) | `GLSurfaceView` + OpenGL ES a mano (el plan B documentado) | Filament lo nombra el enunciado; el *spike* de seis hipótesis (H1–H6) lo validó en el A33 |
| Formato | `.cif` de RCSB (D2) | `.sdf`, `.pdb` | Lo pide el enunciado; escribir el parser es parte del aprendizaje |
| Parser | A mano, tres capas (D9) | Una librería | Aprendizaje, y se prueba en JVM; los datos defectuosos los gobernamos nosotros |
| Navegación | Función pura `Navigation` + `if` (D19, D72) | Navigation Compose | Hay pocas pantallas; la regla «qué pantalla toca» es pura y probada |
| Contraseñas | Argon2id (D40) | bcrypt (el ejemplo de la hoja), PBKDF2, scrypt | Cumple lo que pide la hoja («hashing algorithms like bcrypt»: un hash lento y con sal) y es el primero que recomienda OWASP; gasta memoria, lo que lo hace resistente a GPU |
| Almacén de cuentas | Fichero cifrado con clave del Keystore (D41) | Firebase/servidor, Room + SQLCipher | Sin servidor, sin dependencias, y usa el Keystore |
| Textos | En inglés, escritos en el código (D20) | `strings.xml` + traducciones | Menos ceremonia; cambiar después es mecánico |
| Release sin R8 (D95) | Optimización apagada | R8 activado | Filament usa JNI y SceneView reflexión: el recortado podría romperlos y no lo hemos podido probar |

**Frase para el cierre de cualquier «por qué»:** «Lo comparamos con X; lo que nos decidió fue Y; y lo comprobamos así».

## P2.11 Lo que **no** está comprobado

Es mejor decirlo uno mismo que que lo descubra el evaluador. **Lo que se escribió y se probó en JVM, pero no se vio todavía en el A33 (o no está confirmado):**

| Qué | Estado |
|-----|--------|
| La `release` firmada con `./gradlew :app:assembleRelease` | **Por comprobar**: Gradle no se pudo ejecutar donde se escribió |
| Cambio de pantalla entrelazado, cortina sobre el `SurfaceView`, carga silenciosa | Reglas probadas; el aspecto **en el móvil** sin ver |
| Vídeo MP4 y comparación de dos moléculas (dos motores Filament) | Sin probar en el móvil |
| Tema claro en el 3D, destello, SHARE con el nuevo panel | Sin probar en el móvil |
| **Vídeo: pasar a segundo plano mientras graba** | **Limitación conocida, no corregida**: el MP4 parcial queda en `files/captures/` (unos MB, hasta desinstalar). Causa y arreglo en el documento 22, §7.1 |

**Antes de la defensa:** pasar la lista de comprobación en el A33 (docs 25 §11, 26 §8, 27 §9). Lo que falle se arregla, y **lo que no se haya podido ver, no se enseña**: se muestra lo que se ha probado.

## P2.12 Ejercicios de «lee este código»

Cada uno es un trozo **real**. Léelo en voz alta como lo harías ante el evaluador.

**Ejercicio 1.** `LigandCatalog.search`:
```kotlin
val (startingWith, containing) = ids
    .filter { it.contains(wanted, ignoreCase = true) }
    .partition { it.startsWith(wanted, ignoreCase = true) }
return startingWith + containing
```
*Respuesta:* se quedan los ids que **contienen** lo escrito (sin distinguir mayúsculas), se parten en dos listas —los que **empiezan** por ello y el resto— y se devuelven las primeras **delante**. Dentro de cada grupo se conserva el orden del fichero. `ignoreCase = true` no depende del idioma del móvil (en turco, `"i".uppercase()` daría `İ`).

**Ejercicio 2.** `AccountBook.signInWithToken`:
```kotlin
val link = account.biometric ?: return null
if (!MessageDigest.isEqual(sha256(token), link.tokenSha256)) return null
```
*Respuesta:* si la cuenta no tiene huella activada, `?: return null` sale ya. Si la tiene, compara el **SHA-256 del token** recién descifrado con el guardado, en **tiempo constante**, y si no coincide no entra.

**Ejercicio 3.** `LigandLoader.load`, el principio:
```kotlin
job?.cancel()
mutableState.value = LoadState.Loading(id, quiet = quiet)
```
*Respuesta:* si había una carga en marcha, se **cancela** (su resultado se descarta) y se pasa a «cargando» el nuevo id. Dos toques seguidos no pueden mezclarse.

**Ejercicio 4.** `ScenePick.of`:
```kotlin
nodeName.removePrefixOrNull(ATOM_PREFIX)?.toIntOrNull()?.takeIf { it >= 0 }?.let { return Atom(it) }
```
*Respuesta:* lee el nombre del nodo tocado (`"atom 12"`): quita el prefijo `"atom "`, lo convierte a número **si se puede** (`toIntOrNull`), exige que no sea negativo (`takeIf`) y entonces devuelve `Atom(12)`. En cualquier paso que falle, la cadena de `?.` se corta y se sigue con la siguiente comprobación: **nunca lanza excepción** por un nombre raro.

**Ejercicio 5.** `Molecule.init`:
```kotlin
init { require(atoms.isNotEmpty()) { "A molecule needs at least one atom" }; for (bond in bonds) { … } }   // abreviado
```
*Respuesta:* una molécula sin átomos, o con un enlace que apunta a un átomo inexistente, **no se puede construir**. Si el parser tuviera un fallo, saltaría aquí, junto a su causa, y no más tarde dentro del 3D.

---

# Parte 3 · Preguntas del equipo

> **Qué es esta parte.** Las preguntas que **no son de código** sino del **proyecto como trabajo de equipo**: cómo se hizo, quién hizo qué, qué decisiones se tomaron, qué falló y qué se aprendió. En una defensa en pareja es donde más se nota si **los dos conocen todo el proyecto**. Al final, el **guion de demostración en el A33** con su plan B, y cómo entrenar.
>
> **Una advertencia de entrada.** Aquí **no hay respuestas «de guion» que se puedan recitar**, porque estas preguntas se contestan con **lo que de verdad pasó**. Esta parte ofrece el **material verdadero** (decisiones, fallos, números, documentos) y la forma de contarlo; no una versión maquillada de cómo se hizo el trabajo, que además se desmontaría con la primera repregunta.

## Índice de la Parte 3

- [P3.1 «¿Cómo habéis trabajado?» (y el uso de herramientas de IA)](#p31-cómo-habéis-trabajado-y-el-uso-de-herramientas-de-ia)
- [P3.2 El reparto en pareja](#p32-el-reparto-en-pareja)
- [P3.3 El proceso: lo que se hizo y en qué orden](#p33-el-proceso-lo-que-se-hizo-y-en-qué-orden)
- [P3.4 Lo que salió mal (y cómo se arregló)](#p34-lo-que-salió-mal-y-cómo-se-arregló)
- [P3.5 Preguntas de visión: alcance, mejoras, qué haríais distinto](#p35-preguntas-de-visión)
- [P3.6 Guion de demostración en el A33](#p36-guion-de-demostración-en-el-a33)
- [P3.7 Plan B: si algo falla delante del evaluador](#p37-plan-b-si-algo-falla-delante-del-evaluador)
- [P3.8 Si piden la defensa en inglés](#p38-si-piden-la-defensa-en-inglés)
- [P3.9 Cómo entrenar](#p39-cómo-entrenar)

---

## P3.1 «¿Cómo habéis trabajado?» (y el uso de herramientas de IA)

**Por qué es la pregunta más delicada.** La primera línea de la hoja dice *«No cheating: the student can explain their code and demonstrate their understanding of it»*. El criterio **no** es «¿quién tecleó cada línea?», sino **«¿puedes explicar tu código y demostrar que lo entiendes?»**. Con herramientas de IA, ese criterio es **más** exigente, no menos: si el código lo ha escrito otro (una persona, un tutorial o una IA) y tú no puedes explicarlo, es exactamente el caso que la hoja quiere pillar.

**Lo que es verdad en este proyecto y se puede contar con la cabeza alta:**
- El proyecto se trabajó **con un asistente de IA como herramienta de aprendizaje y desarrollo**: explicaciones línea a línea, alternativas, revisión y documentación detallada de cada etapa (`docs/`, más de 35 documentos).
- Las **decisiones** están registradas con su motivo (**D1–D96** en el README): lo que se eligió, lo que se descartó y por qué. Eso enseña el proceso: se puede preguntar «¿y por qué no la otra?» y hay respuesta escrita.
- Hay **632 pruebas automáticas** y una lista de **hipótesis medidas en el móvil** (el *spike* H1–H6). Se probó en un dispositivo real, se vieron fallos reales (el FPS que nunca llegaba a IDLE, el centrado que descentraba) y se corrigieron con causa.

**Cómo responder, según te pregunten:**

| Si preguntan… | Responde con la verdad, en este orden |
|---------------|----------------------------------------|
| «¿Habéis usado IA?» | **Sí, y para qué**: como asistente para aprender y para escribir y documentar; **y que puedes explicar cualquier parte**. Después, **demuéstralo**: ofrece que elijan un fichero |
| «¿Quién escribió esto?» | Lo que sea verdad. Si lo propuso la herramienta y tú lo entiendes y lo has probado, se dice así: «esto lo propuso el asistente; lo entiendo así…, y lo comprobé en el A33» |
| «Explícame esta línea» | Los pasos de la regla de oro de la Parte 2: *qué* → *cómo* → «no recuerdo esa línea exacta, por el nombre hace…» |

**Recomendación clara:** **no negar el uso de IA si se pregunta de frente.** Primero, porque no hace falta (la hoja evalúa si **se entiende**, no con qué herramientas se trabajó); segundo, porque si se niega y luego el evaluador nota el estilo de los comentarios o pregunta algo que no se sabe, **un tema de aprendizaje se convierte en un tema de honestidad**, y eso es lo que de verdad suspende. **Conviene además comprobar la política vigente de la escuela** sobre IA (en la intra o con el personal): esta guía no puede confirmarla.

### Sobre el repositorio de entrega

**Qué es verdad:** el repositorio del campus contiene una **instantánea del código** (`app`, `gradle`, `tools`, ficheros de Gradle y `keystore.properties.example`), **sin `README` ni `docs/`** y **sin el historial de desarrollo**; ese historial está en `github.com/Knowledge82/swifty-proteins`. Si preguntan por qué hay tan pocos *commits* o por qué falta la documentación, la respuesta honesta es esa: **«entregamos una instantánea; el desarrollo con su historial está en este otro repositorio»**. No hace falta más, y no hay que decir lo contrario.

⚠️ **Riesgo concreto:** el evaluador del punto 1 mira **«the project is available in the Git repository»**. Si el repositorio del campus se ve vacío de historia, **ten abierta la página de GitHub** para enseñar el trabajo real si lo piden.

## P3.2 El reparto en pareja

**Qué dice la hoja:** nada sobre el reparto; **todos los puntos se evalúan al estudiante que defiende** y se espera que **cada miembro conozca todo el proyecto**. Por eso no basta con conocer «mi parte».

Preguntas que pueden salir, y lo que tienes que tener preparado **con la verdad de vuestro trabajo** (apúntalo tú, aquí no se inventa):

| Pregunta | Qué tener claro |
|----------|-----------------|
| ¿Qué hizo cada uno? | Una lista honesta, corta, por módulos (auth, parser, 3D, interfaz, pruebas, documentación) |
| ¿Cómo os coordinabais? | Rama `main`, un documento por etapa en `docs/` y la tabla de decisiones D1–D96 como memoria común |
| ¿Cómo sabéis que el otro entiende lo que subió? | La regla del README: *«cada pieza de código se explica línea a línea y se incorpora solo cuando todo el equipo la entiende»* |
| ¿Puede el compañero explicar el módulo X? | **Prepárate para explicar tú los módulos que no hiciste.** Es lo más probable que se pruebe. La Parte 2 está pensada para ello |

⚠️ **Si tu compañero no puede venir o no conoce una parte,** dilo tal cual y céntrate en lo que tú sí puedes defender. Es mejor una respuesta honesta y completa sobre la mitad que una respuesta vaga sobre todo.

## P3.3 El proceso: lo que se hizo y en qué orden

Es un buen relato para «cuéntame cómo fue el proyecto»: **método**, no suerte.

| Fase | Qué se hizo | Evidencia |
|------|-------------|-----------|
| 1. **Entender el enunciado** | Requisitos, no-objetivos y criterios de éxito antes de escribir código | Documento 01 |
| 2. **Spike 3D** | Antes de construir nada, un experimento de **6 hipótesis** (H1–H6) sobre SceneView/Filament en el A33; plan B (OpenGL ES) por si fallaba | Documentos 02, 02a, 02b; D4 |
| 3. **Datos y parser** | Estudiar el formato con el corpus real (1242 ligandos), escribir el parser en tres capas y decidir las políticas **con datos**, no a ojo | Documentos 03, 03a; D10–D13 |
| 4. **Acceso y seguridad** | Cuentas, Argon2id, Keystore, huella con `CryptoObject`, bloqueo al volver | Documentos 05, 05a; D40–D44 |
| 5. **Red y carga** | Errores como valores, caché sin conexión, estado de carga único | Documentos 06, 06a–c, 13; D14–D20, D47 |
| 6. **Escena 3D** | Átomos y enlaces, CPK, gestos, FPS, luz | Documentos 07, 12; D21–D24, D45–D46 |
| 7. **Compartir** | `PixelCopy`, `FileProvider`, galería con `MediaStore` | Documentos 09, 18 |
| 8. **Diseño** | Dirección visual propia («Culto de la Máquina»), iconos, sonidos sintetizados | Documentos 08a–d, 14 |
| 9. **Bonus** | Cuatro modelos, interacciones, rendimiento, formatos, vídeo, comparación | Documentos 15, 16, 19–24 |
| 10. **Verificación y entrega** | Revisión punto por punto contra el enunciado; *release* firmada; entrega al campus | Documentos 25, 27 |

**Lo que lo hace creíble:** cada fase tiene **documento, decisión numerada y prueba**. Y las decisiones se **cambian** cuando los datos o el móvil las contradicen (D25 → D32, D26 → D68, D91…), no se defienden por orgullo.

## P3.4 Lo que salió mal (y cómo se arregló)

Contar fallos reales **suma**: demuestra que se probó de verdad. Los mejores, con su causa:

| Qué pasó | Causa | Cómo se arregló | Lección |
|----------|-------|-----------------|---------|
| El contador de FPS **nunca decía IDLE** en el A33 | Leer el FPS arriba recomponía toda la escena, y las luces de SceneView pedían fotogramas sin parar | Leerlo solo dentro de su propio texto; escena fuera de `BoxWithConstraints`; contador de ancho fijo (D79, D81, D82) | Medir en el móvil real: el ordenador no lo habría mostrado |
| Las moléculas se **descentraban** mientras se montaban | El centrado automático de la biblioteca, combinado con el montaje por lotes | `autoCenterContent = false`: el parser ya las centra (D76) | Dos mecanismos que arreglan lo mismo se pelean |
| Cinco ligandos salían **deshechos** (`HEM`, `HEC`, …) | Sus coordenadas «ideales» tenían hidrógenos a 8–14 Å | Elegir el primer juego «creíble» (ningún enlace > 5 Å) (D13) | Mirar **todo el corpus**, no solo el ligando de prueba |
| `Unresolved reference` al compilar (`drawCircle`, `linearGradient`…) | Se importaron funciones que son **miembros** del `DrawScope` (no importables); las comprobaciones locales sin Android SDK las declaraban como extensiones y por eso pasaban | Quitar los imports y corregir esas comprobaciones; verificado | Una comprobación local solo vale si imita la **forma real** de la API |
| Una prueba falló en una máquina (`theScanlinesFollowThePulse`) | Una constante se había cambiado a mano y la prueba la vigilaba | El efecto se reemplazó; consejo: `git stash` antes de `git pull` | Las pruebas **hacen su trabajo**: avisaron del cambio |
| El **cambio de pantalla** se rechazó seis veces en el móvil | Una animación que en un GIF a cámara lenta se ve bien **no se siente igual a velocidad real** | Se probaron 6 versiones hasta quedarse con el **entrelazado** (200 ms), documentado con GIF | Probar **en el dispositivo**; el GIF solo enseña la forma |
| Un color del código no coincidía con el de la explicación | `Color(0xFF2E6B3E)` en Compose frente a `#1E4A2A` en CSS: son **dos formatos** del mismo tipo de dato (`0xFF` + RGB frente a `#RRGGBB`) | Se aclaró; olvidar el `FF` deja el color **transparente** | Los detalles de formato muerden |
| Un vídeo grabado y la app pasa a segundo plano | SceneView (v4.69.4, leído en su código) para la grabación en `ON_STOP` y **conserva** el MP4 a medias; nuestro `stopRecording()` posterior devuelve `null`, se muestra el error y **no se borra** el fichero (ni siquiera se guardó su ruta) | **Limitación conocida, no corregida** (D97): ocupa unos MB en la carpeta privada hasta desinstalar. Arreglo descrito en el doc 22, §7.1 (guardar el `File` y borrarlo en `finally`; barrer `captures/` antes de grabar) | Todo almacenamiento que crece necesita un límite, y **guardar la ruta de lo que se crea** para poder borrarlo |

## P3.5 Preguntas de visión

| Pregunta | Respuesta (verdadera) |
|----------|----------------------|
| **¿Qué os falta?** | Ver en el A33 lo recién añadido (vídeo, comparación, transiciones, tema claro en 3D) y compilar la *release* con Gradle (P2.11). Y la limitación conocida de la carpeta `captures` (MP4 a medias si la app pasa a segundo plano grabando; descrita y con arreglo en el doc 22, §7.1; no corregida a propósito) |
| **¿Qué haríais distinto?** | Medir antes en el móvil lo que depende del móvil (animaciones) en vez de en GIF; probar la *release* antes y no al final; limitar desde el principio todo almacén que crece |
| **¿Es seguro para producción?** | Para un visor de ligandos con cuentas locales, sí: hash resistente, fichero cifrado, Keystore y bloqueo. Para algo con datos sensibles reales haría falta: recuperación de cuenta, auditoría externa y cuentas en un servidor. **Se dice qué falta** |
| **¿Cómo escala a más ligandos?** | La lista es perezosa (`LazyColumn`), la caché tiene tope de 20 MB y la escena tiene nivel de detalle y montaje por lotes. Con 10× más ligandos, la lista aguanta; lo caro es el 3D de moléculas enormes (proteínas), que pediría **una sola malla** (el plan B de D23) |
| **¿Y proteínas, no solo ligandos?** | Tendrían decenas de miles de átomos: harían falta una malla única, estructura secundaria (hélices y láminas) y otra descarga (`.pdb`/`.cif` macromolecular). Es otro proyecto, y se dice |
| **¿Accesibilidad?** | Texto leído por TalkBack, `contentDescription` en iconos, objetivos táctiles de 48 dp, color + letra en la leyenda (el color nunca va solo), contraste AA probado en los dos temas (D68) |
| **¿Por qué tanto diseño propio?** | La hoja premia UI/UX avanzada y se aprende más; las reglas de diseño van en funciones puras con pruebas (D27) para no romper lo que funciona |

## P3.6 Guion de demostración en el A33

**Objetivo:** enseñar **todos los puntos de la hoja en orden, en 12–15 minutos**, sin riesgos. El orden es el de la hoja, salvo **dos reordenaciones de seguridad**: la huella **bloqueada 30 s** va al final de la parte de biometría, y el **modo avión** al final de la carga.

**Antes de entrar (2 minutos):** los 8 puntos de la «Lista de comprobación» del principio de este documento. Móvil cargado, volumen decidido, cuenta creada, repositorio abierto en el navegador.

| Min | Punto de la hoja | Acción en el móvil | Qué decir (una frase) |
|-----|------------------|--------------------|-----------------------|
| 0 | 1 | Mostrar el repositorio, `ligands.txt`, la URL de RCSB en `LigandRepository` | «Datos `.cif` de RCSB, Android nativo, probado en este A33» |
| 1 | 2 | Cerrar desde Recientes y abrir: **arranque completo** | «Icono adaptativo y pantalla de arranque de 4,2 s, mínimo 1 s» |
| 2 | 3 | Girar el móvil en la lista | «Compose declarativo: se recoloca, no se pierde nada» |
| 3 | 4 | **Crear cuenta** → aceptar huella → Home → volver (login) → **entrar con huella** | «La huella desbloquea una clave del Keystore: no es un booleano» |
| 5 | 6 | Enseñar `PasswordHasher.kt` (Argon2id) y `AccountStore.kt` | «Nunca en claro: hash Argon2id con sal y el fichero cifrado AES-GCM» |
| 6 | 7 | Cerrar sesión, entrar con **contraseña** | «La contraseña funciona siempre; la huella es un extra» |
| 7 | 8 | Home → volver: **pide login** | «Bloqueo en `ON_STOP` del proceso» |
| 8 | 9, 10 | Bajar la lista hasta ZZS; buscar «atp»; tocarlo | «1243 ligandos; el que se abre es el que eliges» |
| 9 | 12 | (Aparece el cráneo y el módem al descargar un ligando **nuevo**) | «Indicador de carga: animación limpia, siempre desaparece» |
| 10 | 13, 14 | Girar y hacer zoom; **leyenda CPK**; `15P` (256 átomos) con el FPS en 60 | «Bolas y varillas con colores CPK; Filament a 60 FPS» |
| 11 | 15 | Tocar átomo → ficha → tocar el vacío → desaparece; dos dedos | «Tooltip con el símbolo; los tres gestos» |
| 12 | 16 | SHARE → **Save to gallery** → abrir la **Galería** → álbum «Swifty Proteins» | «Compartir y guardar en el álbum de fotos» |
| 13 | 17 | MODEL…: los cuatro modelos | «Sin recargar: la molécula ya está en memoria» |
| 14 | 18 | Dos minutos de bonus (ver la fila al final del §18) | «Lo más útil: resaltado por elemento, regla, `.glb`, offline» |
| 16 | 11 | **`UNL`**: «Ligand not found (404)…»; luego **modo avión** + un ligando nunca abierto: «No internet…» | «Cada fallo tiene su popup con el motivo» |
| 17 | 5 | **Al final**: dedo no registrado **5 veces** → «Too Many Attempts» | «El dedo suelto lo avisa el sistema; el error final lo avisamos nosotros» |

> Los puntos 11 y 5 van **al final** a propósito: el modo avión estropea el resto de la demo (la red) y el bloqueo de la huella dura 30 s.

## P3.7 Plan B: si algo falla delante del evaluador

La hoja dice que, si **falla la compilación, el arranque o los requisitos previos, la evaluación se para**. Lo demás se puede recuperar.

| Si falla… | Haz esto |
|-----------|----------|
| **No compila en el ordenador del campus** | Comprueba `JAVA_HOME` (JDK 21), `sdk.dir` en `local.properties` y `GRADLE_USER_HOME` (`~/goinfre`). Tener **antes** hecho `./gradlew :app:assembleDebug` en esa máquina (puntos 2 y 8 de la lista del principio) |
| **El móvil no se detecta (`adb devices` vacío)** | Cable de datos, depuración USB, autorizar el ordenador. Plan B: el **emulador** ya creado y la APK ya instalada en el A33 |
| **No hay red en la sala** | Es el caso del punto 11, pero no debe romper el resto: **abre antes** unos cuantos ligandos (ATP, `15P`, uno grande): salen de la caché sin red y se ven en 3D. El indicador de carga (punto 12) se enseña intentando abrir uno **nuevo**: el diálogo se ve hasta que falla |
| **La huella no responde** | Contraseña (punto 7). Si el sensor se ha bloqueado (30 s), esperar o desbloquear el móvil con el PIN |
| **Una animación o función nueva falla** | **No la enseñes.** Muestra lo probado; di que está implementada y que aún no se ha validado en el dispositivo |
| **Se cierra la app** | `adb logcat -s SwiftyProteins` (los avisos de la app). Reabrir; la caché y las cuentas se conservan |
| **El evaluador pide ver una línea concreta** | Abre el fichero por el **mapa de P2.2**; aplica la regla de oro. Si no recuerdas: «por el nombre, hace X» |

## P3.8 Si piden la defensa en inglés

Doce frases listas (la hoja está en inglés):

1. *“It's a native Android app written in Kotlin, with Jetpack Compose for the UI and Filament, through SceneView, for the 3D rendering.”*
2. *“We download the ligand's `.cif` file from RCSB, and a parser we wrote ourselves, in three layers, turns it into atoms and bonds.”*
3. *“Passwords are never stored: only an Argon2id hash with a random salt per account, inside a file that is encrypted with a key from the Android Keystore.”*
4. *“The fingerprint doesn't return a boolean: it unlocks a Keystore key that decrypts a random token. Without a valid fingerprint the key can't be used.”*
5. *“The app locks every time it goes to the background, so going home and coming back always asks for the login.”*
6. *“The list is a lazy list: it only composes the rows that are visible.”*
7. *“Every failure is a value, not an exception: no connection, timeout, not found, corrupt file… each one has its own popup.”*
8. *“Each atom is a sphere and each bond a cylinder; tapping uses a collision shape, and the app shows the element symbol.”*
9. *“To capture the 3D view we use PixelCopy, because a normal screenshot of a GPU surface comes out black.”*
10. *“The four models are switched live, without reloading: the molecule stays in memory and we only redraw it.”*
11. *“We used an AI assistant as a learning and development tool, and I can explain any part of the code.”*
12. *“That part I haven't verified on the device yet, so I won't claim it works.”*

## P3.9 Cómo entrenar

La preparación que de verdad funciona **no es releer**: es **contestar en voz alta**. Un plan de tres rondas:

| Ronda | Qué hacer | Resultado |
|-------|-----------|-----------|
| **1 · Recorrido** | Cuenta el recorrido de dos minutos (P2.1) **sin mirar**. Repite hasta que no tropieces | Tienes el mapa en la cabeza |
| **2 · Preguntas de la hoja** | Un simulacro de los 18 puntos de la Parte 1, con **demo real en el A33** y cronómetro | Sabes cuánto dura y dónde te atascas |
| **3 · Código al azar** | Un compañero (o un asistente) abre **un fichero al azar** y dice «explícame esto». Tres minutos por fichero; regla de oro | Practicas lo único que no se puede improvisar |

**Cómo hacer de evaluador:** quien examina sigue la hoja, pide **enseñar** cada cosa, repregunta sobre el código y **corrige directamente** las respuestas flojas. Se puede hacer por temas (solo seguridad, solo parser…) o el simulacro completo.
