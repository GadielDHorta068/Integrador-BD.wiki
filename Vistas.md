
## Top 10 mejores servicios

**Propósito**: Muestra los 10 mejores servicios basados en el puntaje promedio de las calificaciones.

**Columnas**:

- servicio: ID del servicio.
- puntaje_promedio: Puntaje promedio truncado a un decimal.
- tiposervicio: Tipo de servicio.

**Orden**: Descendente por puntaje_promedio.

```sql
 CREATE OR REPLACE VIEW "ISFPP2024".vw_top10_servicios AS
  SELECT  c.id_servicio as servicio,TRUNC(avg(c.puntaje),1) as puntaje_promedio,tiposervicio
FROM "ISFPP2024".Calificaciones c
GROUP BY
   c.id_servicio,c.tiposervicio
ORDER BY
    puntaje_promedio DESC
LIMIT 10;
```

## Top 10 Peores servicios

**Propósito**: Muestra los 10 peores servicios basados en el puntaje promedio de las calificaciones.

**Columnas**:

- servicio: ID del servicio.
- puntaje_promedio: Puntaje promedio truncado a un decimal.
- tiposervicio: Tipo de servicio.

**Orden**: Ascendente por puntaje_promedio.

```sql
SELECT * FROM "ISFPP2024".vw_top10_servicios;
    CREATE OR REPLACE VIEW vw_top10_peores_servicios AS
    SELECT  c.id_servicio as servicio,TRUNC(avg(c.puntaje),1) as puntaje_promedio,tiposervicio

    FROM "ISFPP2024".Calificaciones c

    GROUP BY    c.id_servicio,c.tiposervicio
ORDER BY
    puntaje_promedio ASC
LIMIT 10;
```

## Promedio servicios

**Propósito**: Muestra el puntaje promedio de todos los servicios.

**Columnas**:

- servicio: ID del servicio.
- puntaje_promedio: Puntaje promedio truncado a un decimal.
- tiposervicio: Tipo de servicio.

**Orden**: Ascendente por puntaje_promedio.

```sql
 CREATE OR REPLACE VIEW "ISFPP2024".promedio_servicios AS
  SELECT  c.id_servicio as servicio,TRUNC(avg(c.puntaje),1) as puntaje_promedio,c.tiposervicio
FROM "ISFPP2024".Calificaciones c
GROUP BY
    c.id_servicio,c.tiposervicio
ORDER BY
    puntaje_promedio ASC;
SELECT * FROM promedio_servicios;
```

## Historial personas reservas

**Propósito**: Muestra el historial de reservas gestionadas por el personal.

**Columnas**:

Dni_del_personal: DNI del personal.
Nombre_Completo: Nombre completo del personal.
Rol_del_personal: Rol del personal.
id_de_la_Reserva: ID de la reserva.
Estado_de_la_Reserva: Estado de la reserva.
Inicio_de_la_reserva: Fecha de inicio de la reserva.
Fin_de_la_reserva: Fecha de fin de la reserva.

```sql
CREATE VIEW "ISFPP2024".vw_historial_personal_reservas AS
SELECT p.dni_personal AS Dni_del_personal,
  CONCAT(p.nombre, ' ', p.apellido) AS Nombre_Completo,
  p.rol AS Rol_del_personal,
  r.id_reserva AS id_de_la_Reserva,
  r.estado AS Estado_de_la_Reserva,
  r.inicio_viaje AS Inicio_de_la_reserva,
  r.fin_viaje AS Fin_de_la_reserva
FROM "ISFPP2024".personal p JOIN "ISFPP2024".reservas r ON (p.dni_personal = r.dni_personal)
GROUP BY
    p.dni_personal, p.nombre, p.apellido, p.rol, r.id_reserva;
```

## Historial personal servicios

**Propósito**: Muestra el historial de servicios gestionados por el personal.

**Columnas**:

- Dni_del_personal: DNI del personal.
- Nombre_Completo: Nombre completo del personal.
- Rol_del_personal: Rol del personal.
- Salario_del_personal: Salario del personal.
- Id_del_servicio: ID del servicio.
- tipo_de_servicio: Tipo de servicio.
- id_del_tipo_de_servicio: ID del tipo de servicio.
- Estado_del_servicio: Estado del servicio.
- precio_del_servicio: Precio del servicio.

