# Modelo de datos de HabitQuest

Todas las tablas llevan un id único (llave primaria).
Las llaves foráneas guardan el id de otra tabla.

## usuario
- id
- nombre
- correo
- contrasena_cifrada
- xp_total
- nivel

## habito
- id
- nombre
- dificultad
- frecuencia
- categoria
- fecha_creacion
- usuario_id (llave foránea a usuario)

## registro_diario
- id
- fecha
- habito_id (llave foránea a habito)

## logro
- id
- nombre
- descripcion
- tipo_condicion
- valor_objetivo
- rareza
- xp_recompensa

## logro_usuario
- id
- usuario_id (llave foránea a usuario)
- logro_id (llave foránea a logro)
- fecha_obtenido

## Relaciones
- Un usuario tiene muchos hábitos.
- Un hábito tiene muchos registros diarios.
- Un usuario puede tener muchos logros, y un logro lo pueden tener muchos usuarios (por eso existe logro_usuario).