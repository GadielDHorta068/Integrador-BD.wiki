## Eliminar adicionales paquete

**Propósito**: Inserta un nuevo registro de seguro en la tabla `adicionales_paquete`.

**Parámetros**:

- paquete: ID del paquete a identificar.
- seguro: ID de seguro a identificar.

**Lógica**: Verifica la existencia del adicional y elimina el adicional compatible con los parametros pasados.

```sql
CREATE OR REPLACE PROCEDURE "ISFPP2024".sp_eliminar_adicionales_paquete(
	paquete integer,
	seguro integer)
LANGUAGE 'plpgsql'
AS $BODY$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM "ISFPP2024".paquetes WHERE id_paquete = paquete) THEN
        RAISE EXCEPTION 'El servicio con ID % no está activo o no existe ', paquete;
    END IF;
	IF NOT EXISTS (SELECT 1 FROM "ISFPP2024".seguroViaje WHERE id_seguro = seguro) THEN
        RAISE EXCEPTION 'El paquete con la ID % no existe', id_seguro;
    END IF;
	   DELETE from "ISFPP2024".adicionales_paquete 	
	   WHERE id_seguro = $2 and id_paquete = $1;

END;
$BODY$;
```

---

## Insertar adicional de reserva

**Propósito**: Inserta un nuevo registro de seguro en la tabla `adicionales_reserva`.

**Parámetros**:

- id_seguros: ID del seguro a insertar.
- id_reservas: ID de la reserva a la que se asocia el seguro.

**Lógica**: Verifica la existencia de la reserva y del seguro antes de realizar la inserción.

```sql
CREATE OR REPLACE PROCEDURE "ISFPP2024".sp_insertar_adicionales_reserva(
    id_seguros INTEGER,
    id_reservas INTEGER)
LANGUAGE 'plpgsql'
AS $BODY$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM "ISFPP2024".reservas WHERE id_reserva = id_reservas) THEN
        RAISE EXCEPTION 'La reserva con ID % no está activo o no existe', id_reservas;
    END IF;

    IF NOT EXISTS (SELECT 1 FROM "ISFPP2024".seguroviaje WHERE id_seguro = id_seguros) THEN
        RAISE EXCEPTION 'El seguro con la ID % no existe', id_seguros;
    END IF;

    INSERT INTO "ISFPP2024".adicionales_reserva(id_seguro, id_reserva)
    VALUES (id_seguros, id_reservas);
END;
$BODY$;
```

---
## Insertar adicionales paquete

**Propósito**: Inserta un nuevo adicional de seguro en la tabla adicionales_paquete.

**Parámetros**:

- id_paqueteS: ID del paquete.
- id_seguroS: ID del seguro.

**Lógica**: Verifica la existencia del paquete y seguro antes de insertar el adicional.

```sql
CREATE or replace PROCEDURE sp_insertar_adicionales_seguro( id_paqueteS INTEGER,id_seguroS INTEGER)
LANGUAGE plpgsql
AS $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM paquetes WHERE id_paquetes = id_paqueteS) THEN
        RAISE EXCEPTION 'El servicio con ID % no está activo o no existe ', id_paquete;
    END IF;
 IF NOT EXISTS (SELECT 1 FROM seguroViaje WHERE id_seguro = id_seguroS) THEN
        RAISE EXCEPTION 'El paquete con la ID % no existe', id_seguro;
    END IF;

    INSERT INTO adicionales_paquete( id_seguro,id_reserva)
    VALUES (id_paqueteS, id_reserva);
END;$$;
```

---

## Modificar adicionales reserva

**Propósito**: Modifica un adicional de seguro en la tabla adicionales_reserva.

**Parámetros**:

- id_reserva : ID del paquete al que pertenece el adicional.
- id_seguro_old: ID del seguro actual que se desea modificar.
- id_seguro_new: Nuevo ID del seguro que reemplazará al actual.

**Lógica**:

- Verifica si el id_reserva existe en la tabla paquetes. Si no existe, lanza una excepción indicando que el servicio no está activo o no existe.

- Verifica si ambos id_seguro_old y id_seguro_new existen en la tabla `seguroViaje`. Si alguno no existe, lanza una excepción indicando que alguna ID de seguro es inválida.

