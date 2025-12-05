# 🎬 Ejercicio Práctico: Catálogo Dinámico de Películas (Sesión 1h)

## 🎯 Objetivo

Crear una interfaz web para el Catálogo Cinemania que muestre y filtre dinámicamente una lista de 100 películas (suministradas en un arreglo JavaScript).

## 📚 Requisitos Técnicos y Entregable

La solución debe tener una estructura semántica:
assets
|-js
|-css
index.html

**Framework**: Utilizar Bootstrap 5 (vía CDN) para toda la maquetación y estilos.
**Datos**: El arreglo de 100 objetos moviesData (con claves en inglés) será proporcionado.

## 📝 Tareas a Implementar (Pasos de Desarrollo)

### 1. Maquetación Base (HTML & Bootstrap)

- Crear la estructura HTML básica con el enlace al CDN de Bootstrap 5.
- Implementar un contenedor principal `.container`.
- Crear un título principal `<h1>`.
- Definir un formulario que contenga:
- Un campo de texto `<input>` con el ID #searchInput.
- Un checkbox `<input type="checkbox">` con el ID #availableOnlyCheckbox.
- Crear un contenedor vacío `<div>` con el ID #moviesContainer que actuará como la grilla de resultados.

### 2. Pre-Procesamiento de Datos (JavaScript)

- Iterar sobre el arreglo moviesData.
- Para cada objeto de película, añadir una nueva propiedad: imageUrl.
- El valor de imageUrl debe ser una URL de imagen placeholder (dummy image) generada con el título de la película.
- Formato de URL: https://dummyimage.com/600x400/000/fff&text=Título+de+la+Película (asegurar el formateo correcto de espacios en el título para la URL).

### 3. Renderizado Inicial y Condicional (JavaScript)

- Crear una función principal, `renderMovies(movies)`, que se encargue de inyectar las tarjetas en el DOM.
  \*Dentro de la función:
- Vaciar el contenido actual de `#moviesContainer`.
- Recorrer el arreglo recibido (movies).

- Por cada película, construir una Tarjeta de Bootstrap `.card` usando una grilla responsiva (ej: 4 columnas en desktop: col-lg-3, 2 columnas en tablet: col-md-6, 1 columna en móvil: col-12).
- La tarjeta debe mostrar: la imagen pre-procesada (imageUrl), el title, la synopsis y el estado de disponibilidad (isAvailable).
- Añadir un distintivo visual (ej: una badge o clase de color) a las tarjetas si la película no está disponible (isAvailable: false).
- Ejecutar `renderMovies()` con el arreglo original al cargar la página.

### 4. Implementación de Filtros (JavaScript Event Listeners)

**Búsqueda por Título:**

- Asociar un event listener al input #searchInput (evento input o keyup).
- Al escribir, filtrar el arreglo original moviesData por la coincidencia en el campo title.
- Llamar a `renderMovies()` con el resultado filtrado.

**Filtrado por Disponibilidad:**

- Asociar un event listener al checkbox #availableOnlyCheckbox (evento change).
- Al cambiar el estado, filtrar el arreglo devuelto por la búsqueda (o el original si no hay búsqueda) para incluir solo aquellas películas donde isAvailable es true.
- Llamar a `renderMovies()` con el nuevo subconjunto de datos.