```sql
CREATE VIEW "ISFPP2024".vw_historial_personal_servicios AS
SELECT p.dni_personal AS Dni_del_personal,
  CONCAT(p.nombre, ' ', p.apellido) AS Nombre_Completo,
  p.rol AS Rol_del_personal,
  p.salario AS Salario_del_personal,
  s.id_servicio AS Id_del_servicio,
  s.nombre AS tipo_de_servicio,
  CASE
   WHEN s.id_alojamiento IS NOT NULL THEN s.id_alojamiento::VARCHAR
            WHEN s.id_vehiculo_alquiler IS NOT NULL THEN s.id_vehiculo_alquiler::VARCHAR
            WHEN s.id_transporte IS NOT NULL THEN s.id_transporte::VARCHAR
            WHEN s.id_excursion IS NOT NULL THEN s.id_excursion::VARCHAR
   ELSE NULL
  END AS id_del_tipo_de_servicio,
  s.status AS Estado_del_servicio,
  s.precio AS precio_del_servicio

FROM "ISFPP2024".personal p JOIN "ISFPP2024".servicios s ON (p.dni_personal = s.dni_personal)
GROUP BY
    p.dni_personal, p.nombre, p.apellido, p.rol, s.id_servicio;
```

## Servicios

**Propósito**: Muestra todos los servicios disponibles, proporcionando detalles específicos según el tipo de servicio.

**Columnas**:

- Id_del_servicio: ID del servicio.
- tipo_de_servicio: Tipo de servicio.
- id_del_tipo_de_servicio: ID del tipo de servicio.
- Estado_del_servicio: Estado del servicio.
- precio_del_servicio: Precio del servicio.
- personal_del_servicio: Personal asignado al servicio.
- detalles: Información detallada sobre el servicio, que varía según el tipo de servicio.

```sql
CREATE OR REPLACE VIEW "ISFPP2024".vw_servicios AS
SELECT 
    s.id_servicio AS id_del_servicio,
    s.nombre AS tipo_de_servicio,
    CASE
        WHEN s.id_alojamiento IS NOT NULL THEN s.id_alojamiento::character varying
        WHEN s.id_vehiculo_alquiler IS NOT NULL THEN s.id_vehiculo_alquiler::character varying
        WHEN s.id_transporte IS NOT NULL THEN s.id_transporte::character varying
        WHEN s.id_excursion IS NOT NULL THEN s.id_excursion::character varying
        ELSE NULL::character varying
    END AS id_tipo_servicio,
    CASE
        WHEN s.id_alojamiento IS NOT NULL THEN 
            concat('Nombre: ', a.nombre, ', Capacidad: ', a.capacidad_personas, ', Precio/Dia: ', a.precio_por_dia, ', Ubicacion: ', d.nombre)
        WHEN s.id_vehiculo_alquiler IS NOT NULL THEN 
            concat('Tipo: ', tv.categoria, ', Ubicacion: ', d.nombre, ', Modelo: ', v.modelo, ', Capacidad: ', v.capacidad_personas, ', Kilometraje: ', v.kilometraje)
        WHEN s.id_transporte IS NOT NULL THEN 
            concat('Tipo: ', tv.categoria, ', Origen: ', origen.nombre, ', Destino: ', destino.nombre, ', Fecha: ', to_char(tr.fecha_inicio, 'DD/MM/YYYY'), ' <-> ', to_char(tr.fecha_fin, 'DD/MM/YYYY'))
        WHEN s.id_excursion IS NOT NULL THEN 
            concat('Destino: ', d.nombre, ', Tipo: ', e.tipo_actividad, ', Idioma: ', e.idioma, ', Rec. edad: ', e.rest_edad, ', Rest. salud:', e.rest_salud, ', Fecha: ', to_char(e.fecha_inicio, 'DD/MM/YYYY'), ' <-> ', to_char(e.fecha_fin, 'DD/MM/YYYY'))
        ELSE NULL::text
    END AS detalles,
    s.precio AS precio_del_servicio,
    s.status AS estado_del_servicio,
    s.dni_personal AS personal_del_servicio
FROM 
    "ISFPP2024".servicios s
    LEFT JOIN "ISFPP2024".alojamientos a ON a.id_alojamiento = s.id_alojamiento
    LEFT JOIN "ISFPP2024".vehiculos_de_alquiler v ON s.id_vehiculo_alquiler::text = v.id_vehiculo::text
    LEFT JOIN "ISFPP2024".excursiones e ON s.id_excursion = e.id
    LEFT JOIN "ISFPP2024".transporte tr ON s.id_transporte = tr.id_transporte
    LEFT JOIN "ISFPP2024".tipo_vehiculo tv ON tv.id_tipo::text = v.tipo::text OR tv.id_tipo::text = tr.tipo::text
    LEFT JOIN "ISFPP2024".destinos origen ON origen.id_destino = tr.origen
    LEFT JOIN "ISFPP2024".destinos destino ON destino.id_destino = tr.destino
    LEFT JOIN "ISFPP2024".destinos d ON d.id_destino = a.ubicacion OR d.id_destino = v.ubicacion OR d.id_destino = e.destino
ORDER BY 
    s.id_servicio, s.nombre;
```

