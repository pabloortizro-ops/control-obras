# IEMSA — Sistema de Control Integral de Obras (Fase 1)

Sistema web local para control de proyectos electromecánicos: presupuesto vs. ejercido,
captura de costos, importación de CFDI y reportes de desviaciones.

---

## Requisitos previos

| Herramienta | Versión mínima |
|-------------|----------------|
| Docker Desktop | 24.x |
| Docker Compose | 2.x (incluido en Docker Desktop) |

No se requiere Python ni PostgreSQL instalados localmente; todo corre en contenedores.

---

## Instalación y primer arranque

### 1. Copiar variables de entorno

```bash
cp .env.example .env
```

Edita `.env` y **cambia `SECRET_KEY`** por una cadena aleatoria de al menos 32 caracteres.

### 2. Levantar el sistema

```bash
docker compose up --build
```

Al arrancar por primera vez Docker ejecuta automáticamente:
- `alembic upgrade head` — crea todas las tablas
- `python scripts/seed.py` — carga datos iniciales
- `uvicorn` en modo `--reload`

### 3. Abrir en el navegador

```
http://localhost:8000
```

---

## Credenciales iniciales

| Usuario | Contraseña | Rol |
|---------|-----------|-----|
| `admin` | `iemsa2025` | Administrador |
| `residente1` | `residente123` | Residente de obra |
| `capturista1` | `captura123` | Capturista |

> **Importante:** cambia las contraseñas desde *Catálogos → Usuarios* antes de poner el sistema en uso.

---

## Estructura del proyecto

```
.
├── app/
│   ├── main.py              # Punto de entrada FastAPI
│   ├── config.py            # Configuración (env vars)
│   ├── database.py          # Motor SQLAlchemy
│   ├── dependencies.py      # Auth y flash messages
│   ├── models/              # Modelos SQLAlchemy
│   ├── routers/             # Endpoints por módulo
│   ├── services/            # Lógica de negocio
│   ├── templates/           # Jinja2 HTML
│   └── static/              # CSS y JS
├── alembic/                 # Migraciones de base de datos
├── scripts/
│   ├── seed.py              # Datos iniciales
│   └── backup.sh            # Respaldo automático de BD
├── tests/                   # Pruebas unitarias
├── uploads/cfdi/            # XMLs CFDI subidos (volumen Docker)
├── docker-compose.yml
├── Dockerfile
└── .env.example
```

---

## Módulos disponibles (Fase 1)

| Pantalla | Ruta |
|----------|------|
| Dashboard con semáforo | `/dashboard` |
| Lista y ficha de obras | `/obras` |
| Captura de costo | `/costos/captura` |
| Importación masiva CFDI (ZIP) | `/cfdi/importar` |
| Reporte de desviaciones | `/reportes/desviaciones/{obra_id}` |
| Catálogo de clientes | `/catalogos/clientes` |
| Catálogo de partidas | `/catalogos/partidas` |
| Catálogo de proveedores | `/catalogos/proveedores` |
| Gestión de usuarios | `/catalogos/usuarios` |

---

## Exportar reportes

Desde el reporte de desviaciones de cualquier obra:

- **Excel** → botón "Excel" o `?formato=excel`
- **PDF** → botón "PDF" o `?formato=pdf`

---

## Correr tests

Los tests usan SQLite en memoria; no requieren Docker.

```bash
# Instalar dependencias localmente
pip install -r requirements.txt

# Correr tests
pytest tests/ -v
```

---

## Respaldo de la base de datos

Desde el host donde corre Docker:

```bash
docker exec iemsa_db sh /backups/backup.sh
```

O programar con cron (ejemplo: diario a las 2 AM):

```
0 2 * * * docker exec iemsa_db sh /backups/backup.sh >> /var/log/iemsa_backup.log 2>&1
```

Los respaldos se guardan en `./scripts/` con formato `iemsa_control_YYYYMMDD_HHMMSS.sql.gz`.
Los archivos con más de 30 días se eliminan automáticamente.

---

## Roles y permisos

| Acción | admin | residente | capturista | lectura |
|--------|:-----:|:---------:|:----------:|:-------:|
| Ver dashboard y reportes | ✓ | ✓ | ✓ | ✓ |
| Capturar costos | ✓ | ✓ | ✓ | — |
| Crear/editar obras | ✓ | ✓ | ✓ | — |
| Cancelar CFDI | ✓ | ✓ | ✓ | — |
| Gestionar catálogos | ✓ | — | — | — |
| Crear/editar usuarios | ✓ | — | — | — |
| Cargar costos a obra finalizada | ✓ | — | — | — |

---

## Notas técnicas

- **Montos**: pesos mexicanos (MXN), `Numeric(18,2)`
- **Fechas**: almacenadas en UTC, mostradas en DD/MM/AAAA
- **CFDI**: se soporta versión 3.3 y 4.0 del SAT
- **Histórico inmutable**: ningún costo se elimina, solo se marca `cancelado`
- **Bitácora**: toda creación/edición/cancelación queda registrada en la tabla `bitacora`
- **Sesiones**: cookie httponly, expiran a las 8 horas

---

## Fases futuras

- **Fase 2**: Cuentas por cobrar, cuentas por pagar, tesorería
- **Fase 3**: Inventario de materiales, ordenes de compra
- **Fase 4**: Módulo fiscal, integración PAC, multi-empresa
