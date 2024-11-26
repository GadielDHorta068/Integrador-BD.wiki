
## Tabla Adicionales Paquete

La tabla adicionales_paquete es la tabla intermedia entre la  seguros_viaje.  Cada registro contiene un identificador de paquete, un identificador de seguro y el precio del adicional. Se asegura que tanto el paquete como el seguro existan en sus respectivas tablas (paquetes y seguroViaje) mediante claves foráneas. Y por medio de un trigger.

- **id_paquetes**: Clave foránea que referencia a `paquetes(id_paquete)`.
- **id_seguro**: Clave foránea que referencia a `seguroViaje(id_seguro)`.
- **precio**: Columna de tipo `numeric(40,2)` que no permite valores nulos y debe ser mayor a 0.

```sql
CREATE TABLE IF NOT EXISTS "ISFPP2024".adicionales_paquete
(
    id_seguro integer NOT NULL,
    precio numeric(40,2) NOT NULL,
    id_paquete integer NOT NULL,
    CONSTRAINT adicionales_paquete_pkey PRIMARY KEY (id_seguro, id_paquete),
    CONSTRAINT fk_adicionales_paquete_id_paquete FOREIGN KEY (id_paquete)
        REFERENCES "ISFPP2024".paquetes (id_paquete) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE CASCADE,
    CONSTRAINT fk_adicionales_paquete_id_seguro FOREIGN KEY (id_seguro)
        REFERENCES "ISFPP2024".seguroviaje (id_seguro) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT adicionales_paquete_precio_check CHECK (precio > 0::numeric)
);
```

---

## Tabla Adicionales Reserva

La tabla adicionales_reserva gestiona los adicionales de seguros asociados a las reservas. Cada registro incluye un identificador de seguro, un identificador de reserva y el precio del seguro adicional. Las claves foráneas aseguran que tanto el seguro como la reserva existan en sus respectivas tablas (SeguroViaje y Reservas).

- **id_seguro**: Clave foránea que referencia a `SeguroViaje(id_seguro)`.
- **id_reserva**: Clave foránea que referencia a `Reservas(id_reserva)`.
- **precio**: Columna de tipo `numeric(40,2)` que no permite valores nulos y debe ser mayor a 0.

```sql
CREATE TABLE"ISFPP2024".adicionales_reserva
(
    id_seguro smallint NOT NULL,
    id_reserva smallint NOT NULL,
    precio numeric(40,2) NOT NULL,
    CONSTRAINT adicionales_reserva_pkey PRIMARY KEY (id_seguro, id_reserva),
    CONSTRAINT fk_adicionales_reserva_id_reserva FOREIGN KEY (id_reserva)
        REFERENCES "ISFPP2024".reservas (id_reserva) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE CASCADE,
    CONSTRAINT fk_adicionales_reserva_id_seguro FOREIGN KEY (id_seguro)
        REFERENCES "ISFPP2024".seguroviaje (id_seguro) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT adicionales_reserva_precio_check CHECK (precio > 0::numeric)
)
```

## Tabla Calificaciones

*La tabla Calificaciones permite a los clientes calificar los servicios ofrecidos por la empresa, registrando un puntaje (del 1 al 10) y una breve reseña (máximo 50 caracteres) sobre el servicio recibido.

**ID_cliente**: Clave foránea que referencia a la tabla `Clientes` en la columna `Idnombre`. También tiene una restricción de clave foránea adicional que referencia a `clientes(dni)`.

**ID_servicio**: Clave foránea que referencia a la tabla `Servicio` en la columna `Idnombre`. También tiene una restricción de clave foránea adicional que referencia a `servicios(id_servicio)`.

- **detalle**: Columna de tipo `varchar(50)` que no permite valores nulos.
- **puntaje**: Columna de tipo `SMALLINT` que no permite valores nulos y debe estar entre 1 y 10.

**Clave primaria compuesta**: Compuesta por `ID_cliente` y `ID_servicio`.