- reemplaza el seguro antiguo por el nuevo proporcionado, dentro del adicional correspondiente.

```sql
CREATE OR REPLACE PROCEDURE sp_modificar_adicionales_reserva_seguro(id_reserva INTEGER, id_seguro_old INTEGER, id_seguro_new INTEGER)
LANGUAGE plpgsql
AS $$
DECLARE
	nuevo_precio numeric (40,2);
BEGIN
    -- Validar que la reserva existe
    IF NOT EXISTS (SELECT 1 FROM "ISFPP2024".adicionales_reserva r WHERE r.id_reserva = $1) THEN
        RAISE EXCEPTION 'El paquete con ID % no está activo o no existe', id_reserva;
    END IF;

    -- Validar que los seguros existen
    IF NOT EXISTS (SELECT 1 FROM "ISFPP2024".seguroViaje s WHERE s.id_seguro = id_seguro_old) THEN
        RAISE EXCEPTION 'El seguro antiguo con ID % no existe', id_seguro_old;
    END IF;

    IF NOT EXISTS (SELECT 1 FROM "ISFPP2024".seguroViaje s WHERE s.id_seguro = id_seguro_new) THEN
        RAISE EXCEPTION 'El seguro nuevo con ID % no existe', id_seguro_new;
    END IF;

	SELECT costo INTO nuevo_precio
	FROM "ISFPP2024".seguroviaje
	WHERE id_seguro = id_seguro_new;

    -- Actualizar el seguro en la tabla de adicionales
    UPDATE "ISFPP2024".adicionales_reserva ar
    SET ar.id_seguro = id_seguro_new, ar.precio = nuevo_precio
    WHERE ar.id_seguro = id_seguro_old AND ar.id_paquete = $1;

    -- Mensaje de confirmación
    RAISE NOTICE 'El seguro % fue reemplazado por el seguro % en la reserva %', id_seguro_old, id_seguro_new, id_reserva;

EXCEPTION
    WHEN foreign_key_violation THEN
        RAISE EXCEPTION 'Error: Se produjo una violación de clave foránea.';
    WHEN OTHERS THEN
        RAISE EXCEPTION 'Ocurrió un error durante la operación: %', SQLERRM;
END;
$$;

```


---

## Modificar adicionales paquete

**Propósito**: Modifica un adicional de seguro en la tabla adicionales_paquete.

**Parámetros**:

- id_paquete: ID del paquete al que pertenece el adicional.
- id_seguro_old: ID del seguro actual que se desea modificar.
- id_seguro_new: Nuevo ID del seguro que reemplazará al actual.

**Lógica**:

- Verifica si el id_paqueteexiste en la tabla paquetes. Si no existe, lanza una excepción indicando que el servicio no está activo o no existe.

- Verifica si ambos id_seguro_old y id_seguro_new existen en la tabla seguroViaje. Si alguno no existe, lanza una excepción indicando que alguna ID de seguro es inválida.

- reemplaza el seguro antiguo por el nuevo proporcionado, dentro del adicional correspondiente.

```sql
CREATE OR REPLACE PROCEDURE sp_modificar_adicionales_paquete_seguro(id_paquete INTEGER, id_seguro_old INTEGER, id_seguro_new INTEGER)
LANGUAGE plpgsql
AS $$
DECLARE
	nuevo_precio numeric (40,2);
BEGIN
    -- Validar que el paquete existe
    IF NOT EXISTS (SELECT 1 FROM adicionales_paquete p WHERE p.id_paquete = $1) THEN
        RAISE EXCEPTION 'El paquete con ID % no está activo o no existe', id_paquete;
    END IF;

    -- Validar que los seguros existen
    IF NOT EXISTS (SELECT 1 FROM seguroViaje s WHERE s.id_seguro = id_seguro_old) THEN
        RAISE EXCEPTION 'El seguro antiguo con ID % no existe', id_seguro_old;
    END IF;

    IF NOT EXISTS (SELECT 1 FROM seguroViaje s WHERE s.id_seguro = id_seguro_new) THEN
        RAISE EXCEPTION 'El seguro nuevo con ID % no existe', id_seguro_new;
    END IF;
	
	SELECT costo INTO nuevo_precio
	FROM "ISFPP2024".seguroviaje
	WHERE id_seguro = id_seguro_new;
    
	-- Actualizar el seguro en la tabla de adicionales
    UPDATE adicionales_paquete ap
    SET ap.id_seguro = id_seguro_new, ap.precio = nuevo_precio
    WHERE ap.id_seguro = id_seguro_old AND ap.id_paquete = $1;

    -- Mensaje de confirmación
    RAISE NOTICE 'El seguro % fue reemplazado por el seguro % en el paquete %', id_seguro_old, id_seguro_new, id_paquete;

EXCEPTION
    WHEN foreign_key_violation THEN
        RAISE EXCEPTION 'Error: Se produjo una violación de clave foránea.';
    WHEN OTHERS THEN
        RAISE EXCEPTION 'Ocurrió un error durante la operación: %', SQLERRM;
END;
$$;

```

