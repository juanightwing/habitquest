# Diagrama entidad-relación de HabitQuest

```mermaid
erDiagram
    USUARIO ||--o{ HABITO : tiene
    HABITO ||--o{ REGISTRO_DIARIO : tiene
    USUARIO ||--o{ LOGRO_USUARIO : gana
    LOGRO ||--o{ LOGRO_USUARIO : "lo ganan"

    USUARIO {
        int id PK
        string nombre
        string correo
        string contrasena_cifrada
        int xp_total
        int nivel
    }
    HABITO {
        int id PK
        string nombre
        string dificultad
        string frecuencia
        string categoria
        date fecha_creacion
        int usuario_id FK
    }
    REGISTRO_DIARIO {
        int id PK
        date fecha
        int habito_id FK
    }
    LOGRO {
        int id PK
        string nombre
        string descripcion
        string tipo_condicion
        int valor_objetivo
        string rareza
        int xp_recompensa
    }
    LOGRO_USUARIO {
        int id PK
        int usuario_id FK
        int logro_id FK
        date fecha_obtenido
    }
```