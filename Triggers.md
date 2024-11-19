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

## tr_actualizar_item_reserva_no_pagos

**Función Asociada**: actualizar_item_reserva_no_pagos

**Propósito**: Actualiza los registros en item_reserva con el nuevo id_servicio y precio si el servicio no ha sido pagado.

**Evento**: Se ejecuta después de insertar una fila en la tabla servicios.

**Lógica**: Busca el id_servicio anterior basado en el tipo de servicio y actualiza los registros correspondientes en item_reserva.
```sql
CREATE OR REPLACE FUNCTION actualizar_item_reserva_no_pagos()
RETURNS TRIGGER AS $$
BEGIN
    -- Verificamos si el servicio relacionado no ha sido pagado
    IF NOT EXISTS ( SELECT 1 FROM item_reserva i WHERE i.servicio = OLD.id_servicio AND i.paga = false) THEN
        -- Actualiza los servicios en item_reserva si no ha sido pagado
        UPDATE item_reserva
        SET id_servicio = NEW.id_servicio
        WHERE id_servicio = OLD.id_servicio;
    END IF;

	CALL sp_desabilitar_servicio(OLD.id_servicio);

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

```sql
CREATE OR REPLACE FUNCTION actualizar_item_reserva_no_pagos()
RETURNS TRIGGER AS $$
DECLARE
    vieja_id_servicio INTEGER;
BEGIN
    -- Determina el antiguo id_servicio para buscar los correspondientes precios a actualizar
    SELECT id_servicio INTO vieja_id_servicio
    FROM servicios
    WHERE
    	-- Determina el antiguo id_servicio según el tipo de servicio no nulo
        CASE
            WHEN NEW.id_excursion IS NOT NULL THEN id_excursion = NEW.id_excursion
            WHEN NEW.id_alojamiento IS NOT NULL THEN id_alojamiento = NEW.id_alojamiento
            WHEN NEW.id_vehiculo_alquiler IS NOT NULL THEN id_vehiculo_alquiler = NEW.id_vehiculo_alquiler
            WHEN NEW.id_transporte IS NOT NULL THEN id_transporte = NEW.id_transporte
        END
    ORDER BY id_servicio DESC
    LIMIT 1;

    -- Actualiza los registros en item_reserva con el nuevo id_servicio y precio
    UPDATE item_reserva
    SET id_servicio = NEW.id_servicio, precio = NEW.precio
    WHERE id_servicio = vieja_id_servicio;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```
```sql
CREATE TRIGGER tr_actualizar_item_reserva_no_pagos
AFTER INSERT ON servicios
FOR EACH ROW
EXECUTE FUNCTION actualizar_item_reserva_no_pagos();
```

## agregar_nueva_fila_servicio_trigger

**Propósito**: Gestiona la actualización de servicios en la base de datos, deshabilitando el servicio antiguo y agregando un nuevo servicio basado en el tipo de servicio asociado.

**Función Asociada**: agregar_nueva_fila_servicio

**Lógica**:

- **Deshabilitación del Servicio Antiguo**: 
  - Llama al procedimiento `sp_desabilitar_servicio` para deshabilitar el servicio existente identificado por `OLD.id_servicio`.
- **Creación de un Nuevo Servicio**:
  - Verifica el tipo de servicio asociado al registro antiguo (OLD).
  - Llama al procedimiento `sp_agregar_servicio_tipo_alojamiento` con el id_servicio y el ID específico del tipo de servicio (alojamiento, excursión, transporte, o vehículo de alquiler) para crear un nuevo `servicio`.

**Retorno**: Devuelve el registro nuevo (NEW), aunque la acción principal es la deshabilitación del servicio antiguo y la creación de un nuevo servicio.

```sql
CREATE OR REPLACE FUNCTION agregar_nueva_fila_servicio()
RETURNS TRIGGER AS $$
BEGIN
	CALL sp_desabilitar_servicio(OLD.id_servicio);

	IF (OLD.id_alojamiento IS NOT NULL) THEN
		CALL sp_agregar_servicio_tipo_alojamiento(OLD.id_servicio, OLD.id_alojamiento);
	ELSIF (OLD.id_excursion IS NOT NULL) THEN
		CALL sp_agregar_servicio_tipo_alojamiento(OLD.id_servicio, OLD.id_excursion);
	ELSIF (OLD.id_transporte IS NOT NULL) THEN
		CALL sp_agregar_servicio_tipo_alojamiento(OLD.id_servicio, OLD.id_transporte);
	ELSIF (OLD.id_vehiculo_alquiler IS NOT NULL) THEN
		CALL sp_agregar_servicio_tipo_alojamiento(OLD.id_servicio, OLD.id_vehiculo_alquiler);
	END IF;

	RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

