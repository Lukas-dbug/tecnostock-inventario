# Análisis de requerimientos - TecnoStock

## 1. Problema
TecnoStock comercializa accesorios tecnológicos y registra sus productos
en una planilla. Esto ha provocado códigos duplicados, errores en las
cantidades disponibles y poca claridad sobre el stock real.

## 2. Objetivo
Construir una aplicación web, ejecutable en servidor local, que centralice
el catálogo de productos y controle sus entradas y salidas de existencias,
conservando la integridad de la información.

## 3. Alcance
**Incluye:** inicio de sesión, gestión de productos (crear, listar, buscar,
editar, desactivar), registro de movimientos de stock y alerta de stock bajo.

**No incluye:** gestión de usuarios desde la interfaz (los usuarios se
registran previamente en la base de datos), ventas, facturación, reportes
avanzados ni despliegue en internet.

## 4. Actor
| Actor | Responsabilidad |
|---|---|
| Encargado de inventario | Administra productos, categorías y movimientos de existencias. |

## 5. Requerimientos funcionales
| ID | Requerimiento |
|---|---|
| RF-01 | Iniciar sesión con un usuario previamente registrado. |
| RF-02 | Registrar productos con código, nombre, categoría, descripción, precio, stock actual y stock mínimo. |
| RF-03 | Consultar el listado de productos. |
| RF-04 | Buscar productos por nombre, código o categoría. |
| RF-05 | Modificar precio, descripción, categoría y cantidades de un producto. |
| RF-06 | Desactivar productos que ya no se comercializan. |
| RF-07 | Registrar entradas y salidas de existencias. |
| RF-08 | Mostrar una alerta cuando el stock actual sea menor que el stock mínimo. |

## 6. Reglas de negocio
| ID | Regla |
|---|---|
| RN-01 | El código de producto no puede repetirse. |
| RN-02 | Precio, stock actual, stock mínimo y cantidad de un movimiento no pueden ser negativos. |
| RN-03 | Todo movimiento registra fecha, tipo, cantidad, producto y usuario responsable. |
| RN-04 | Una salida no puede dejar el stock bajo cero. |
| RN-05 | Un producto con movimientos se desactiva; no se elimina físicamente. |
| RN-06 | El stock se actualiza automáticamente tras cada entrada o salida válida. |

## 7. Requerimientos no funcionales
| ID | Requerimiento |
|---|---|
| RNF-01 | Funcionar en servidor local (XAMPP: Apache, PHP 8 y MySQL). |
| RNF-02 | Usar PDO con consultas preparadas. |
| RNF-03 | Validar en JavaScript (cliente) y repetir las validaciones en PHP (servidor). |
| RNF-04 | Interfaz comprensible para un usuario no técnico y responsiva (Bootstrap). |
| RNF-05 | No usar frameworks complejos. |

## 8. Trazabilidad
Relación entre lo solicitado, lo implementado y la evidencia (casos en `docs/pruebas.md`).

| Requisito | Implementación | Pruebas |
|---|---|---|
| RF-01 | `login.php`, `logout.php`, `includes/auth.php`, `assets/js/login.js` | CP-01 a CP-04 |
| RF-02 | `productos/crear.php`, `productos/_form.php`, `includes/productos_funciones.php`, `assets/js/producto.js` | CP-05 a CP-09 |
| RF-03 | `productos/index.php` | CP-10 |
| RF-04 | `productos/index.php` (consulta preparada con LIKE) | CP-11, CP-29 |
| RF-05 | `productos/editar.php`, `productos/_form.php` | CP-12 a CP-14, CP-31 |
| RF-06 | `productos/desactivar.php`, `productos/index.php` | CP-15, CP-25 |
| RF-07 | `movimientos/registrar.php`, `movimientos/index.php`, `includes/movimientos_funciones.php`, `assets/js/movimiento.js` | CP-17, CP-18 |
| RF-08 | `productos/index.php`, `movimientos/registrar.php` | CP-23, CP-24 |
| RN-01 | `UNIQUE` en `productos.codigo` (`database/tecnostock.sql`) y `validar_producto()` | CP-06 |
| RN-02 | `CHECK` en la base, validaciones PHP y JavaScript | CP-07, CP-08, CP-20 |
| RN-03 | Tabla `movimientos` (campos obligatorios y claves foráneas), `registrar_movimiento()` y ajuste al editar | CP-21, CP-31 |
| RN-04 | `registrar_movimiento()` y `CHECK (stock_actual >= 0)` | CP-19 |
| RN-05 | `desactivar.php` (cambia `estado`) y claves foráneas `ON DELETE RESTRICT` | CP-15, CP-16 |
| RN-06 | `registrar_movimiento()`: movimiento y stock en una transacción | CP-22, CP-32 |
| RNF-01 | XAMPP (Apache, PHP 8, MariaDB) | Todas |
| RNF-02 | PDO con consultas preparadas en todo el código | CP-29 |
| RNF-03 | Validación en JavaScript y repetida en PHP | CP-03, CP-27 |
| RNF-04 | HTML5 + Bootstrap 5, diseño responsivo | CP-30 |
| RNF-05 | Sin frameworks: PHP, JavaScript y Bootstrap por CDN | n/a |