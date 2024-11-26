## nombre_servicio_trigger

**Función Asociada**: agregar_servicio_nombre

**Propósito**: Asigna un nombre al servicio basado en el tipo de servicio (alojamiento, vehículo de alquiler, transporte, excursión).

**Evento**: Se ejecuta antes de insertar o actualizar una fila en la tabla servicios.

**Lógica**: Determina el nombre del servicio según el ID no nulo y asigna un valor predeterminado de 'Otro' si no se encuentra un tipo específico.
```sql
CREATE OR REPLACE FUNCTION agregar_servicio_nombre()
RETURN TRIGGER AS $$
BEGIN
	nombre = CASE
    WHEN id_alojamiento IS NOT NULL THEN 'Alojamiento'
    WHEN id_Vehiculo_alquiler IS NOT NULL THEN 'Vehiculo de Alquiler'
    WHEN id_transporte IS NOT NULL THEN 'Transporte'
    WHEN id_excursion IS NOT NULL THEN 'Excursion'
    ELSE 'Otro'
	 END;

	RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```
```sql
CREATE TRIGGER nombre_servicio_trigger
BEFORE INSERT OR UPDATE ON servicios
FOR EACH ROW
EXECUTE FUNCTION agregar_servicio_nombre();
```
---
## agregar_precio_reserva_servicio

**Propósito**: 
Actualiza el precio de un servicio en la tabla `item_reserva` cada vez que se inserta un nuevo servicio en la reserva. El precio se obtiene de la tabla `servicios` según el `id_servicio`.

**Parámetros**:
No requiere parámetros directos, ya que está asociada a un **trigger** que se ejecuta automáticamente cuando se inserta un registro en la tabla de reservas con el servicio correspondiente.

**Acciones**:
- Obtiene el precio del servicio a través de su `id_servicio` de la tabla `servicios`.
- Actualiza el precio del servicio en la tabla `item_reserva` para la reserva correspondiente.
  
**Excepciones**:
- **NO_DATA_FOUND**: Si no se encuentra el servicio en la tabla `servicios`, se emite un mensaje de aviso pero la operación continúa.
- **OTHERS**: Si ocurre cualquier otro error, se genera una excepción con el mensaje de error.

```sql
CREATE OR REPLACE FUNCTION "ISFPP2024".agregar_precio_reserva_servicio()
    RETURNS trigger
    LANGUAGE 'plpgsql'
    COST 100
    VOLATILE NOT LEAKPROOF
AS $BODY$
DECLARE
    nuevo_precio NUMERIC(40,2);
BEGIN
    -- Obtener el precio del servicio
    SELECT precio INTO nuevo_precio
    FROM "ISFPP2024".servicios
    WHERE id_servicio = NEW.id_servicio
    LIMIT 1;

    -- Actualizar el precio en reservas_servicios
    UPDATE "ISFPP2024".item_reserva
    SET precio = nuevo_precio
    WHERE id_reserva = NEW.id_reserva AND id_servicio = NEW.id_servicio;

    RETURN NEW;
EXCEPTION WHEN NO_DATA_FOUND THEN
    RAISE NOTICE 'No se encontró el id_servicio % en la tabla servicios', NEW.id_servicio;
    RETURN NEW;
WHEN OTHERS THEN
    RAISE EXCEPTION 'Ocurrió un error: %', SQLERRM;
END;
$BODY$;
```
```sql
CREATE TRIGGER trigger_agregar_precio_reserva_servicio
AFTER INSERT ON item_reserva
FOR EACH ROW
EXECUTE FUNCTION "ISFPP2024".agregar_precio_reserva_servicio();
```
## agregar_precio_paquete_servicio

**Propósito**:  
Actualiza el precio de un servicio en la tabla `item_paquete` cada vez que se inserta un nuevo servicio en el paquete. El precio se obtiene de la tabla `servicios` según el `id_servicio`.

**Parámetros**:  
No requiere parámetros directos, ya que está asociada a un **trigger** que se ejecuta automáticamente cuando se inserta un registro en la tabla `item_paquete`.

**Logica**:
- Obtiene el precio del servicio a través de su `id_servicio` de la tabla `servicios`.
- Actualiza el precio del servicio en la tabla `item_paquete` para el paquete correspondiente.

**Excepciones**:
- **NO_DATA_FOUND**: Si no se encuentra el servicio en la tabla `servicios`, se emite un mensaje de aviso pero la operación continúa.
- **OTHERS**: Si ocurre cualquier otro error, se genera una excepción con el mensaje de error.

