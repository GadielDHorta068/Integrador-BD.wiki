## Cantidad de vehiculos alquiler activos

**Propósito**: Calcula la cantidad de vehículos de alquiler activos en la tabla servicios.

**Retorno**: Un entero que representa el número de vehículos de alquiler activos.

**Lógica**: Cuenta las filas en la tabla servicios donde id_vehiculo_alquiler no es nulo y el status es verdadero.

```sql
CREATE OR REPLACE FUNCTION "ISFPP2024".fc_nro_vehiculo_alquiler_activos()
RETURNS INTEGER
LANGUAGE plpgsql
AS $$
DECLARE
    contador INTEGER;
BEGIN
    SELECT COUNT(*) INTO contador
    FROM "ISFPP2024".servicios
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

## Numero de transportes activos

**Propósito**: Calcula la cantidad de transportes activos en la tabla servicios.

**Retorno**: Un entero que representa el número de transportes activos.

**Lógica**: Cuenta las filas en la tabla servicios donde id_transporte no es nulo y el status es verdadero.

```sql
CREATE OR REPLACE FUNCTION "ISFPP2024".fc_nro_transportes_activos()
RETURNS INTEGER
LANGUAGE plpgsql
AS $$
DECLARE
    contador INTEGER;
BEGIN
    SELECT COUNT(*) INTO contador
    FROM "ISFPP2024".servicios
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
CREATE OR REPLACE FUNCTION "ISFPP2024".fc_nro_excursiones_activos()
RETURNS INTEGER
LANGUAGE plpgsql
AS $$
DECLARE
    contador INTEGER;
BEGIN
    SELECT COUNT(*) INTO contador
    FROM "ISFPP2024".servicios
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
CREATE OR REPLACE FUNCTION "ISFPP2024".fc_nro_alojamientos_activos()
RETURNS INTEGER
LANGUAGE plpgsql
AS $$
DECLARE
    alojamientos INTEGER;
BEGIN
    SELECT COUNT(*) INTO alojamientos
    FROM "ISFPP2024".servicios
    WHERE id_alojamiento != null and  status = TRUE;

    RETURN alojamientos;
END;
$$;
```

## Servicios por Reserva

**Propósito**:
Recupera los servicios asociados a una reserva específica.

**Parámetros**:

- reserva_a_buscar: El ID de la reserva para la cual se desea obtener los servicios.

**Columnas devueltas**:

- tipo_de_servicio: Tipo de servicio asociado a la reserva.
- detalles: Detalles del servicio asociado a la reserva.
- precio: Precio del servicio asociado a la reserva.

```sql
CREATE OR REPLACE FUNCTION "ISFPP2024".sf_servicios_por_reserva(IN reserva_a_buscar INTEGER)
RETURNS TABLE(tipo_de_servicio TEXT, detalles TEXT, precio double precision) 
LANGUAGE plpgsql
AS $$
BEGIN
  IF NOT EXISTS (
        SELECT 1
        FROM "ISFPP2024".vw_servicios_por_reserva r
        WHERE r.id_reserva = reserva_a_buscar
    ) THEN
        RAISE EXCEPTION 'No se encontraron servicios para la reserva con id_reserva: %', reserva_a_buscar;
    END IF;
    RETURN QUERY
    SELECT r.tipo_de_servicio, r.detalles, r.precio
    FROM "ISFPP2024".vw_servicios_por_reserva r
    WHERE r.id_reserva = reserva_a_buscar;

END $$;

-- Ejemplo de llamada a la función
SELECT * FROM "ISFPP2024".sf_servicios_por_reserva(10);
```