## Servicios Activos

**Propósito**: Muestra los servicios activos.

**Columnas**:

- Id_del_servicio: ID del servicio.
- tipo_de_servicio: Tipo de servicio.
- id_del_tipo_de_servicio: ID del tipo de servicio.
- precio_del_servicio: Precio del servicio.
- personal_del_servicio: Personal asignado al servicio.

**Condición**: status es verdadero.

```sql
CREATE VIEW "ISFPP2024".vw_servicios_activos AS
SELECT s.id_servicio AS Id_del_servicio,
  s.nombre AS tipo_de_servicio,
  CASE
   WHEN s.id_alojamiento IS NOT NULL THEN s.id_alojamiento::VARCHAR
            WHEN s.id_vehiculo_alquiler IS NOT NULL THEN s.id_vehiculo_alquiler::VARCHAR
            WHEN s.id_transporte IS NOT NULL THEN s.id_transporte::VARCHAR
            WHEN s.id_excursion IS NOT NULL THEN s.id_excursion::VARCHAR
   ELSE NULL
  END AS id_del_tipo_de_servicio,
  s.precio AS precio_del_servicio,
  s.dni_personal AS personal_del_servicio
FROM "ISFPP2024".servicios s
WHERE s.status = true
ORDER BY s.id_servicio, s.nombre, id_del_tipo_de_servicio
```

## Servicios Inactivos

**Propósito**: Muestra los servicios inactivos.

**Columnas**:

- Id_del_servicio: ID del servicio.
- tipo_de_servicio: Tipo de servicio.
- id_del_tipo_de_servicio: ID del tipo de servicio.
- precio_del_servicio: Precio del servicio.
- personal_del_servicio: Personal asignado al servicio.

**Condición**: status es falso.

```sql
CREATE VIEW "ISFPP2024".vw_servicios_inactivos AS
SELECT s.id_servicio AS Id_del_servicio,
  s.nombre AS tipo_de_servicio,
  CASE
   WHEN s.id_alojamiento IS NOT NULL THEN s.id_alojamiento::VARCHAR
            WHEN s.id_vehiculo_alquiler IS NOT NULL THEN s.id_vehiculo_alquiler::VARCHAR
            WHEN s.id_transporte IS NOT NULL THEN s.id_transporte::VARCHAR
            WHEN s.id_excursion IS NOT NULL THEN s.id_excursion::VARCHAR
   ELSE NULL
  END AS id_del_tipo_de_servicio,
  s.precio AS precio_del_servicio,
  s.dni_personal AS personal_del_servicio
FROM "ISFPP2024".servicios s
WHERE s.status = false
ORDER BY s.id_servicio, s.nombre, id_del_tipo_de_servicio
```

## Cantidad servicios por empleado

**Propósito**: Muestra la cantidad de servicios gestionados por cada empleado.

**Columnas**:

- Dni_del_personal: DNI del personal.
- Nombre_Completo: Nombre completo del personal.
- Rol_del_personal: Rol del personal.
- salario_del_personal: Salario del personal.
- Cantidad_de_Servicios: Número de servicios gestionados.

```sql
CREATE VIEW "ISFPP2024".vw_cant_servicios_empleados AS
SELECT
    p.dni_personal AS Dni_del_personal,
    CONCAT(p.nombre, ' ', p.apellido) AS Nombre_Completo,
    p.rol AS Rol_del_personal,
 P.salario AS salario_del_personal,
    COUNT(s.id_servicio) AS Cantidad_de_Servicios
FROM
    "ISFPP2024".personal p JOIN "ISFPP2024".servicios s ON p.dni_personal = s.dni_personal
GROUP BY
    p.dni_personal, p.nombre, p.apellido, p.rol;
```

## Calificaciones por clientes

**Propósito**: Muestra las calificaciones dadas por los clientes.

**Columnas**:

- Cliente: Nombre del cliente.
- puntaje: Puntaje dado.
- Detalles_Servicio: Detalles del servicio calificado.

```sql

CREATE OR REPLACE VIEW "ISFPP2024".vw_clientes_calificaciones AS
SELECT
    c.nombre AS Cliente,
    cal.puntaje AS Puntaje,
    vs.detalles AS Detalles_Servicio
FROM
    "ISFPP2024".calificaciones cal
JOIN
    "ISFPP2024".clientes c
ON
    cal.id_cliente = c.dni
JOIN
    "ISFPP2024".vw_servicios vs
ON
    cal.id_servicio = vs.id_del_servicio;

```

## Alojamientos en Servicios

**Propósito**: Muestra la relación entre servicios y alojamientos.

**Columnas**:

- nombre_Servicio: Nombre del servicio
- nombre_Alojamiento: Nombre del alojamiento
- ubicacion_Alojamiento: Lugar donde se encuentra el alojamiento
- comodidades_Alojamiento: Comodidades que tiene el alojamiento

```sql
CREATE OR REPLACE VIEW "ISFPP2024".vw_servicios_alojamientos
 AS
 SELECT s.nombre as nombre_Servicio,
    a.nombre as nombre_Alojamiento,
 a.ubicacion as ubicacion_Alojamiento,
 a.comodidades as comodidades_Alojamiento
   FROM "ISFPP2024".servicios s
     JOIN "ISFPP2024".alojamientos a ON s.id_alojamiento = a.id_alojamiento;

ALTER TABLE "ISFPP2024".vw_servicios_alojamientos
    OWNER TO estudiante;
```

## Seguro por Reserva

**Propósito**:
Proporciona un listado de los seguros asociados a las reservas.
Incluye información relevante como el identificador de la reserva, el tipo de seguro, su cobertura y el costo del seguro.

**Columnas**:

- id_reserva: Identificador único de la reserva.
- tipo_seguro: Tipo de seguro asociado a la reserva (por ejemplo, seguro de viaje, seguro médico).
- cobertura: Detalle de la cobertura proporcionada por el seguro.
- precio_seguro: Costo del seguro asociado a la reserva.

```sql
CREATE VIEW "ISFPP2024".vw_seguro_por_reserva AS
SELECT r.id_reserva,
       s.tipo_seguro,
       s.cobertura,
       a.precio AS precio_seguro
FROM "ISFPP2024".adicionales_reserva a
JOIN "ISFPP2024".reservas r ON r.id_reserva = a.id_reserva
JOIN "ISFPP2024".seguroviaje s ON s.id_seguro = a.id_seguro
ORDER BY id_reserva;
```

## Seguro por Paquete

**Propósito**:
Proporciona un listado detallado de los seguros asociados a los paquetes turísticos.
Incluye información relevante como el nombre del paquete, el tipo de seguro, la cobertura y el precio del seguro.

**Columnas**:

- nombre_paquete: Nombre del paquete turístico.
- tipo_seguro: Tipo de seguro asociado al paquete (por ejemplo, seguro de viaje, seguro médico).
- cobertura: Descripción de la cobertura proporcionada por el seguro.
- precio_seguro: Costo del seguro asociado al paquete.