```sql
CREATE OR REPLACE FUNCTION "ISFPP2024".agregar_precio_paquete_servicio()
    RETURNS trigger
    LANGUAGE 'plpgsql'
    COST 100
    VOLATILE NOT LEAKPROOF
AS $BODY$
DECLARE
    nuevo_precio NUMERIC(40,2);
BEGIN
    -- Obtener el precio del servicio desde la tabla servicios
    SELECT precio
    INTO nuevo_precio
    FROM servicios
    WHERE id_servicio = NEW.id_servicio
    LIMIT 1;

    -- Actualizar el precio en la tabla item_paquete
    UPDATE item_paquete
    SET precio = nuevo_precio
    WHERE id_servicio = NEW.id_servicio
      AND id_paquete = NEW.id_paquete;

    RETURN NEW;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        RAISE NOTICE 'No se encontró el id_servicio % en la tabla servicios', NEW.id_servicio;
        RETURN NEW;
    WHEN OTHERS THEN
        RAISE EXCEPTION 'Ocurrió un error inesperado: %', SQLERRM;
END;
$BODY$;
```
```sql
CREATE TRIGGER trigger_agregar_precio_paquete_servicio
AFTER INSERT ON item_paquete
FOR EACH ROW
EXECUTE FUNCTION "ISFPP2024".agregar_precio_paquete_servicio();
```

## agregar_adicionales_paquete_precio
**propósito**: 
Agregar el precio del seguro asociado de la tabla `seguroviaje`, cada vez que se inserta una nueva fila en `adicionales_paquete`

**acciones**:
- obtiene el precio del seguro a través del  `id_seguro` de la tabla `seguroviaje`
- agrega el precio obtenido a la tabla `adicionales_paquete` para el seguro correspondiente

**función asociada**: `agregar_precio_adicionales_paquete()`

```sql

CREATE OR REPLACE FUNCTION "ISFPP2024".agregar_precio_adicionales_paquete()
    RETURNS trigger
    LANGUAGE 'plpgsql'
    COST 100
    VOLATILE NOT LEAKPROOF
AS $BODY$
DECLARE
 nuevo_precio NUMERIC(40,2);
BEGIN
    SELECT  costo  INTO nuevo_precio
    FROM "ISFPP2024".seguroviaje
    WHERE id_seguro = NEW.id_seguro
    LIMIT 1;

    UPDATE "ISFPP2024".adicionales_paquete
    SET precio = nuevo_precio
    WHERE id_seguro = NEW.id_seguro AND id_paquete = NEW.id_paquete;

    RETURN NEW;
END;
$BODY$;
```
```sql
CREATE TRIGGER trg_agregar_adicionales_paquete
    AFTER INSERT  
    ON "ISFPP2024".adicionales_paquete
    FOR EACH ROW
    EXECUTE FUNCTION "ISFPP2024".agregar_precio_adicionales_paquete();
```

## agregar_adicionales_reserva_precio
**propósito**: 
Agregar el precio del seguro asociado de la tabla `seguroviaje`, cada vez que se inserta una nueva fila en `adicionales_reserva`

**acciones**:
- obtiene el precio del seguro a través del  `id_seguro` de la tabla `seguroviaje`
- agrega el precio obtenido a la tabla `adicionales_reserva` para el seguro correspondiente

**función asociada**: `agregar_precio_adicionales_reserva()` 
```sql
CREATE OR REPLACE FUNCTION agregar_precio_adicionales_reserva()
RETURNS TRIGGER AS $$
DECLARE
 nuevo_precio NUMERIC(40,2);
BEGIN

    SELECT costo INTO nuevo_precio
    FROM "ISFPP2024".seguroviaje
    WHERE id_seguro = NEW.id_seguro
    LIMIT 1;

    UPDATE "ISFPP2024".adicionales_reserva
    SET precio = nuevo_precio
    WHERE id_seguro = NEW.id_seguro AND id_reserva = NEW.id_reserva;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```
```sql
CREATE TRIGGER trg_agregar_adicionales_reserva
AFTER INSERT On "ISFPP2024".adicionales_reserva
FOR EACH ROW
EXECUTE FUNCTION "ISFPP2024".agregar_precio_adicionales_reserva();
```

---------------------------------------------------------

## Validar si el cliente puede calificar

**Propósito**: Verifica que el cliente haya finalizado al menos un viaje antes de permitirle calificar.

**Lógica**: Si el cliente no tiene viajes finalizados (estado = 1), lanza una excepción indicando que no puede calificar.

```sql
CREATE OR REPLACE FUNCTION "ISFPP2024".validar_cliente_puede_calificar()
    RETURNS trigger
    LANGUAGE 'plpgsql'
    COST 100
    VOLATILE NOT LEAKPROOF
AS $BODY$
BEGIN
    -- Verificar que el cliente tiene un viaje finalizado
    IF NOT EXISTS (
        SELECT 1
        FROM "ISFPP2024".item_reserva ir
        JOIN "ISFPP2024".reservas r ON r.id_reserva = ir.id_reserva
        WHERE ir.id_servicio = NEW.id_servicio
          AND r.dni_cliente = NEW.id_cliente
          AND r.estado = 1
          AND r.fin_viaje < NOW()
    ) THEN
        RAISE EXCEPTION 'Calificación inválida. Verifique que su reserva ya terminó o que el servicio sea correcto.';
    END IF;

    RETURN NEW;
END;
$BODY$;
```
```sql
    CREATE TRIGGER trigger_validar_cliente_califica
    BEFORE INSERT  
    ON "ISFPP2024".calificaciones
    FOR EACH ROW
    EXECUTE FUNCTION "ISFPP2024".validar_cliente_puede_calificar();
```