```sql
CREATE TRIGGER agregar_nueva_fila_servicio_trigger
BEFORE UPDATE ON servicios
FOR EACH ROW
EXECUTE FUNCTION agregar_nueva_fila_servicio();
```

## tr_actualizar_item_paquete_servicio

**Función Asociada**: actualizar_item_paquete_servicio

**Propósito**: Actualiza los registros en item_paquete con el nuevo id_servicio.

**Evento**: Se ejecuta después de insertar una fila en la tabla servicios.

**Lógica**: Determina el id_servicio anterior basado en el tipo de servicio y actualiza los registros correspondientes en item_paquete mediante la función actualizar_servicio_en_paquetes.

```sql
CREATE OR REPLACE FUNCTION actualizar_item_paquete_servicio()
RETURNS TRIGGER AS $$
DECLARE
    vieja_id_servicio INTEGER;
BEGIN
    -- Determina el antiguo id_servicio para buscar los correspondientes filas item_paquetes a actualizar
    SELECT id_servicio INTO vieja_id_servicio
    FROM servicios
    WHERE
    	-- Determina el antiguo id_servicio según el tipo de servicio no nulo
        CASE
            WHEN NEW.id_excursion IS NOT NULL THEN id_excursion = NEW.id_excursion
            WHEN NEW.id_alojamiento IS NOT NULL THEN id_alojamiento = NEW.id_alojamiento
            WHEN NEW.id_vehiculo_alquiler IS NOT NULL THEN id_vehiculo_alquiler = NEW.id_vehiculo_alquiler
            WHEN NEW.id_transporte IS NOT NULL THEN id_transporte = NEW.id_transporte
        END
    ORDER BY id_servicio DESC
    LIMIT 1;

    -- Actualiza los registros en item_paquete con el nuevo id_servicio
	PERFORM actualizar_servicio_en_paquetes(vieja_id_servicio, NEW.id_servicio);

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```
```sql
CREATE TRIGGER tr_actualizar_item_paquete_servicio
AFTER INSERT ON servicios
FOR EACH ROW
EXECUTE FUNCTION actualizar_item_paquete_servicio();
```

##  eliminar_servicios_sin_tipo_servicio

**Propósito**: Elimina un servicio de la base de datos si no tiene ningún tipo de servicio asociado.

**Función Asociada**: eliminar_servicios_sin_tipo_servicio

**Lógica**:

- Condición: Verifica si un servicio no tiene ningún tipo de servicio asociado, es decir, si todos los campos id_alojamiento, id_excursion, id_transporte, y id_vehiculo_alquiler son nulos.
- Acción: Si la condición se cumple, llama al procedimiento almacenado sp_eliminar_servicios pasando el id_servicio del registro antiguo (OLD.id_servicio) para eliminar el servicio.
- Retorno: Devuelve el registro nuevo (NEW), aunque en este caso, la acción principal es la eliminación del servicio.

```sql
CREATE OR REPLACE FUNCTION eliminar_servicios_sin_tipo_servicio()
RETURNS TRIGGER AS $$
BEGIN
    IF (OLD.id_alojamiento IS NULL
        AND OLD.id_excursion IS NULL
        AND OLD.id_transporte IS NULL
        AND OLD.id_vehiculo_alquiler IS NULL) THEN
        PERFORM sp_eliminar_servicios(OLD.id_servicio);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```
```sql
CREATE TRIGGER tr_eliminar_servicios_sin_tipo_servicio
BEFORE UPDATE ON servicios
FOR EACH ROW
EXECUTE FUNCTION eliminar_servicios_sin_tipo_servicio();
```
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