```sql
CREATE VIEW "ISFPP2024".vw_seguro_por_paquete AS
SELECT pa.nombre_paquete,
       s.tipo_seguro,
       s.cobertura,
       a.precio AS precio_seguro
FROM "ISFPP2024".adicionales_paquete a
JOIN "ISFPP2024".paquetes pa ON pa.id_paquete = a.id_paquete
JOIN "ISFPP2024".seguroviaje s ON s.id_seguro = a.id_seguro
ORDER BY nombre_paquete;
```

## Servicios por Reserva

**Propósito**:
Muestra los servicios asociados a las reservas realizadas en el sistema.
Proporciona información detallada sobre el precio de los servicios, el tipo y otros detalles relevantes.

**Columnas**:

- id_reserva: Identificador único de la reserva.
- precio: Precio del ítem asociado a la reserva.
- tipo_de_servicio: Tipo del servicio asociado al ítem de la reserva (por ejemplo, alojamiento, transporte).
- detalles: Información adicional o descripción del servicio.

```sql
CREATE VIEW "ISFPP2024".vw_servicios_por_reserva AS
SELECT r.id_reserva,
       i.precio,
       v.tipo_de_servicio,
       v.detalles
FROM "ISFPP2024".item_reserva i
JOIN "ISFPP2024".reservas r ON r.id_reserva = i.id_reserva
JOIN "ISFPP2024".vw_servicios v ON v.id_del_servicio = i.id_servicio
ORDER BY id_reserva;
```

## Adicionales de Paquete

**Propósito**:
Muestra los adicionales que tienen los paquetes (por ejemplo, el seguro de viajes).

**Columnas**:

- id_paquete: Identificador único del paquete.
- estado: Estado en el que se encuentra el paquete (activo o inactivo).
- inicio_reserva: Fecha prevista en la que inicia el paquete.
- fin_reserva: Fecha prevista en la que termina el paquete.
- tipo_seguro: Tipo de seguro asociado al paquete.
- descripcion_del_seguro: Descripción del seguro asociado al paquete.
- responsabilidad_legal: Responsabilidad legal sobre el seguro.
- costo_seguro: Precio del seguro del paquete.

```sql
CREATE OR REPLACE VIEW "ISFPP2024".vw_adicionales_de_paquete AS
SELECT pq.id_paquete,
       pq.estado,
       pq.fecha_inicio AS inicio_paquete,
       pq.fecha_fin AS fin_paquete,
       s.tipo_seguro,
       s.descripcion AS descripcion_del_seguro,
       s.responsabilidad_legal,
       pq.precio AS precio_paquete,
       s.costo AS precio_seguro
FROM "ISFPP2024".seguroviaje s
JOIN "ISFPP2024".adicionales_paquete i ON s.id_seguro = i.id_seguro
JOIN "ISFPP2024".paquetes pq ON i.id_paquete = pq.id_paquete;
```

## Adicionales de Reservas

**Propósito**:
Muestra los adicionales que tienen las reservas (por ejemplo, el seguro de viajes).

**Columnas**:

- id_reserva: Identificador único de la reserva.
- estado: Estado en el que se encuentra la reserva (activa o inactiva).
- inicio_reserva: Fecha en la que inicia la reserva.
- fin_reserva: Fecha en la que termina la reserva.
- tipo_seguro: Tipo de seguro asociado a la reserva.
- descripcion_del_seguro: Descripción del seguro asociado a la reserva.
- responsabilidad_legal: Responsabilidad legal sobre el seguro.
- costo_seguro: Precio del seguro asociado a la reserva.

```sql
CREATE OR REPLACE VIEW "ISFPP2024".vw_adicionales_de_reservas AS
SELECT r.id_reserva,
       r.estado,
       r.inicio_viaje AS inicio_reserva,
       r.fin_viaje AS fin_reserva,
       s.tipo_seguro,
       s.descripcion AS descripcion_del_seguro,
       s.responsabilidad_legal,
       s.costo AS costo_seguro
FROM "ISFPP2024".seguroviaje s
JOIN "ISFPP2024".adicionales_reserva i ON s.id_seguro = i.id_seguro
JOIN "ISFPP2024".reservas r ON i.id_reserva = r.id_reserva;
```