---

## Insertar calificaciones

**Propósito**: Inserta una nueva calificación en la tabla Calificaciones.

**Parámetros**:

- id_cliente: ID del cliente.
- id_servicios: ID del servicio.
- detalle: Detalle de la calificación.
- puntaje: Puntaje de la calificación.
- tipo: Tipo de servicio.

**Lógica**: Verifica si el servicio está activo antes de insertar la calificación.

```sql
CREATE OR REPLACE PROCEDURE sp_insertar_calificacion(
    id_cliente INTEGER,
    id_servicios INTEGER,
    detalle varchar(50),
    puntaje INTEGER,
    tipo char(1)
)
LANGUAGE plpgsql
AS $$
BEGIN
    -- Verificar si el servicio está activo
    IF NOT EXISTS (SELECT 1 FROM Servicios WHERE id_servicio = id_servicios AND status = FALSE) THEN
        RAISE EXCEPTION 'El servicio con ID % no está activo o no existe.', id_servicio;
    END IF;

    -- Insertar en la tabla Calificaciones
    INSERT INTO Calificaciones (ID_cliente, ID_servicio, detalle, puntaje, TipoServicio)
    VALUES (id_cliente, id_servicios, detalle, puntaje, UPPER(tipo));
END;
$$;
SELECT proname, proargtypes FROM pg_proc WHERE proname = 'sp_insertar_calificacion';

CALL  sp_insertar_calificacion(12345678, 3, 'Deficiente', 2, 'E');
```

---

## Eliminar calificaciones

**Procedimiento**: sp_eliminar_calificacion

**Propósito**: Elimina una calificación de la tabla Calificaciones.

**Parámetros**:

- id_s: ID del servicio.
- id_c: ID del cliente.

**Lógica**: Elimina la calificación correspondiente al cliente y servicio especificados.

```sql
CREATE OR REPLACE PROCEDURE "ISFPP2024".sp_eliminar_calificacion(
	id_s integer,
	id_c integer)
LANGUAGE 'plpgsql'
AS $BODY$
BEGIN
    DELETE FROM "ISFPP2024".Calificaciones c
    WHERE c.id_servicio = id_s AND c.id_cliente = id_c;

    RAISE NOTICE 'Calificación eliminada correctamente.';
EXCEPTION
    WHEN foreign_key_violation THEN
        RAISE WARNING 'No se puede eliminar la calificación debido a una restricción de clave foránea.';
    WHEN OTHERS THEN
        RAISE WARNING 'Ocurrió un error inesperado: %', SQLERRM;
END;
$BODY$;
```

---

## Insertar empleados

**Propósito**: Añade un nuevo empleado a la tabla personal.

**Parámetros**:

- dni: DNI del empleado.
- rol: Rol del empleado.
- salario: Salario del empleado.
- nombre: Nombre del empleado.
- apellido: Apellido del empleado.

**Lógica**: Inserta un nuevo registro en la tabla personal con los datos proporcionados.

