## Tabla Personal

se insertan dos filas de Prueba en `personal` a traves del procedimiento

```sql
CALL "ISFPP2024".sp_insertar_empleado(67967796, 'Admin', 50000, 'Juan', 'Pérez');
CALL "ISFPP2024".sp_insertar_empleado(45326910, 'User', 30000, 'María', 'Gómez');
```

Resultado esperado:

| dni_personal | rol | salario | apellido | nombre |
| ---------- | ----------- | ------- | ------- | -------|
| 67967796 | Admin | 50000 | Perez | Juan |
| 45326910 | User | 30000 | Maria | Gomez |

### Modificaciones del rol

**Prueba 1**: Actualización exitosa del rol

```sql
CALL "ISFPP2024".sp_personal_modificar_rol(67967796, 'Manager');
SELECT * FROM "ISFPP2024".personal WHERE dni_personal = 67967796; -- Validar que el rol sea 'Manager'
```

**Prueba 2**: Error por DNI inexistente

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_personal_modificar_rol(99999999, 'User');
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 3**: Rol con valor nulo (verificar manejo de errores)

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_personal_modificar_rol(67967796, NULL);
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

### Modificaciones de salario

**Prueba 1**: Actualización exitosa del salario

```sql
CALL "ISFPP2024".sp_personal_modificar_salario(45326910, 40000);
SELECT * FROM "ISFPP2024".personal WHERE dni_personal = 45326910; -- Validar que el salario sea 40000
```

**Prueba 2**: Error por DNI inexistente

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_personal_modificar_salario(99999999, 45000);
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 3**: Salario negativo (verificar manejo de errores)

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_personal_modificar_salario(45326910, -5000);
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

### Modificaciones de nombre

**Prueba 1**: Actualización exitosa del nombre

```sql
CALL "ISFPP2024".sp_personal_modificar_nombre(67967796, 'Carlos');
SELECT * FROM "ISFPP2024".personal WHERE dni_personal = 67967796; -- Validar que el nombre sea 'Carlos'
```

**Prueba 2**: Error por DNI inexistente

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_personal_modificar_nombre(99999999, 'Pedro');
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 3**: Nombre nulo o vacío

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_personal_modificar_nombre(67967796, NULL);
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 4**: Nombre largo (más de 20 caracteres)

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_personal_modificar_nombre(67967796, 'NombreExcesivamenteLargo');
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

### Modificacion de apellido

**Prueba 1**: Actualización exitosa del apellido

```sql
CALL "ISFPP2024".sp_personal_modificar_apellido(45326910, 'López');
SELECT * FROM "ISFPP2024".personal WHERE dni_personal = 45326910; -- Validar que el apellido sea 'López'
```

**Prueba 2**: Error por DNI inexistente

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_personal_modificar_apellido(99999999, 'Fernández');
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 3**: Apellido nulo o vacío

```sql
DO $$
BEGIN
    BEGIN
        CALL sp_personal_modificar_apellido(45326910, NULL);
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 4**: Apellido largo (más de 20 caracteres)

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_personal_modificar_apellido(45326910, 'ApellidoExcesivamenteLargo');
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

---

## Tabla Servicios

### Insertar servicios

**insert de servicios transporte**

```sql
CALL "ISFPP2024".sp_insertar_servicio(
 null,
 null,
 20,
 null,
 12000
)
```

**insert de servicios vehiculo alquiler**

```sql
CALL "ISFPP2024".sp_insertar_servicio(
 null,
 'AA-101-AA',
 null,
 null,
 15000
)
```

**insert de servicios alojamiento**

```sql
CALL "ISFPP2024".sp_insertar_servicio(
 10,
    null,
 null,
 null,
 35000
)

