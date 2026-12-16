# UTEQ App - Android Application

Aplicación móvil desarrollada para Android en **Kotlin**, que implementa un sistema de navegación mediante **Navigation Drawer** (menú lateral deslizante), **Jetpack Navigation Component**, y múltiples secciones informativas y de gestión institucionales (**UTEQ**).

---

## 📱 Características Principales

- **Menú Lateral (Navigation Drawer):** Acceso rápido a todas las secciones de la aplicación con una cabecera personalizada que incluye el perfil de usuario y el logotipo institucional de la UTEQ.
- **Jetpack Navigation Component:** Arquitectura basada en un grafo de navegación centralizado (`nav_graph.xml`) y fragmentos (`Fragments`).
- **Secciones de la App:**
  - **Inicio:** Pantalla principal de bienvenida.
  - **Clientes:** Módulo de gestión de clientes con opción para ver detalles (`DetalleFragment`).
  - **Productos:** Catálogo o sección de productos.
  - **Noticias UTEQ:** Sección informativa con las últimas noticias de la universidad.
  - **Revistas UTEQ:** Acceso a publicaciones y revistas científicas/académicas.
  - **Videos UTEQ:** Contenido multimedia y videos institucionales.
  - **TikTok UTEQ:** Enlaces o contenido de redes sociales oficiales.
- **Diseño Adaptativo & Edge-to-Edge:** Implementación moderna con barras de sistema transparentes e insets configurados correctamente en `MainActivity`.

---

## 🖼️ Capturas de Pantalla (Screenshots)

A continuación se muestran las diferentes vistas y flujos de la aplicación:

### 1. Pantalla de Inicio
Vista principal al abrir la aplicación.
![Pantalla de Inicio](screenshots/inicio.png)

### 2. Menú de Navegación Lateral (Drawer)
Desplegable con la información del usuario y las opciones principales de navegación.
![Menú Lateral](screenshots/menu_lateral.png)

### 3. Sección Clientes
Vista del módulo de clientes con opción para ver detalles.
![Clientes](screenshots/clientes.png)

### 4. Sección Productos
Vista del catálogo de productos.
![Productos](screenshots/productos.png)

### 5. Noticias UTEQ
Sección de noticias institucionales.
![Noticias UTEQ](screenshots/noticias.png)

### 6. Revistas UTEQ
Sección de publicaciones académicas.
![Revistas UTEQ](screenshots/revistas.png)

### 7. Videos UTEQ
Módulo de videos y multimedia.
![Videos UTEQ](screenshots/videos.png)

### 8. TikTok UTEQ
Sección de contenido multimedia de TikTok.
![TikTok UTEQ](screenshots/tiktok.png)

---

## 🛠️ Tecnologías y Librerías Utilizadas

- **Lenguaje:** Kotlin
- **UI / Material Design:** Material Components for Android (`MaterialToolbar`, `NavigationView`, `DrawerLayout`)
- **Arquitectura de Navegación:** Android Jetpack Navigation (`NavHostFragment`, `NavController`, `AppBarConfiguration`)
- **Diseño de Pantallas:** XML Layouts & Fragments
- **Compatibilidad:** Soporte para Edge-to-Edge (`enableEdgeToEdge`, `WindowInsetsCompat`)

---

## 📂 Estructura del Código Fuente (`app/src/main`)

- **`java/com/example/myapplication/`**
  - `MainActivity.kt`: Actividad principal que coordina el Toolbar, el DrawerLayout y el NavController.
  - `HomeFragment.kt`, `ClientesFragment.kt`, `DetalleFragment.kt`, `ProductosFragment.kt`, `NoticiasFragment.kt`, `RevistasFragment.kt`, `VideosFragment.kt`, `TikTokFragment.kt`: Fragmentos correspondientes a cada pantalla.
- **`res/navigation/`**
  - `nav_graph.xml`: Definición de las rutas de navegación y acciones entre fragmentos.
- **`res/layout/`**
  - `activity_main.xml`: Estructura principal con `DrawerLayout`, `NavigationView` y `FragmentContainerView`.
  - `nav_header.xml`: Diseño de la cabecera del menú lateral.
  - Archivos de diseño para cada fragmento (`fragment_home.xml`, `fragment_clientes.xml`, etc.).
- **`res/drawable/`**
  - Recursos gráficos incluyendo `header_uteq.png`, `me.png` e iconos vectoriales personalizados.

---

## 🚀 Cómo Ejecutar el Proyecto

1. Clonar o descargar el repositorio en tu equipo.
2. Abrir **Android Studio**.
3. Seleccionar **File > Open** y elegir la carpeta raíz del proyecto (`MyApplication3`).
4. Esperar a que Gradle sincronice las dependencias.
5. Conectar un dispositivo físico con depuración USB habilitada o iniciar un emulador Android (API 24 o superior).
6. Hacer clic en el botón **Run ▶️** (`Shift + F10`) en Android Studio.

---
*Desarrollado con fines académicos e institucionales para UTEQ.*
