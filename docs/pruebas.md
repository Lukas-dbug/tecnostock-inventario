# Plan y registro de pruebas - TecnoStock

## 1. Entorno
- XAMPP (Apache, PHP 8.3, MariaDB) en Windows, navegador Chrome.
- Base creada con `database/tecnostock.sql` y cargada con `database/datos_prueba.sql`.
- Usuario de prueba: `encargado@tecnostock.cl` / `Admin123`.

## 2. Datos de prueba relevantes
| Producto | Situación | Para qué sirve |
|---|---|---|
| CAB-002 | Stock 4, mínimo 5 | Alerta de stock bajo |
| AUD-002 | Stock 3, mínimo 5 | Alerta de stock bajo |
| PER-002 | Stock 5, mínimo 5 | Caso límite: no debe alertar |
| PER-003 | Inactivo, con movimientos | Regla RN-05 |
| CAB-001 | Con movimientos | Comprobar que la base impide borrarlo |

## 3. Casos de prueba
Resultado: **OK** o **FALLÓ**. Las capturas se guardan en `docs/evidencias/` con el código del caso (por ejemplo `CP-01.png`).

| ID | Requisito | Caso | Resultado esperado | Resultado |
|---|---|---|---|---|
| CP-01 | RF-01 | Iniciar sesión con credenciales correctas | Entra al listado y muestra el nombre del usuario | Pendiente |
| CP-02 | RF-01 | Iniciar sesión con clave incorrecta | Mensaje "Correo o clave incorrectos." | Pendiente |
| CP-03 | RF-01 | Enviar el login vacío o con correo mal escrito | Campos en rojo; no se envía | Pendiente |
| CP-04 | RF-01 | Abrir `productos/index.php` sin sesión | Redirige a `login.php` | Pendiente |
| CP-05 | RF-02 | Crear un producto con datos válidos | Aviso de éxito y aparece en el listado | Pendiente |
| CP-06 | RN-01 | Crear un producto con código existente (`CAB-001`) | Error del servidor: "Ya existe un producto con ese código." | Pendiente |
| CP-07 | RN-02 | Crear un producto con precio `-5` | Error de precio negativo | Pendiente |
| CP-08 | RN-02 | Crear un producto con stock mínimo `-1` | Error de stock negativo | Pendiente |
| CP-09 | RF-02 | Guardar el formulario con campos obligatorios vacíos | Mensajes de error; no se crea | Pendiente |
| CP-10 | RF-03 | Consultar el listado | Muestra todos los productos con estado y stock | Pendiente |
| CP-11 | RF-04 | Buscar por nombre, código, categoría y texto inexistente | Filtra correctamente; sin coincidencias muestra "No se encontraron productos." | Pendiente |
| CP-12 | RF-05 | Editar precio, descripción, categoría y stock de un producto | Aviso de éxito y datos actualizados en el listado | Pendiente |
| CP-13 | RF-05 | Intentar modificar el código en la edición | El campo está bloqueado y el servidor ignora cambios | Pendiente |
| CP-14 | RF-05 | Abrir `editar.php` con un id inexistente y con el de un producto inactivo | Vuelve al listado con un aviso | Pendiente |
| CP-15 | RF-06 | Desactivar un producto (cancelando y aceptando la confirmación) | Cancelar no hace nada; aceptar lo deja "Inactivo" y sin botones | Pendiente |
| CP-16 | RN-05 | Verificar que el producto desactivado sigue en la base; intentar `DELETE` de un producto con movimientos | La fila existe con `estado = 0`; la base rechaza el DELETE (clave foránea) | Pendiente |
| CP-17 | RF-07 | Registrar una entrada | El stock aumenta y el movimiento aparece en el historial | Pendiente |
| CP-18 | RF-07 | Registrar una salida válida | El stock disminuye y el movimiento aparece en el historial | Pendiente |
| CP-19 | RN-04 | Registrar una salida mayor al stock (con y sin JavaScript) | Se rechaza; el stock no cambia | Pendiente |
| CP-20 | RN-02 | Registrar movimientos con cantidad `0` y `-3` | Error de cantidad; no se registra | Pendiente |
| CP-21 | RN-03 | Revisar el historial de un movimiento nuevo | Muestra fecha, tipo, cantidad, producto y usuario | Pendiente |
| CP-22 | RN-06 | Ejecutar la consulta de integridad (stock vs. suma de movimientos) | Ambas columnas coinciden en todas las filas | Pendiente |
| CP-23 | RF-08 | Dejar un producto bajo su mínimo | Fila roja, badge "Stock bajo" y aviso amarillo con el total | Pendiente |
| CP-24 | RF-08 | Producto con stock igual al mínimo (`PER-002`) | No alerta (la regla es "menor que") | Pendiente |
| CP-25 | RF-06 | Abrir el selector de productos al registrar un movimiento | No aparecen productos inactivos | Pendiente |
| CP-26 | Seguridad | Borrar el campo oculto `csrf` y enviar un formulario (crear, editar o movimiento) | Responde "Solicitud no válida" y no guarda nada | Pendiente |
| CP-27 | RNF-03 | Desactivar JavaScript y enviar datos inválidos | El servidor muestra los mismos errores | Pendiente |
| CP-28 | Errores | Apagar MySQL y abrir el sistema | Mensaje general, sin detalles técnicos | Pendiente |
| CP-29 | RNF-02 | Buscar el texto `' OR '1'='1` | Se trata como texto: sin error y sin resultados | Pendiente |
| CP-30 | RNF-04 | Reducir el ancho de la ventana a tamaño de celular | Menú plegable y tabla con scroll horizontal | Pendiente |
| CP-31 | RN-03 | Cambiar el stock desde Editar (subir y bajar) | Se registra un movimiento de ajuste con el usuario responsable | Pendiente |
| CP-32 | RN-06 | Editar solo precio o descripción | No se genera ningún movimiento | Pendiente |

## 4. Defectos encontrados y corregidos
| Defecto | Cómo se detectó | Corrección (commit) |
|---|---|---|
| Descuadre de stock en CAB-002 (diferencia de 6) | Consulta de integridad | Ajuste automático de stock al editar (`feat(productos)...`), y regularización con un movimiento de ajuste |
| `index.php` raíz con el listado de productos | Prueba de acceso a `localhost/tecnostock/` | `fix: corregir index.php raíz y listado de productos` |
| `productos_funciones.php` en la carpeta `productos` | Error fatal al abrir Editar | `fix: mover productos_funciones.php a la carpeta includes` |
| Avisos de confirmación no se mostraban | Al registrar un movimiento | `fix(ui): mostrar avisos de confirmacion y resaltar menu activo` |

Agrega aquí cualquier otro defecto real que encuentres, con su commit `fix(...)`.