```sql
create or replace procedure sp_insertar_empleado(dni INTEGER,rol varchar(10),salario  double precision,nombre varchar(20),apellido varchar(20))
LANGUAGE plpgsql
AS $$
declare
begin
	IF rol IS NULL OR rol = '' THEN
    RAISE EXCEPTION 'El nombre no puede estar vacío';
	END IF;	
	IF nombre IS NULL OR nombre = '' THEN
    RAISE EXCEPTION 'El nombre no puede estar vacío';
	END IF;
	IF apellido IS NULL OR apellido = '' THEN
    RAISE EXCEPTION 'El apellido no puede estar vacío';
	END IF;

    BEGIN
    INSERT INTO "ISFPP2024".personal (dni_personal,rol,salario,nombre,apellido)
    VALUES (dni , INITCAP(rol) ,salario, INITCAP(nombre), INITCAP(apellido));
EXCEPTION
    WHEN others THEN
        -- Maneja cualquier error durante la operación
        RAISE EXCEPTION 'Ocurrió un error durante la operación: %', SQLERRM;
END;
end;
$$;
```

---

## Eliminar empleado y reemplazar sus tareas por otro

**Propósito**: Elimina un empleado y reasigna sus tareas a otro empleado.

**Parámetros**:

- dni: DNI del empleado a eliminar.
- nuevoEmpleado: DNI del empleado que asumirá las tareas.

**Lógica**: Actualiza las referencias al empleado en otras tablas y elimina el registro del empleado.

```sql
CREATE or replace PROCEDURE sp_eliminar_empleado(dni INTEGER,nuevoEmpleado INTEGER)
LANGUAGE plpgsql
AS $$
BEGIN
    IF NOT EXISTS (SELECT FROM Servicios WHERE dni_personal =dni or dni_personal=nuevoEmpleado) THEN
        RAISE EXCEPTION 'Alguno de los dni no existe %,%',dni,nuevoEmpleado;
    END IF;

UPDATE servicios
SET dni_personal = nuevoEmpleado
WHERE dni_personal = dni;

UPDATE reservas
SET dni_personal = nuevoEmpleado
WHERE dni_personal = dni;

UPDATE excursiones
SET guia = nuevoEmpleado
WHERE guia = dni;
delete from personal where dni_personal=dni;
commit;
EXCEPTION
    WHEN foreign_key_violation THEN
        RAISE NOTICE 'Violación de clave foránea. No se puede actualizar el dni_personal a %', nuevoEmpleado;
    WHEN others THEN
        RAISE NOTICE 'Ocurrió un error inesperado: %', SQLERRM;
end;$$;
```

---

## Modificar rol al personal

**Propósito**: Modifica el rol de un empleado en la tabla personal.

**Parámetros**:

- dni: DNI del empleado.
- nuevo_rol: Nuevo rol del empleado.

**Lógica**: Actualiza el rol del empleado especificado.

```sql
CREATE OR REPLACE PROCEDURE sp_personal_modificar_rol(
    dni INTEGER,
    nuevo_rol VARCHAR(10)
)
LANGUAGE plpgsql
AS $$
BEGIN
    -- Validar existencia del personal
    IF NOT EXISTS (SELECT 1 FROM personal WHERE dni_personal = dni) THEN
        RAISE EXCEPTION 'No existe un personal con el DNI %', dni;
    END IF;
	
    -- Actualizar el rol del personal
    UPDATE personal
    SET rol = nuevo_rol
    WHERE dni_personal = dni;
	
    -- Mensaje de confirmación
    RAISE NOTICE 'Rol actualizado correctamente para el personal, de DNI: %', dni;

	EXCEPTION
	WHEN OTHERS THEN
		RAISE EXCEPTION 'Ocurrió un error durante la operación: %', SQLERRM;
END;
$$;
```

---

## Modificar salario a personal

**Propósito**: Modifica el salario de un empleado en la tabla personal.

**Parámetros**:

- dni: DNI del empleado.
- nuevo_salario: Nuevo salario del empleado.

Lógica: Actualiza el salario del empleado especificado.

```sql
CREATE or replace PROCEDURE sp_personal_modificar_salario(dni INTEGER,nuevo_salario double precision)
LANGUAGE plpgsql
AS $$
BEGIN
	 -- Validar existencia del personal
	IF NOT EXISTS (SELECT 1 FROM personal WHERE dni_personal = dni) THEN
        	RAISE EXCEPTION 'No existe un personal con el DNI %', dni;
    	END IF;

	UPDATE  personal 
	SET salario = nuevo_salario
	WHERE dni_personal = dni;

	 -- Mensaje de confirmación
    	RAISE NOTICE 'salario actualizado correctamente para el personal, de DNI: %', dni;

	EXCEPTION
	    WHEN OTHERS THEN
		RAISE EXCEPTION 'Ocurrió un error durante la operación: %', SQLERRM;
END;
$$; 
```

