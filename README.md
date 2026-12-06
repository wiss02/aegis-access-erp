# Aegis Access ERP

Sistema empresarial de **control de accesos, inventario de activos críticos y trazabilidad operativa**, construido con **autenticación JWT (`HMAC-SHA256`)**, **permisos basados en roles (`RBAC`)**, **emisión de pases digitales verificables** y **bitácora de auditoría criptográfica encadenada con `SHA-256`** sobre **Python**, **FastAPI** y **SQLite**.

## Problema Empresarial que Resuelve

En entornos corporativos, financieros e institucionales, los registros tradicionales de ingresos, préstamos de equipos o autorizaciones carecen de segregación real de funciones y pueden ser alterados directamente en la base de datos sin dejar rastro.

**Aegis Access ERP** aplica principios de seguridad bancaria y gobierno de TI:
- **Segregación de Funciones (`RBAC`)**: Permisos diferenciados para `ADMIN`, `OPERATOR` y `AUDITOR` validados mediante tokens `JWT` firmados y contraseñas derivadas con `PBKDF2-HMAC-SHA256`.
- **Pases Digitales Antifraude**: Generación y validación en puerta de códigos de autorización firmados criptográficamente.
- **Cadena Inmutable de Auditoría (`Tamper-Evident Ledger`)**: Cada operación enlaza el hash `SHA-256` del evento previo (`prev_hash`), permitiendo detectar matemáticamente cualquier adulteración externa mediante `/api/audit/verify`.

## Arquitectura del Repositorio

- `app/security.py` — Motor criptográfico `PBKDF2`, emisor/validador `JWT (HS256)`, firma de pases digitales, modelo relacional en `SQLite` y verificador de cadena `SHA-256`.
- `app/main.py` — API REST con FastAPI (`/api/auth/login`, `/api/assets`, `/api/passes/issue`, `/api/passes/verify`, `/api/audit/logs`, `/api/audit/verify`) y consola corporativa interactiva.
- `tests/test_aegis.py` — Pruebas automatizadas de roles, validación de pases y detección de adulteración en auditoría.
- `Dockerfile` — Contenedor ligero listo para despliegue corporativo.

## Matriz de Roles y Permisos (RBAC)

| Rol | Gestión de Activos | Emisión y Validación de Pases | Auditoría e Integridad SHA-256 |
| :--- | :--- | :--- | :--- |
| **ADMIN** | Lectura y escritura completa | Permitido | Acceso total |
| **OPERATOR** | Solo consulta operativa | Emisión y control en puerta | Sin acceso a bitácora maestra |
| **AUDITOR** | Solo lectura de inventario | Solo consulta | Inspección y verificación criptográfica |

## Ejecución Rápida

```bash
pip install -r requirements.txt
pytest -v
uvicorn app.main:app --reload --port 8000
```

Despliegue mediante contenedor Docker:

```bash
docker build -t aegis-access-erp .
docker run -d -p 8000:8000 --name aegis-erp aegis-access-erp
```

Desarrollado por **Wilson René Chura Quispe** (`@wiss02`) — Ingeniería de Sistemas. bitácora de auditoría inmutable SHA-256 en Python y FastAPI
