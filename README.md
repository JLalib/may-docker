# 🚗 May - Gestor de Vehículos Autohospedado

[![GitHub](https://img.shields.io/badge/GitHub-dannymcc%2Fmay-blue?logo=github)](https://github.com/dannymcc/may)
[![Docker](https://img.shields.io/badge/Docker-ghcr.io%2Fdannymcc%2Fmay-blue?logo=docker)](https://github.com/dannymcc/may/pkgs/container/may)
[![License](https://img.shields.io/badge/License-MIT-green)](https://github.com/dannymcc/may/blob/main/LICENSE)

## 📋 Descripción general

**May** es un gestor de vehículos autohospedable minimalista que proporciona un dashboard limpio para rastrear combustible, gastos, mantenimiento y recordatorios de todos tus vehículos. Diseñado para quien quiere control total de datos de su flotilla sin confiar en aplicaciones SaaS. Nombrado en honor a James May (Top Gear), completando el trío con Clarkson (otro proyecto) y Hammond (imaginario).

Construido con **Flask + SQLite + HTMX + Tailwind CSS**, ofrece toda la funcionalidad que necesita un dueño de flota: tracking de combustible con cálculo automático de consumo, seguimiento de gastos categorizados, mantenimiento programado, recordatorios multi-canal, documentos adjuntos, analytics gráficos, API REST y acceso multi-usuario.

## ✨ Características principales

- 🚗 **Multi-vehículo** — Soporte para cars, vans, motos, scooters y tipos custom con historial independiente
- ⛽ **Log de combustible** — Registro de cada repostaje con cálculo automático MPG, L/100km y consumo promedio
- ⚡ **Modo entrada rápida** — Interface streamlined para logging ágil sin fricciones
- 💰 **Tracking de gastos** — Categorizado: mantenimiento, seguros, reparaciones, impuestos, consumibles, otros
- 🔄 **Gastos recurrentes** — Seguros anuales, impuestos, suscripciones con auto-recurrencia y reminders
- 📅 **Mantenimiento programado** — Calendarios por mileage o fecha con tracking de pendientes
- 🔔 **Recordatorios multi-canal** — MOT, service, seguros, impuestos vía email, Pushover, ntfy, webhooks
- 📎 **Documentos adjuntos** — Recibos, seguros, registros centralizados por vehículo
- 📊 **Analytics gráficos** — Gráficos interactivos de consumo, gastos totales, tendencias de mileage
- 🌙 **Dark mode** — Interface clara/oscura seleccionable
- 📱 **PWA** — Instalable como app en móvil
- 👥 **Multi-usuario** — Acceso para familia/equipo con permisos granulares (admin/user)
- 🔌 **API REST** — Para integraciones custom y automatización
- 📄 **Reportes PDF** — Generación de informes descargables
- 🇬🇧 **Búsqueda UK DVLA** — Integración para matrículas británicas

## 📋 Requisitos del sistema

- ✅ Docker
- ✅ Docker Compose
- ✅ 256 MB – 1 GB RAM (muy ligero)
- ✅ 1–2 GB espacio en disco (depende de datos históricos y adjuntos)
- ✅ Puerto 5050 (configurable)
- ✅ SQLite incluido (no requiere PostgreSQL externo)
- ✅ Navegador moderno
- 🎯 **Ultra-ligero**: Perfecto para Raspberry Pi, NAS, VPS barato

## 🐳 Instalación

### Paso 1: Crear `docker-compose.yml`

```bash
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  may:
    image: ghcr.io/dannymcc/may:latest
    container_name: may-vehicle-tracker
    restart: unless-stopped
    ports:
      - "5050:5050"
    volumes:
      - may_data:/app/data
    environment:
      # Secret key para sesiones (genera uno fuerte)
      - SECRET_KEY=tu-secret-key-super-seguro-aqui
      # Contraseña admin (si no la pones, genera una random)
      - ADMIN_PASSWORD=CambiaAlAdmin123!
      # Base de datos (SQLite por defecto)
      - DATABASE_URL=sqlite:////app/data/may.db
      # Carpeta uploads
      - UPLOAD_FOLDER=/app/data/uploads

volumes:
  may_data:
EOF
```

### Paso 2: Generar SECRET_KEY fuerte

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
# Copia el resultado y reemplaza en docker-compose.yml
```

### Paso 3: Iniciar con Docker

```bash
docker compose up -d
# Espera 10-15 segundos
docker compose logs may-vehicle-tracker
# Si ADMIN_PASSWORD no está set, verás password random en logs
```

### Acceder

```
http://localhost:5050
```

**Primer login**
- **Username:** `admin`
- **Password:** La establecida en `ADMIN_PASSWORD` o la random generada (ver logs)

> ⚠️ **IMPORTANTE:** Cambiar password inmediatamente después de login

## ⚙️ Configuración

1. **SECRET_KEY** — Clave secreta para sesiones Flask (generar con `secrets.token_hex(32)`)
2. **ADMIN_PASSWORD** — Contraseña inicial del usuario admin (cambiar tras primer login)
3. **DATABASE_URL** — SQLite por defecto (`sqlite:////app/data/may.db`)
4. **UPLOAD_FOLDER** — Ruta para adjuntos (`/app/data/uploads`)
5. **Puerto** — Modifica `"5050:5050"` si necesitas otro puerto host
6. **Volumen persistente** — `may_data` almacena BD, uploads y configuración

## 🚀 Primeros pasos

1. **Login y cambiar contraseña**
   - Accede a `http://localhost:5050`
   - Username: `admin`, Password: (la configurada)
   - Inmediatamente: **Settings → Change Password**

2. **Personalizar May**
   - **Settings → Branding** — Personaliza nombre, logo, colores (opcional)
   - Save

3. **Agregar tu primer vehículo**
   - Dashboard → **"+ Add Vehicle"**
   - Tipo: Car / Van / Motorcycle / Scooter / Custom
   - Nombre: "Mi auto 1", "Moto Honda", etc.
   - Matrícula, marca, modelo, cilindrada
   - Save

4. **Registrar tu primer tanque de gasolina**
   - Dashboard → Vehículo → **"Log Fuel"**
   - Fecha, Mileage (km actuales), Litros/Galones, Precio pagado (opcional)
   - Save → May calcula automáticamente: MPG, L/100km, consumo promedio

5. **Registrar un gasto**
   - Dashboard → Vehículo → **"Add Expense"**
   - Categoría: Maintenance, Insurance, Repair, Tax, Registration, Consumables, Other
   - Monto, Descripción ("Service cambio aceite", "Seguro anual"), Fecha, Mileage (opcional)
   - Recurrencia (anual, mensual, etc.) si aplica
   - Save

6. **Configurar recordatorios**
   - Dashboard → Vehículo → **"Maintenance"**
   - Add Service Reminder: MOT, Service, Insurance, Tax, etc.
   - Fecha próxima, Frecuencia (anual, cada 6 meses, cada 10,000km, etc.)
   - Save → May enviará reminders por email/Pushover/ntfy/webhooks

7. **Ver analytics**
   - Dashboard → Vehículo → **"Analytics"**
   - Gráficos de consumo, gastos totales, mileage trend
   - Descarga reportes PDF

8. **Agregar más usuarios**
   - **Settings → Users → "Add User"**
   - Email, password, rol (admin/user)
   - Save → Pueden loguearse y ver todos los vehículos o solo asignados

## 💡 Casos de uso

- 👤 **Dueños de autos personales** — Track combustible, gastos, mantenimiento en un solo lugar
- 🚕 **Flotas pequeñas (taxis, delivery)** — Gestiona múltiples vehículos, conductores, costos operativos
- 🏢 **Empresas** — Control de flotilla, costos operacionales, mantenimiento preventivo
- 📋 **Compliance/Auditoría** — Documentación completa de gastos, mantenimiento, historial
- 🏍️ **Motociclistas** — Track consumo, gastos, servicios de tus motos

## 🔒 Acceso remoto seguro

### HTTPS con Caddy (producción)

```bash
# Caddyfile
vehicles.tudominio.com {
    reverse_proxy localhost:5050
}
```

Acceso: `https://vehicles.tudominio.com` con HTTPS automático de Caddy

## 🛠️ Gestión y mantenimiento

### Ver logs
```bash
docker compose logs -f may-vehicle-tracker
```

### Backup de datos
```bash
# Opción 1: Copia directa del contenedor
docker cp may-vehicle-tracker:/app/data ./may-backup-$(date +%Y%m%d)

# Opción 2: Backup del volumen (recomendado)
docker run --rm -v may_data:/data -v $(pwd):/backup alpine \
  tar czf /backup/may-$(date +%Y%m%d).tar.gz -C /data .
```

### Restore de backup
```bash
docker run --rm -v may_data:/data -v $(pwd):/backup alpine \
  tar xzf /backup/may-20260522.tar.gz -C /data
```

### Reiniciar
```bash
docker compose restart may-vehicle-tracker
```

### Actualizar a versión más reciente
```bash
docker compose pull
docker compose up -d
```

### Monitorear consumo
```bash
docker stats may-vehicle-tracker
```

## 📝 Licencia

MIT License — Ver [LICENSE](https://github.com/dannymcc/may/blob/main/LICENSE) en el repositorio oficial.

---

> 📖 **Post original:** [May - Gestor de vehículos autohospedado en Docker](https://genbyte.blogspot.com/2026/07/may-gestor-de-vehiculos-autohospedado.html)  
> 🐙 **Repo oficial:** [dannymcc/may](https://github.com/dannymcc/may)  
> 🐳 **Imagen Docker:** `ghcr.io/dannymcc/may:latest`