---

## Modificar el nombre de personal

**Procedimiento**: sp_personal_modificar_nombre

**Propósito**: Modifica el nombre de un empleado en la tabla personal.

**Parámetros**:

- dni: DNI del empleado.
- nuevo_nombre: Nuevo nombre del empleado.

**Lógica**: Actualiza el nombre del empleado especificado.

```sql
CREATE or replace PROCEDURE sp_personal_modificar_nombre(dni INTEGER,nuevo_nombre varchar(20))
LANGUAGE plpgsql
AS $$
BEGIN
	-- Validar existencia del personal
    	IF NOT EXISTS (SELECT 1 FROM personal WHERE dni_personal = dni) THEN
	        RAISE EXCEPTION 'No existe un personal con el DNI %', dni;
    	END IF;
	
	UPDATE  personal
	SET nombre = nuevo_nombre
	WHERE dni_personal = dni;

	 -- Mensaje de confirmación
	RAISE NOTICE 'nombre actualizado correctamente para el personal, de DNI: %', dni;

	EXCEPTION
	    WHEN OTHERS THEN
		RAISE EXCEPTION 'Ocurrió un error durante la operación: %', SQLERRM;
END;
$$;
$$;
```

---

## Modificar apellido de persona

**Procedimiento**: sp_personal_modificar_apellido

**Propósito**: Modifica el apellido de un empleado en la tabla personal.

**Parámetros**:

- dni: DNI del empleado.
- nuevo_apellido: Nuevo apellido del empleado.

**Lógica**: Actualiza el apellido del empleado especificado.

```sql
CREATE or replace PROCEDURE sp_personal_modificar_apellido(dni INTEGER,nuevo_apellido varchar(20))
LANGUAGE plpgsql
AS $$
BEGIN
	-- Validar existencia del personal
    	IF NOT EXISTS (SELECT 1 FROM personal WHERE dni_personal = dni) THEN
        	RAISE EXCEPTION 'No existe un personal con el DNI %', dni;
    	END IF;
	
	UPDATE personal
	SET apellido = nuevo_apellido
	WHERE dni_personal = dni;

	-- Mensaje de confirmación
 	RAISE NOTICE 'nombre actualizado correctamente para el personal, de DNI: %', dni;

	EXCEPTION
	    WHEN OTHERS THEN
		RAISE EXCEPTION 'Ocurrió un error durante la operación: %', SQLERRM;
END;
$$;
```
---

## Insertar un nuevo servicio

**Propósito**: Agrega un nuevo servicio a la tabla Servicios.

**Parámetros**:

- id_tipo_Servicio: ID del tipo de servicio.
- tipo_servicio: Tipo de servicio.
- precio: Precio del servicio.

**Lógica**: Llama a procedimientos específicos para agregar el servicio según su tipo.

```sql
CREATE OR REPLACE PROCEDURE sp_Insertar_Servicio(id_tipo_Servicio INTEGER,tipo_servicio TEXT, precio double precision)
LANGUAGE plpgsql
AS $$
BEGIN
 IF (tipo_servicio IS NULL) THEN
  RAISE EXCEPTION 'Error a la hora de llamar al procedimiento, se debe especificar el tipo de servicio';
 ELSIF(id_tipo_servicio IS NULL) THEN
  RAISE EXCEPTION 'Error a la hora de llamar al procedimiento, la id dada es nula';
 END IF;

 IF (tipo_servicio = 'Alojamiento')THEN
  CALL Agregar_servicio_tipo_alojamiento(id_tipo_servicio, precio);
 ELSIF (tipo_servicio = 'Vehiculo alquiler') THEN
  CALL Agregar_servicio_tipo_Vehiculo_alquiler(id_tipo_servicio, precio);
 ELSIF (tipo_servicio = 'Trasporte') THEN
  CALL Agregar_servicio_tipo_Transporte(id_tipo_servicio, precio);
 ELSIF (tipo_servicio = 'Excurcion') THEN
  CALL Agregar_servicio_tipo_Excurcion(id_tipo_servicio, precio);
 END IF;
END;
$$;
```

