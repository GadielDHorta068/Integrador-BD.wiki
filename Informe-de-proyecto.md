# Informe de Proyecto: ISFPP Base de Datos

## Integrantes
- **D'Horta Gadiel**
- **Martínez Gonzalo**
- **Aguilar Rocio**

**Facultad de Ingeniería 2024**  
**Universidad Nacional de la Patagonia San Juan Bosco (UNPSJB)**  

---

## Contenido

1. [División de tareas](#división-de-tareas)
2. [Dificultades](#dificultades)
3. [Experiencia grupal](#experiencia-grupal)
4. [Mejoras propuestas](#mejoras-propuestas)

---

## División de tareas

| Tarea                 | Creación          | Procedimientos     | Triggers           | Correcciones       | Inserción de datos |
|-----------------------|-------------------|--------------------|--------------------|--------------------|--------------------|
| **Servicio**          | Martínez          | Martínez           | Martínez           | Aguilar, Martínez, D'Horta  | D'Horta            |
| **Calificaciones**    | Aguilar           | Aguilar           |             | Aguilar, Martínez, D'Horta  | D'Horta            |
| **Ítem Reserva**      | Martínez          | Martínez           | Aguilar            | Aguilar, Martínez, D'Horta  | D'Horta            |
| **Adicionales Paquete**|Aguilar           | Aguilar           | D'Horta            | Aguilar, Martínez, D'Horta  | D'Horta            |
| **Adicionales Reserva**| D'Horta          | D'Horta           | D’Horta   | Aguilar, Martínez, D'Horta  | D'Horta            |
| **Personal**          |Aguilar            | Aguilar           |           | Aguilar, Martínez, D'Horta  | D'Horta            |

---

## Dificultades

1. **Triggers:**  
   Asegurar que no interfieran con otras partes del proyecto y confirmar su correcto funcionamiento.

2. **Tabla Servicio:**  
   - Requirió un análisis en profundidad para insertar y modificar datos, ya que incluye cuatro claves foráneas.  
   - Diseñar métodos de inserción específicos y un método general que permitiera la inserción de un solo tipo de equipo.

3. **Discrepancias de diseño:**  
   - Falta de alineación entre grupos en criterios de diseño y dependencias entre módulos.  
   - La falta de sincronización dificultó la integración de tablas y procedimientos clave.

4. **Retroalimentación insuficiente:**  
   - Habría sido beneficioso compartir opiniones con los profesores para mejorar el trabajo en conjunto.

---

## Experiencia grupal

El proyecto ofreció una experiencia similar a un entorno laboral real, siendo el mayor desafío la **coordinación y comunicación entre los grupos**. La asignación inicial de tareas fue complicada debido a la falta de acuerdo entre los integrantes.

### Experiencia individual

- **Aguilar:**  
  La falta de comunicación (por mi culpa) causó duplicación de procedimientos. Además, las múltiples claves foráneas y modificaciones externas a las tablas afectaron datos ya cargados.

- **Martínez:**  
  Diseñar procedimientos y funciones para la tabla de servicios fue complejo por sus múltiples dependencias. Los triggers y vistas añadieron desafíos adicionales.

- **D’Horta:**  
  - Poblar tablas fue complicado debido a restricciones deshabilitadas y falta de datos de otros grupos.  
  - Inconsistencias entre el diagrama y la implementación real causaron errores.  
  - A pesar de las dificultades, disfruté el enfoque práctico del proyecto.

---

## Mejoras propuestas

1. **Tabla temporal:**  
   Implementar una tabla para guardar el precio histórico de los servicios.

2. **Procedimientos DDL en vistas:**  
   Preparar vistas para soportar usuarios con roles, limitando su acceso a las tablas principales.

3. **Campo Rol en la tabla Personal:**  
   Actualmente es solo descriptivo; debería determinar permisos y privilegios para establecer un control más detallado sobre las acciones que cada miembro puede realizar.

---
