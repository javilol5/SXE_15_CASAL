# ParguelaPlus Reparaciones (`parguela_reparaciones`)

Módulo propio de Odoo 19 para gestionar las reparaciones de equipos en el taller de **ParguelaPlus** (menú **Taller → Gestión → Reparaciones**).

## 1. Hito 1. Entorno y esqueleto

Configuración del entorno de desarrollo con bind mount en `docker-compose.yml`, `odoo.conf` propio, generación del esqueleto con `odoo scaffold`, ajuste de permisos, inicialización del repositorio Git y primera instalación del módulo en `taller_dev`.

![](capturas/3.png)
*Vista en VS Code del fichero `docker-compose.yml` con los volúmenes configurados (`./config:/etc/odoo` y `./extra-addons:/mnt/extra-addons`) y los servicios de base de datos, Odoo 19 y pgAdmin.*

![](capturas/4.png)
*Fichero `__manifest__.py` del módulo `parguela_reparaciones` con los metadatos del autor, versión `19.0.1.0.0`, dependencia `base` y `application: True`.*

![](capturas/1.png)
*Módulo `ParguelaPlus Reparaciones` (`parguela_reparaciones`) localizado en la vista de Aplicaciones de Odoo 19.*

![](capturas/2.png)
*Ficha de información del módulo mostrando autor, categoría (`Servicios`), nombre técnico (`parguela_reparaciones`), licencia (`LGPL versión 3`) y versión (`19.0.1.0.0`).*

> **Pendiente de añadir (Hito 1):** captura de `cat /etc/odoo/odoo.conf` dentro del contenedor y captura de `ls -l` comprobando la titularidad de los ficheros a nombre del usuario del sistema.

---

## 2. Hito 2. Modelo

Definición del modelo `parguela.reparacion` en `models/models.py` con sus campos y reglas de acceso en `security/ir.model.access.csv` para usuarios internos (`base.group_user`), generando la tabla `parguela_reparacion` en PostgreSQL.

![](capturas/8.png)
*Explorador de pgAdmin mostrando la tabla `parguela_reparacion` creada en PostgreSQL dentro del esquema `public`.*

![](capturas/9.png)
*Listado de modelos en Odoo (modo desarrollador) donde figura `parguela.reparacion` con la descripción `Reparación de un equipo`.*

> **Pendiente de añadir (Hito 2):** captura desplegando `Columns` de `parguela_reparacion` en pgAdmin y captura del detalle/ficha del modelo `parguela.reparacion` donde se visualicen sus campos.

---

## 3. Hito 3. Pantallas

Creación en `views/views.xml` de la vista de lista (`<list>`), la vista de formulario (`<form>`), la acción de ventana (`ir.actions.act_window`) y la jerarquía de menús **Taller → Gestión → Reparaciones**, comprobando el campo obligatorio y registrando las tres reparaciones iniciales (`REP-001`, `REP-002` y `REP-003`).

![](capturas/5.png)
*Vista de lista de Reparaciones (`Taller → Gestión → Reparaciones`) con los tres registros creados (`REP-001`, `REP-002` y `REP-003`).*

![](capturas/6.png)
*Vista de formulario de la reparación `REP-001` con sus campos agrupados en «Cliente y equipo», «Taller» y la descripción de la avería.*

![](capturas/7.png)
*Aviso de validación de Odoo (`Faltan campos obligatorios`) al intentar guardar un registro dejando vacío el campo `Cliente`.*

> **Pendiente de añadir (Hito 3):** captura del menú **Taller** desplegado en el selector/menú de aplicaciones.

---

## 4. Hito 4. Búsqueda y ciclo

Incorporación de la vista de búsqueda (`<search>`) con campos de búsqueda, filtros (`Pendientes` y `En garantía`) y agrupación por `Estado`, seguida de la prueba completa de desinstalación, comprobación en base de datos, reinstalación y alta de `REP-001`.

![](capturas/10.png)
*Búsqueda por «Número de serie» con el valor `HW001`, devolviendo las dos reparaciones coincidentes (`REP-001` y `REP-003`).*

![](capturas/11.png)
*Lista de reparaciones con los criterios `Número de serie: HW001`, filtro `Pendientes` y agrupación por `Estado` aplicada.*

![](capturas/12.png)
*Vista de Aplicaciones tras desinstalar el módulo: `ParguelaPlus Reparaciones` vuelve a mostrarse disponible para `Activar` y el menú de taller ya no aparece.*

![](capturas/13.png)
*Vista en pgAdmin tras desinstalar el módulo, comprobando que la tabla `parguela_reparacion` ha sido eliminada de la base de datos.*

![](capturas/14.png)
*Lista de Reparaciones tras reinstalar el módulo (`Activar`) y dar de alta nuevamente el registro `REP-001`.*

> **Pendiente de añadir (Hito 4):** captura mostrando únicamente el filtro `Pendientes` aplicado sobre el listado.

---

## 5. Incidencias

| Fecha | Síntoma | Causa | Solución |
| :--- | :--- | :--- | :--- |
| 17/12/2026 | `IndentationError: expected an indented block after class definition on line 2` al cargar `models/models.py` | Las líneas del cuerpo de la clase `Reparacion` no estaban indentadas bajo `class Reparacion(models.Model):` | Se aplicó la sangría correcta (4 espacios) en `models/models.py`, se reinició el contenedor (`docker restart odoo19-odoo-1`) y se actualizó el módulo |
| 17/12/2026 | Avisos `The model parguela.reparacion has no _description` y `Missing not-null constraint` en los logs | Código o actualización del módulo pendiente de recargar/aplicar tras editar el modelo | Se revisó `_description` en `models/models.py`, se reinició el servicio y se actualizó el módulo en Aplicaciones |

---

## 6. Declaración de uso de IA

- **Herramienta utilizada:** Asistente de IA (Gemini).
- **Para qué se usó:** Para guiar el paso a paso de la tarea, diagnosticar errores de registro/indentación a partir de los logs de Docker, redactar este `README.md` y organizar las capturas por hitos.
- **Qué se cambió de su salida:** Se adaptaron los comandos al nombre real del contenedor (`odoo19-odoo-1`), se revisaron los archivos del módulo y se asociaron las capturas reales (`1.png` a `14.png`) a cada apartado.