---

## Insertar un servicio

**Propósito**: Inserta un nuevo servicio en la base de datos, verificando que solo se ingrese un tipo de servicio a la vez.

**Parámetros**:

- `id_alojamiento`: ID del servicio de alojamiento.
- `id_va`: ID del servicio de vehículo de alquiler.
- `id_transporte`: ID del servicio de transporte.
- `id_excursion`: ID del servicio de excursión.
- `precio`: Precio del servicio.

**Lógica**:

- Verifica que solo un tipo de servicio esté presente (no nulo). Si hay más de uno, lanza una excepción.
- Si no se especifica al menos un tipo de servicio, lanza una excepción.
- Llama a la función correspondiente según el tipo de servicio especificado.

```sql
CREATE OR REPLACE PROCEDURE "ISFPP2024".sp_insertar_servicio(
    id_alojamiento integer,
    id_va text,
    id_transporte integer,
    id_excursion integer,  
    precio double precision)
LANGUAGE 'plpgsql'
AS $BODY$
DECLARE
    check_solo INTEGER;
BEGIN
    BEGIN
        -- Verificar si más de un tipo de servicio está presente
        check_solo := (id_va IS NOT NULL)::int +
                      (id_transporte IS NOT NULL)::int +
                      (id_excursion IS NOT NULL)::int +  
                      (id_alojamiento IS NOT NULL)::int;

        IF (check_solo > 1) THEN
            RAISE EXCEPTION 'Error: solo un tipo de servicio puede ser no nulo';
        ELSIF (check_solo < 1) THEN
            RAISE EXCEPTION 'Error: se debe especificar al menos un ID de servicio';
        END IF;

        -- Llamar a la función correspondiente según el tipo de servicio
        IF (id_alojamiento IS NOT NULL) THEN
            CALL "ISFPP2024".sp_insertar_servicio_tipo_alojamiento(id_alojamiento, precio);
        ELSIF (id_va IS NOT NULL) THEN
            CALL "ISFPP2024".sp_insertar_servicio_tipo_Vehiculo_alquiler(id_va, precio);
        ELSIF (id_transporte IS NOT NULL) THEN
            CALL "ISFPP2024".sp_insertar_servicio_tipo_Transporte(id_transporte, precio);
        ELSIF (id_excursion IS NOT NULL) THEN
            CALL "ISFPP2024".sp_insertar_servicio_tipo_excursion(id_excursion, precio);  
        END IF;
    EXCEPTION
        WHEN others THEN
            -- Si ocurre un error, revertir la transacción
            RAISE EXCEPTION 'Ocurrió un error durante la operación: %', SQLERRM;
    END;
END;
$BODY$;
```

---

## Eliminar un servicio

**Propósito**: Elimina un servicio de la tabla Servicios.

**Parámetros**:

- id_s: ID del servicio a eliminar.
**Lógica**:
- Verifica si el id_servicio es nulo y lanza una excepción si lo es.
- Elimina el servicio con el id_servicio especificado.

```sql
CREATE OR REPLACE PROCEDURE "ISFPP2024".sp_eliminar_servicio(
	id_s integer)
LANGUAGE 'plpgsql'
AS $BODY$
BEGIN
    IF id_s IS NULL THEN
        RAISE EXCEPTION 'La id de servicio dada es nula';
    ELSE
        BEGIN
            DELETE FROM "ISFPP2024".servicios s WHERE s.id_servicio = id_s;

            RAISE NOTICE 'El servicio con id % fue eliminado correctamente.', id_s;
        EXCEPTION
            WHEN foreign_key_violation THEN
                RAISE WARNING 'No se puede eliminar el servicio con id % debido a restricciones de clave foránea.', id_servicio;
            WHEN OTHERS THEN
                RAISE WARNING 'Ocurrió un error inesperado: %', SQLERRM;
        END;
    END IF;
END;
$BODY$;
```

---

## Quitar disponibilidad de Servicio

**Propósito**: Deshabilita un servicio, cambiando su estado a no disponible.

**Parámetros**:
id_servicio: ID del servicio a deshabilitar.

**Lógica**:

- Verifica si el id_servicio es nulo y lanza una excepción si lo es.
- Actualiza el estado del servicio a FALSE para deshabilitarlo.

