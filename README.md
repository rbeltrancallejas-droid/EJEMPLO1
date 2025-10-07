# 📚 Sistema de Gestión de Biblioteca - Base de Datos

Este proyecto representa el modelo de base de datos para un **Sistema de Gestión de Biblioteca**, diseñado para administrar libros, copias físicas, versiones digitales, préstamos, reservas, usuarios, editoriales y categorías.

---

## 🗂️ Estructura de la Base de Datos

La base de datos contiene las siguientes tablas principales:

### 1. `libro`
Contiene la información bibliográfica de los libros.

- `id_libro` (PK)
- `titulo_libro`
- `autor_libro`
- `anio_publicacion_libro`
- `isbn_libro`
- `id_editorial` (FK → editorial)
- `id_categoria` (FK → categoria)
- `numero_paginas`
- `precio`

---

### 2. `editorial`
Información sobre las editoriales de los libros.

- `id_editorial` (PK)
- `nombre_editorial`
- `pais_editorial`

---

### 3. `categoria`
Clasificación temática de los libros.

- `id_categoria` (PK)
- `nombre_categoria`
- `pais_categoria`

---

### 4. `copia_fisica`
Representa las copias físicas de un libro disponibles en la biblioteca.

- `id_copia_fisica` (PK)
- `estado_copia_fisica`
- `ubicacion_copia_fisica`
- `id_libro` (FK → libro)

---

### 5. `version_digital`
Registra las versiones digitales de los libros disponibles.

- `id_digital` (PK)
- `url_digital`
- `formato_digital`
- `tamano_digital_bytes`
- `id_libro` (FK → libro)

---

### 6. `usuario`
Información de los usuarios que interactúan con el sistema.

- `id_usuario` (PK)
- `nombre_usuario`
- `tipo_usuario` (enum o tipo definido)
- `correo_usuario`
- `lugar_proveniencia_usuario`
- `edad`

---

### 7. `prestamo`
Registra los préstamos de copias físicas de libros a usuarios.

- `id_prestamo` (PK)
- `fecha_inicio_prestamo`
- `fecha_devolucion_prestamo`
- `estado_prestamo`
- `id_usuario` (FK → usuario)
- `id_libro` (FK → libro)
- `id_copia_fisica` (FK → copia_fisica)

---

### 8. `reserva`
Registra las reservas hechas por los usuarios para libros.

- `id_reserva` (PK)
- `fecha_reserva`
- `estado_reserva`
- `id_libro` (FK → libro)
- `id_usuario` (FK → usuario)

---

## 🔗 Relaciones Clave

- Un **libro** pertenece a una **editorial** y a una **categoría**.
- Un **libro** puede tener múltiples **copias físicas** y **versiones digitales**.
- Los **usuarios** pueden realizar **préstamos** y **reservas**.
- Cada **préstamo** está relacionado con un **usuario**, un **libro** y una **copia física** específica.
- Cada **reserva** está relacionada con un **usuario** y un **libro**.

---

## 📌 Consideraciones

- El sistema diferencia entre copias físicas y versiones digitales.
- Las relaciones permiten gestionar disponibilidad, seguimiento y reservas de libros.
- El diseño permite futuras ampliaciones como historial de préstamos, penalizaciones, y más tipos de usuarios.

---

## 🧱 Requerimientos Técnicos (Sugerido)

- Sistema de gestión de base de datos: PostgreSQL
- Uso de claves foráneas para mantener integridad referencial
- Tipos personalizados (ej. `tipo_usuario`) pueden requerir definición previa

---

## 🚀 Próximos Pasos

- Implementar vistas para estadísticas de uso y préstamos.
- Crear procedimientos almacenados para automatizar renovaciones y alertas.
- Añadir autenticación y roles de usuario en el sistema de software que consuma esta base.

---

## 🛠 Autoría y Licencia

Diseñado por [Tu Nombre / Equipo]  
Licencia: MIT / GPL / Otra

# Mi proyecto