```

**insert de servicio excursion**

```sql
CALL "ISFPP2024".sp_insertar_servicio(
 null,
    null,
 null,
 10,
 5000
) 
```

**ejemplo sobrecarga error**

```sql
CALL "ISFPP2024".sp_insertar_servicio(
 1,
    'AA-101-AA',
 3,
 10,
 5000
)
```

### Desactivar servicios

**Prueba 1**: Deshabilitar un servicio existente

```sql
CALL "ISFPP2024".sp_Desabilitar_Servicio(2);
SELECT * FROM "ISFPP2024".servicios WHERE id_servicio = 2; -- Validar que el estado sea FALSE
```

**Prueba 2**: Intentar deshabilitar un servicio inexistente

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_Desabilitar_Servicio(999); -- Servicio inexistente
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 3**: Intentar deshabilitar con un ID nulo

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_Desabilitar_Servicio(NULL); -- ID nulo
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

### Modificacion de precio

**Prueba 1**: Modificar el precio de un servicio existente

```sql
CALL "ISFPP2024".sp_Modificar_Servicio_precio(1, 250.0);
SELECT * FROM "ISFPP2024".servicios WHERE id_servicio = 1; -- Validar que el precio sea 250.0
```

**Prueba 2**: Intentar modificar el precio de un servicio inexistente

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_Modificar_Servicio_precio(999, 500.0); -- Servicio inexistente
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 3**: Intentar modificar el precio con un ID nulo

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_Modificar_Servicio_precio(NULL, 150.0); -- ID nulo
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 4**: Intentar modificar el precio con un valor nulo

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_Modificar_Servicio_precio(3, NULL); -- Precio nulo
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 5**: Intentar modificar el precio con un valor negativo

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_Modificar_Servicio_precio(3, -50.0); -- Precio negativo
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

### Borrar Servicio existente

```sql
CALL "ISFPP2024".sp_eliminar_servicio(40)
```

### Borrar Servicio inexistente

```sql
CALL "ISFPP2024".sp_eliminar_servicio(300)
```

---

## Tabla Adicionales Reserva

Se comienza insertando filas de Prueba

```sql
CALL "ISFPP2024".sp_insertar_adicionales_reserva(1,60);
CALL "ISFPP2024".sp_insertar_adicionales_reserva(2,61);
CALL "ISFPP2024".sp_insertar_adicionales_reserva(3,62);
```

Filas insertadas esperadas:

| id_seguro | id_reserva | precio |
| ---------- | ----------- | ------- |
| 1 | 60 | 50.00 |
| 2 | 61 | 150.00 |
| 3 | 62 | 75.00 |

**Prueba 1**: Actualizar seguro con datos válidos

```sql
CALL "ISFPP2024".sp_modificar_adicionales_reserva_seguro(60, 1, 2);
SELECT * FROM "ISFPP2024".adicionales_reserva WHERE id_reserva = 60; -- Validar que id_seguro sea 2
```

**Prueba 2**: Intentar actualizar un seguro inexistente en adicionales_reserva

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_modificar_adicionales_reserva_seguro(99999, 1, 2); -- Reserva inexistente
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 3**: Intentar actualizar usando un seguro antiguo que no existe

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_modificar_adicionales_reserva_seguro(61, 9999, 2); -- id_seguro_old no existe
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 4**: Intentar actualizar a un seguro nuevo que no existe

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_modificar_adicionales_reserva_seguro(62, 3, 9999); -- id_seguro_new no existe
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

### Borrar adicionales paquetes usados

```sql
CALL "ISFPP2024".sp_eliminar_adicionales_reserva(60,1)
CALL "ISFPP2024".sp_eliminar_adicionales_reserva(61,2)
CALL "ISFPP2024".sp_eliminar_adicionales_reserva(62,3)
```

## Tabla adicionales paquete

Lo primero es agregar filas de Prueba

```sql
CALL "ISFPP2024".sp_insertar_adicionales_paquete(3,1);
CALL "ISFPP2024".sp_insertar_adicionales_paquete(7,2);
CALL "ISFPP2024".sp_insertar_adicionales_paquete(8,3);
```

Filas insertadas esperadas:

| id_seguro | id_paquete | precio |
| ---------- | ----------- | ------- |
| 1 | 3 | 50.00 |
| 2 | 7 | 150.00 |
| 3 | 8 | 75.00 |

**Prueba 1**:Actualizar seguro con datos válidos

```sql
CALL "ISFPP2024".sp_modificar_adicionales_paquete_seguro(3, 1, 3);
SELECT * FROM "ISFPP2024".adicionales_paquete WHERE id_paquete = 3; -- Validar que id_seguro sea 3
```

**Prueba 2**: Intentar actualizar un seguro inexistente en adicionales_paquete

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_modificar_adicionales_paquete_seguro(99999, 1, 3); -- Paquete inexistente
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 3**: Intentar actualizar usando un seguro antiguo que no existe

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_modificar_adicionales_paquete_seguro(7, 99, 3); -- id_seguro_old no existe
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

**Prueba 4**: Intentar actualizar a un seguro nuevo que no existe

```sql
DO $$
BEGIN
    BEGIN
        CALL "ISFPP2024".sp_modificar_adicionales_paquete_seguro(8, 3, 99); -- id_seguro_new no existe
    EXCEPTION
        WHEN OTHERS THEN
            RAISE NOTICE 'Error esperado: %', SQLERRM;
    END;
END;
$$;
```

### Borrar el adicional del paquete

```sql
CALL "ISFPP2024".sp_eliminar_adicionales_paquete(8,3)
```

---

## Tabla Calificaciones

### Insert calificacio valida

```sql
CALL "ISFPP2024".sp_insertar_calificacion(23456789,1,'regular',3);
```

### Eliminar la calificacion

```sql
CALL "ISFPP2024".sp_eliminar_calificacion(1,23456789)
```

### insert calificacion cliente no realizo el viaje

```sql
CALL "ISFPP2024".sp_insertar_calificacion(23456789,9,'bueno',7);
```

---

## Tabla item reserva

### Metodo insert de item_reserva

```sql
CALL "ISFPP2024".sp_insertar_item_reserva(10,10)
```

### Eliminar fila de item_reserva

```sql
CALL "ISFPP2024".sp_eliminar_item_reserva(10,10)
```