```sql
CREATE OR REPLACE PROCEDURE sp_Desabilitar_Servicio(id_servicio INTEGER)
LANGUAGE plpgsql
AS $$
BEGIN
    -- Validar que la ID no sea nula
    IF $1 IS NULL THEN
        RAISE EXCEPTION 'La id de servicio dada es nula';
    END IF;

    -- Validar que exista el servicio
    IF NOT EXISTS (SELECT 1 FROM servicios WHERE servicios.id_servicio = $1) THEN
        RAISE EXCEPTION 'No se encontró el servicio con la id: %', $1;
    END IF;

    -- Cambiar el estado del servicio a falso
    UPDATE servicios
    SET status = FALSE
    WHERE servicios.id_servicio = $1;  -- Aquí estamos siendo explícitos con la tabla 'servicios'

EXCEPTION
    WHEN OTHERS THEN
        -- Manejo del error (sin ROLLBACK)
        RAISE EXCEPTION 'Ocurrió un error durante la operación: %', SQLERRM;
END;
$$;
```

---

## Insertar servicio tipo Alojamiento

**Propósito**: Agrega un servicio de tipo alojamiento.

**Parámetros**:

- id_alojamiento: ID del alojamiento.
- precio: Precio del servicio.

**Lógica**:

- Verifica si el id_alojamiento es nulo y lanza una excepción si lo es.
- Verifica la existencia del id_alojamiento en la tabla alojamientos.

Inserta el servicio si el ID es válido

```sql
CREATE OR REPLACE PROCEDURE sp_Insertar_servicio_tipo_alojamiento(id_alojamiento INTEGER, precio double precision)
LANGUAGE plpgsql
AS $$
DECLARE
    chk_id INTEGER;
BEGIN
    -- Validación del ID de alojamiento
    IF id_alojamiento IS NULL THEN
        RAISE EXCEPTION 'Error: la id de alojamiento es nula';
    END IF;

    -- Verificación de existencia del ID en la tabla alojamientos
    SELECT id INTO chk_id FROM alojamientos WHERE id = id_alojamiento;

    -- Inserción si el ID es válido
    IF chk_id IS NOT NULL THEN
        INSERT INTO Servicios (id_alojamiento, id_VA, id_Transporte, id_Excurcion, precio)
        VALUES (id_alojamiento, NULL, NULL, NULL, precio);
    ELSE
        RAISE EXCEPTION 'El id de alojamiento no existe';
    END IF;
END;
$$;
```

---

## Insertar servicio tipo Vehículo de Alquiler

```sql
CREATE OR REPLACE PROCEDURE sp_Agregar_servicio_tipo_Vehiculo_alquiler(id_VA TEXT, precio double precision)
LANGUAGE plpgsql
AS $$
DECLARE
    chk_id text;
BEGIN
    -- Validación del ID de vehículo
    IF id_VA IS NULL THEN
        RAISE EXCEPTION 'Error: la id de vehículo es nula';
    END IF;

    -- Verificación de existencia del ID en la tabla Vehiculo_de_alquiler
    SELECT id_Vehiculo INTO chk_id FROM Vehiculo_de_alquiler WHERE id_Vehiculo = id_VA;

    -- Inserción si el ID es válido
    IF chk_id IS NOT NULL THEN
        INSERT INTO Servicios (id_alojamiento, id_VA, id_Transporte, id_Excurcion, precio, status)
        VALUES (NULL, id_VA, NULL, NULL, precio, true);
    ELSE
        RAISE EXCEPTION 'El id de vehículo no existe';
    END IF;
END;
$$;
```

---

## Procedimiento para agregar servicio tipo Excurción