[Contenido de la tabla](https://github.com/GadielDHorta068/Integrador-BD/wiki/Contenido-de-tablas#contenido-de-la-tabla-calificaciones)

```sql
CREATE TABLE IF NOT EXISTS Calificaciones(
    -- Claves foráneas
    ID_cliente INTEGER CONSTRAINT fk_Cliente FOREIGN KEY
        (ID_cliente) REFERENCES Clientes(Idnombre),
    ID_servicio SMALLINT CONSTRAINT fk_Servicio FOREIGN KEY
        (ID_servicio) REFERENCES Servicio(Idnombre),

    -- Clave primaria compuesta
    CONSTRAINT pk_calificaciones PRIMARY KEY (ID_cliente, ID_servicio),

    -- Otras columnas
    detalle varchar(50) NOT NULL,
    puntaje SMALLINT NOT NULL CONSTRAINT chk_puntaje
        CHECK (puntaje BETWEEN 1 AND 10)
);

ALTER TABLE calificaciones
ADD CONSTRAINT fk_dni_cliente_calificaciones_foreign FOREIGN KEY (id_cliente)
REFERENCES clientes(dni);

ALTER TABLE calificaciones
ADD CONSTRAINT fk_dni_servicios_calificaciones_foreign FOREIGN KEY (id_servicio)
REFERENCES servicios(id_servicio);
```

---
## Tabla Personal

Se debe mantener registro de la información sobre los empleados de la empresa, incluyendo nombres, roles y datos de contacto. Algunos estarán asignados a reservas y registra su tipo de participación (agente de reserva, guía turístico, chofer, etc.).

- **DNI_Personal**: Clave primaria de tipo `integer`.
- **rol**: Columna de tipo `varchar(10)` que no permite valores nulos y debe comenzar con una letra mayúscula.
- **salario**: Columna de tipo `double precision` que no permite valores nulos y debe ser mayor a 0.
- **nombre**: Columna de tipo `varchar(20)` que no permite valores nulos y debe comenzar con una letra mayúscula.
- **apellido**: Columna de tipo `varchar(20)` que no permite valores nulos y debe comenzar con una letra mayúscula.

[Contenido de la tabla Personal](https://github.com/GadielDHorta068/Integrador-BD/wiki/Contenido-de-tablas#contenido-de-la-tabla-personal)

```sql
CREATE TABLE IF NOT EXISTS Personal(
    DNI_Personal integer NOT NULL
        CONSTRAINT pk_dni_Personal primary key (DNI_Personal),
    rol varchar(10) NOT NULL
        CONSTRAINT chk_rol_format CHECK (rol ~* '^[A-Z].*'),
    salario double precision NOT NULL
        CONSTRAINT chk_salario_Personal CHECK (salario > 0),
    nombre varchar(20) NOT NULL
        CONSTRAINT chk_nombre_format CHECK (nombre ~* '^[A-Z].*'),
    apellido varchar(20) NOT NULL
        CONSTRAINT chk_apellido_format CHECK (apellido ~* '^[A-Z].*')
);
```

---


## Tabla Servicios

La tabla Servicios gestiona la información de los servicios ofrecidos, relacionados con diferentes tipos de actividades como alquiler de vehículos, transporte, excursiones y alojamiento. Cada servicio tiene un identificador único y se asocia a uno de los tipos mencionados. La restricción en la tabla asegura que solo uno de los campos de referencia (ID_Vehiculo_alquiler, ID_Transporte, ID_excursion, ID_alojamiento) pueda estar presente en un servicio en particular, lo que permite garantizar que cada servicio esté relacionado de manera exclusiva con un tipo específico.

- **ID_Servicio**: Clave primaria de tipo `SMALLINT`.
- **ID_Vehiculo_alquiler**: Clave foránea que referencia a `Vehiculos_de_alquiler(ID_Vehiculo)`.
- **ID_Transporte**: Clave foránea que referencia a `Vehiculos_de_alquiler(ID_Transporte)`.
- **ID_excursion**: Clave foránea que referencia a `Excursiones(ID_Excursion)`.
- **ID_alojamiento**: Clave foránea que referencia a `Alojamiento(ID_alojamiento)`.

**nombre**: Columna de tipo `TEXT` que no permite valores nulos.  
**precio**: Columna de tipo `double precision` que no permite valores nulos y debe ser mayor a 0.

**Restricción de un solo ID**: Asegura que solo uno de los IDs (`ID_Vehiculo_alquiler`, `ID_Transporte`, `ID_excursion`, `ID_alojamiento`) sea no nulo.

[Contenido de la tabla](https://github.com/GadielDHorta068/Integrador-BD/wiki/Contenido-de-tablas#contenido-de-la-tabla-servicios)

```sql
CREATE TABLE IF NOT EXISTS "ISFPP2024".servicios
(
    id_servicio integer NOT NULL DEFAULT nextval('"ISFPP2024".servicios_id_seq'::regclass),
    id_vehiculo_alquiler character varying(40) COLLATE pg_catalog."default" DEFAULT NULL::character varying,
    id_transporte integer,
    id_excursion integer,
    id_alojamiento integer,
    precio double precision NOT NULL,
    dni_personal integer,
    status boolean DEFAULT true,
    nombre text COLLATE pg_catalog."default",
    CONSTRAINT servicios_pkey PRIMARY KEY (id_servicio),
    CONSTRAINT idx_unique_servicio_fk UNIQUE (id_vehiculo_alquiler, id_transporte, id_excursion, id_alojamiento),
    CONSTRAINT unique_id_alojamiento UNIQUE (id_alojamiento),
    CONSTRAINT unique_id_excursion UNIQUE (id_excursion),
    CONSTRAINT unique_id_transporte UNIQUE (id_transporte),
    CONSTRAINT unique_id_vehiculo_alquiler UNIQUE (id_vehiculo_alquiler),
    CONSTRAINT fk_alojamiento FOREIGN KEY (id_alojamiento)
        REFERENCES "ISFPP2024".alojamientos (id_alojamiento) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT fk_excursion FOREIGN KEY (id_excursion)
        REFERENCES "ISFPP2024".excursiones (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT fk_transporte FOREIGN KEY (id_transporte)
        REFERENCES "ISFPP2024".transporte (id_transporte) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT fk_vehiculos_de_alquiler FOREIGN KEY (id_vehiculo_alquiler)
        REFERENCES "ISFPP2024".vehiculos_de_alquiler (id_vehiculo) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT chk_dni_length CHECK (length(dni_personal::text) = 8),
    CONSTRAINT chk_precio_servicio CHECK (precio > 0::double precision),
    CONSTRAINT chk_un_solo_id CHECK (((id_vehiculo_alquiler IS NOT NULL)::integer + (id_transporte IS NOT NULL)::integer + (id_excursion IS NOT NULL)::integer + (id_alojamiento IS NOT NULL)::integer) = 1)
);
```

---

## Tabla de item_reserva

Cada servicio asociado a una reserva es registrado en la tabla item_reserva. Esta tabla mantiene el precio del servicio para la reserva específica y asegura que cada servicio se encuentre vinculado correctamente a una reserva existente.

- **id_servicio**:
- **id_reserva**:
- **precio**:

```sql

CREATE TABLE IF NOT EXISTS "ISFPP2024".item_reserva
(
    id_servicio smallint NOT NULL,
    id_reserva smallint NOT NULL,
    precio double precision,
    CONSTRAINT fk_item_reserva PRIMARY KEY (id_servicio, id_reserva),
    CONSTRAINT fk_item_reserva_id_reserva FOREIGN KEY (id_reserva)
        REFERENCES "ISFPP2024".reservas (id_reserva) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE CASCADE,
    CONSTRAINT fk_item_reserva_id_servicio FOREIGN KEY (id_servicio)
        REFERENCES "ISFPP2024".servicios (id_servicio) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
);
```
