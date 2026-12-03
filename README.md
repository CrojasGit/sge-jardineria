# Sistema de Gestión Empresarial (SGE) - Jardinería Verde

Despliegue de un ERP con **Odoo 19** sobre **PostgreSQL 18** mediante Docker Compose.
Proyecto de prácticas adaptado a un negocio de jardinería (plantas, kits, servicios).

## 1. Arranque y verificación

```bash
cd sge-jardineria
docker compose up -d          # sube los servicios web (Odoo) y db (PostgreSQL)
docker compose ps            # estado de los contenedores
curl http://localhost:8069/web/health    # {"status": "pass"}
curl http://localhost:8069/              # página web de la tienda (Home)
```

- **Puerto web:** `8069` (API + interfaz web). Longpolling en `8072`.
- **Base de datos:** `jardineria` (PostgreSQL 18, creación automática por la imagen).

## 2. Datos de acceso

| Rol | Usuario | Contraseña |
|---|---|---|
| Administrador (sistema) | `admin` | `jardingreen_admin` |
| Empleado (ventas/inventario) | `jardero` | `jardero_12345` |
| Cliente | `cliente` | `cliente_12345` |

## 3. Módulos instalados

- **Principales:** `sales_management` (Ventas) y `stock` (Inventario).
- **Complementarios:** `account` (Facturación) y `mass_mailing` (Marketing).
- **Extras:** `mrp` (Manufacturing) y `website`/`website_sale` (Sitio web + tienda en línea).

Datos iniciales (ya cargados en los volúmenes de Docker):
- Empresa **Jardinería Verde** (Hacienda del Jardín, Mexico; phone +52 55 1234 5678; VAT XA0X08010AX5).
- Productos/servicios: Peperomia obtusifolia, Monstera deliciosa, Set de Pintura Verde (3 L), Kit de Plantación, Set de Hierbas Aromáticas, Mantenimiento de maceta, Plantación en maceta, Fertilización trimestral.
- Stock inicial colocado en el almacén (Peperomia 24 uds, Monstera 18 uds, Set de pintura 40 uds, Kit de plantación 15 uds, Hierbas 60 uds).
- Pricelist de ventas y contactos iniciales.

## 4. Páginas web (Sitio Web)

Páginas web ya creadas:

- `/` — Página de inicio (Home) con descripción del negocio.
- `/productos` — Productos y servicios (bloques generados desde ORM, con enlaces a `/shop/<id>`).
- `/contacto` — Datos de contacto: teléfono, dirección y email de Jardinería Verde.
- Menú de navegación con enlaces a todas las páginas (se muestran en la cabecera del sitio).
- La tienda en línea está disponible en `/shop`.


## 5. Persistencia de datos

Los datos de PostgreSQL (`odoo-db-data`) y de Odoo (`odoo-web-data`: filestore, sesiones, índices)
son volúmenes Docker nominales:

```bash
docker compose exec db psql -U odoo -d jardineria -c "SELECT count(*) FROM sale_order;"   # datos sobreviven al reiniciar
```

Para la verificación de la persistencia:

```bash
docker compose restart
docker compose ps            # contenedores Running
curl -s http://localhost:8069/web/health   # {"status": "pass"}
```

## 6. Credenciales y seguridad

`docker compose up -d --env-file .env` usa `.env` (no comiteado a git). Credenciales de BD por defecto:
`odoo` / `jardineria_secret`, DB `jardineria`.

---