```sql

CREATE OR REPLACE PROCEDURE "ISFPP2024".sp_insertar_servicio_tipo_excursion(
    excursion integer,
    precio double precision)
LANGUAGE 'plpgsql'
AS $BODY$
DECLARE
    dni_empleado integer;
   
BEGIN
    BEGIN
        -- Validación del ID de excursión
        IF excursion IS NULL THEN
            RAISE EXCEPTION 'Error: la id de excursión es nula';
        END IF;

        -- Obtener el guía y el estado de la excursión
        SELECT e.guia
        INTO dni_empleado
        FROM "ISFPP2024".excursiones e
        WHERE e.id = excursion;
        
        -- Verificar si no se encontró el ID de excursión
        IF NOT FOUND THEN
            RAISE EXCEPTION 'Error: no existe la excursión con id %', excursion;
        END IF;

        -- Insertar los datos en la tabla servicios
        INSERT INTO "ISFPP2024".servicios(id_excursion, precio, dni_personal, status)
        VALUES (excursion, precio, dni_empleado);

    EXCEPTION
        WHEN foreign_key_violation THEN
            RAISE EXCEPTION 'El id de excursión no existe';
        WHEN others THEN
            RAISE EXCEPTION 'Ocurrió un error durante la operación: %', SQLERRM;
    END;
END;
$BODY$;
        -- Insertar los datos en la tabla servicios
        INSERT INTO "ISFPP2024".servicios(id_excursion, precio, dni_personal, status)
        VALUES (excursion, precio, dni_empleado, status_excursion);

    EXCEPTION
        WHEN foreign_key_violation THEN
            RAISE EXCEPTION 'El id de excursión no existe';
        WHEN others THEN
            RAISE EXCEPTION 'Ocurrió un error durante la operación: %', SQLERRM;
    END;
END;
$BODY$;

```

---

## Insertar tipo de transporte

**Propósito**: Agrega un servicio de tipo transporte.

**Parámetros**:

- id_Transporte: ID del transporte.
- precio: Precio del servicio.

**Lógica**:

- Verifica si el id_Transporte es nulo y lanza una excepción si lo es.
- Verifica la existencia del id_Transporte en la tabla Transporte.
- Inserta el servicio si el ID es válido.

```sql
CREATE OR REPLACE PROCEDURE sp_Insertar_servicio_tipo_Transporte(id_Transporte INTEGER, precio double precision)
LANGUAGE plpgsql
AS $$
DECLARE
    chk_id INTEGER;
BEGIN
    -- Validación del ID de transporte
    IF id_Transporte IS NULL THEN
        RAISE EXCEPTION 'Error: la id de transporte es nula';
    END IF;

    -- Verificación de existencia del ID en la tabla Transporte
    SELECT id INTO chk_id FROM Transporte WHERE id = id_Transporte;

    -- Inserción si el ID es válido
    IF chk_id IS NOT NULL THEN
        INSERT INTO Servicios (id_alojamiento, id_VA, id_Transporte, id_Excurcion, precio)
        VALUES (NULL, NULL, id_Transporte, NULL, precio);
    ELSE
        RAISE EXCEPTION 'El id de transporte no existe';
    END IF;
END;
$$;
```

---

## Modificar precio de un servicio

**Propósito**: Modifica el precio de un servicio en la tabla Servicios.

**Parámetros**:

- id_servicio: ID del servicio cuyo precio se desea modificar.
- precio: Nuevo precio que se asignará al servicio.

**Lógica**:

- Verifica si el id_servicio es nulo. Si es así, lanza una excepción indicando que el ID no puede ser nulo.
- Intenta actualizar el precio del servicio en la tabla Servicios usando el id_servicio proporcionado.
- Si no se encuentra ningún servicio con el id_servicio especificado, lanza una excepción indicando que el servicio no existe.

```sql
CREATE OR REPLACE PROCEDURE sp_Modificar_Servicio_precio(id_servicio INTEGER, precio double precision)
LANGUAGE plpgsql
AS $$
BEGIN
    	-- Verificar si el id_servicio es nulo
    	IF id_servicio IS NULL THEN
        	RAISE EXCEPTION 'El id del servicio no puede ser nulo';
    	END IF;  

	IF NOT EXISTS (SELECT 1 FROM servicios WHERE id_servicio = $1) THEN
    		RAISE EXCEPTION 'No se encontró el servicio con la id: %', $1;
	END IF;

    	-- Intentar actualizar el precio del servicio
    	UPDATE Servicios
    	SET precio = precio
    	WHERE id_servicio = $1;

	EXCEPTION
		WHEN OTHERS THEN
        	-- Revertir los cambios en caso de error
        	RAISE EXCEPTION 'Ocurrió un error durante la operación: %', SQLERRM;	
END;
$$;
```
