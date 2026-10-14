# 🗄️ Base de Datos PostgreSQL

Para la persistencia de datos del proyecto se utilizó **PostgreSQL 18** conectado mediante **JDBC puro**. A continuación se detalla el script SQL para la creación de las tablas y el cargue de los datos predeterminados.

---

## 1. Script de Creación de Tablas (DDL)

```sql
-- 1. Crear base de datos (ejecutar en pgAdmin o consola psql)
CREATE DATABASE seguros_db;

-- 2. Tabla de Asegurados (Datos predeterminados)
CREATE TABLE IF NOT EXISTS asegurados (
    identificacion VARCHAR(20) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    correo_electronico VARCHAR(100) NOT NULL
);

-- 3. Tabla principal de Seguros
CREATE TABLE IF NOT EXISTS seguros (
    numero VARCHAR(30) PRIMARY KEY,
    fecha_expedicion DATE NOT NULL,
    valor NUMERIC(15, 2) NOT NULL,
    estado VARCHAR(20) NOT NULL, -- 'ACTIVO', 'INACTIVO', 'VENCIDO'
    tipo_seguro VARCHAR(20) NOT NULL, -- 'VIDA' o 'VEHICULO'
    asegurado_id VARCHAR(20) NOT NULL REFERENCES asegurados(identificacion) ON DELETE CASCADE,
    -- Campos para Seguro de Vida
    nombre_beneficiario VARCHAR(100),
    parentesco VARCHAR(50),
    -- Campo para Seguro de Vehículo
    marca VARCHAR(50)
);
```

--- 
## Inserción de Datos Iniciales de Asegurados
```sql
-- Datos predeterminados de asegurados
INSERT INTO asegurados (identificacion, nombre, correo_electronico) 
VALUES 
    ('1001', 'Carlos Mendoza', 'carlos.mendoza@email.com'),
    ('1002', 'Laura Restrepo', 'laura.restrepo@email.com'),
    ('1003', 'Andrés Gómez', 'andres.gomez@email.com')
ON CONFLICT (identificacion) DO NOTHING;