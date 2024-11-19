## Numero de transportes activos

**Propósito**: Calcula la cantidad de transportes activos en la tabla servicios. 

**Retorno**: Un entero que representa el número de transportes activos.

**Lógica**: Cuenta las filas en la tabla servicios donde id_transporte no es nulo y el status es verdadero.
```sql
CREATE OR REPLACE FUNCTION fc_nro_transportes_activos()
RETURNS INTEGER
LANGUAGE plpgsql
AS $$
DECLARE
    contador INTEGER;
BEGIN
    SELECT COUNT(*) INTO contador
    FROM servicios
    WHERE id_transporte != null and  status = TRUE;

    RETURN contador;
END;
$$;
```
## Numero excursiones activas

**Propósito**: Calcula el número de excursiones activas en la tabla servicios.

**Retorno**: Un entero que representa el número de excursiones activas.

**Lógica**: Cuenta las filas en la tabla servicios donde id_excursion no es nulo y el status es verdadero.
```sql
CREATE OR REPLACE FUNCTION fc_nro_excursiones_activos()
RETURNS INTEGER
LANGUAGE plpgsql
AS $$
DECLARE
    contador INTEGER;
BEGIN
    SELECT COUNT(*) INTO contador
    FROM servicios
    WHERE id_excursion != null and  status = TRUE;

    RETURN contador;
END;
$$;
```
## Numero alojamientos activos

**Propósito**: Calcula el número de alojamientos activos en la tabla servicios.

**Retorno**: Un entero que representa el número de alojamientos activos.

**Lógica**: Cuenta las filas en la tabla servicios donde id_alojamiento no es nulo y el status es verdadero.
```sql
CREATE OR REPLACE FUNCTION fc_nro_alojamientos_activos()
RETURNS INTEGER
LANGUAGE plpgsql
AS $$
DECLARE
    alojamientos INTEGER;
BEGIN
    SELECT COUNT(*) INTO alojamientos
    FROM servicios
    WHERE id_alojamiento != null and  status = TRUE;

    RETURN alojamientos;
END;
$$;
```

## Cantidad de vehiculos alquiler activos

**Propósito**: Calcula la cantidad de vehículos de alquiler activos en la tabla servicios.

**Retorno**: Un entero que representa el número de vehículos de alquiler activos.

**Lógica**: Cuenta las filas en la tabla servicios donde id_vehiculo_alquiler no es nulo y el status es verdadero.
```sql
CREATE OR REPLACE FUNCTION fc_nro_vehiculo_alquiler_activos()
RETURNS INTEGER
LANGUAGE plpgsql
AS $$
DECLARE
    contador INTEGER;
BEGIN
    SELECT COUNT(*) INTO contador
    FROM servicios
    WHERE id_vehiculo_alquiler != null and  status = TRUE;

    RETURN contador;
END;
$$;
```

## Filtrar Opiniones segun servicio

**Propósito**: Devuelve las calificaciones y los detalles de un servicio específico.

**Parámetros**:
`servicio_buscar`: ID del servicio que se desea buscar.

**Retorno**: Una tabla con las siguientes columnas:
- `Servicio`: Nombre del servicio.
- `Nombre`: Nombre del cliente que realizó la calificación.
- `Detalle`: Detalle de la calificación.
- `Puntaje`: Puntaje otorgado al servicio.

**Lógica**:
- Verifica si el parámetro servicio_buscar es nulo. Si es así, lanza una excepción indicando que no se encuentra el servicio con la ID proporcionada.
- Realiza una consulta que une las tablas calificaciones, servicios, y clientes para obtener las calificaciones y detalles del servicio especificado por servicio_buscar.
- Devuelve los resultados de la consulta como una tabla.
```sql
CREATE OR REPLACE FUNCTION "ISFPP2024".fc_opiniones_servicio(
    servicio_buscar INTEGER
)
RETURNS TABLE (
    Servicio TEXT,
    Nombre VARCHAR(30),
    Detalle VARCHAR(50),
    Puntaje SMALLINT
)
LANGUAGE plpgsql
AS $$
BEGIN
    IF servicio_buscar IS NULL THEN
        RAISE EXCEPTION 'No se encuentra servicio con la id: %', servicio_buscar;
    END IF;

    RETURN QUERY
    SELECT
        sv.nombre   AS Servicio,
        cl.nombre   AS Nombre,
        cal.detalle AS Detalle,
        cal.puntaje AS Puntaje
    FROM "ISFPP2024".calificaciones cal
    JOIN "ISFPP2024".servicios sv
        ON cal.id_servicio = sv.id_servicio
    JOIN "ISFPP2024".clientes cl
        ON cal.id_cliente = cl.dni
    WHERE sv.id_servicio = servicio_buscar;
END;
$$;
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
