# Reflexión sobre Desarrollo Front-End y Arquitectura de Proyecto

Este documento detalla la filosofía de diseño, las metodologías de trabajo y la organización técnica de archivos utilizada en este proyecto.

## 1. El Rol del Desarrollador Front-End

El rol del desarrollador front-end se fundamenta en entregar dos pilares esenciales para la experiencia del usuario:

- **Estética:** Una interfaz visualmente atractiva es clave para captar la atención del usuario. Ya sea para promocionar productos, servicios o facilitar la lectura en blogs y periódicos, la organización visual y el diseño son fundamentales para una comunicación efectiva.
- **Comodidad (Usabilidad):** La interactividad debe ser fluida, didáctica y sencilla. Una página web funcional permite al visitante navegar sin fricciones, logrando un equilibrio perfecto entre lo visual y lo operativo.

## 2. Metodología BEM (Block, Element, Modifier)

He seleccionado la metodología **BEM** por las siguientes razones:

- **Curva de aprendizaje:** Es un sistema intuitivo y sencillo de manejar desde las etapas iniciales del aprendizaje.
- **Modularidad:** Permite una estructura lógica que facilita la organización de las hojas de estilo.
- **Nomenclatura Clara:** Al invocar clases mediante una nomenclatura en cascada lógica, se evita el conflicto de estilos y se mejora la legibilidad del código CSS.

## 3. Estructura de Carpetas y Lógica del Proyecto

El proyecto sigue una organización basada en la separación de responsabilidades, utilizando el **patrón 7-1 de Sass** para la escalabilidad.

### `/Assets`

Contiene los recursos estáticos del sitio:

- **`css/`**: Hojas de estilo compiladas.
- **`image/`**: Recursos visuales y gráficos.
- **`js/`**: Archivo `script.js` con la lógica del carrusel.
- **`video/`**: Archivo de video utilizado como fondo dinámico (_background loop_).

### `/Scss` (Patrón 7-1)

La lógica de estilos se divide en 7 carpetas específicas para mantener un código limpio:

1.  **`abstracts/`**: Contiene herramientas globales.
    - `_mixins.scss`: Gestión de Media Queries.
    - `_variables.scss`: Definiciones de paletas de colores (reservado para futuras personalizaciones).
2.  **`base/`**: Estilos globales iniciales.
    - `_elements.scss`: Control del video background.
    - `_fonts.scss`: Tipografías, tamaños y colores base.
    - `_reset.scss`: Normalización de estilos del navegador.
3.  **`components/`**: Pequeñas piezas de interfaz.
    - `_buttons.scss`: Estilos para botones personalizados (Pure CSS).
    - `_cards.scss`: (Estructura base para uso futuro).
    - `_carrousel.scss`: Dimensiones y comportamiento visual del carrusel.
4.  **`layout/`**: Estructura general de la página.
    - `_grid.scss`: Sistema de rejillas.
    - `_header.scss`: Configuración de la barra de navegación (Navbar).
5.  **`pages/`**: Estilos específicos para vistas únicas (actualmente sin uso, preparado para expansión).
6.  **`themes/`**: Preparado para la implementación futura de un modo oscuro (_Dark Mode_).
7.  **`vendors/`**: Estilos de librerías externas.
    - `_bootstrap.scss`: Archivo para sobreescribir estilos de Bootstrap 4.

### Archivo Maestro

- **`_main.scss`**: Actúa como el orquestador del proyecto, importando todos los archivos parciales mencionados anteriormente para compilar el archivo CSS final.
