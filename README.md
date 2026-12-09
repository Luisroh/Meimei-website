# 🌸 Meimei Estética

> **Bienestar y sanación a través del masaje profesional y la peluquería.**
> Un espacio donde el cuidado del cuerpo y el alma se encuentran.

[![Visitar la web](https://img.shields.io/badge/🌐_Visitar_la_web-meimei--website.onrender.com-D4708A?style=for-the-badge)](https://meimei-website.onrender.com)
[![Django](https://img.shields.io/badge/Django-5.2-092E20?style=for-the-badge&logo=django)](https://www.djangoproject.com/)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python)](https://www.python.org/)
[![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?style=for-the-badge&logo=render)](https://render.com/)
[![Cloudflare R2](https://img.shields.io/badge/Storage-Cloudflare_R2-F38020?style=for-the-badge&logo=cloudflare)](https://www.cloudflare.com/developer-platform/r2/)

---

## 🌿 Sobre Meimei

**Meimei Estética** es un salón de belleza y masajes en Barcelona, donde cada sesión es un viaje de conexión, energía y renovación. El fuerte del salón son los **masajes profesionales** — nada de terapias de dudosa reputación, solo sanación real — junto con un servicio de **peluquería** que cuida la imagen tanto como el bienestar.

El alma del negocio es **Paola**, una profesional carismática, empática y profundamente comprometida con transmitir buenas energías a cada cliente. Para ella, el masaje no es un lujo: es una **herramienta de sanación** y un medio para reconectar cuerpo y mente.

La web nace de la voluntad de trasladar esa filosofía a lo digital: un espacio visualmente **blanco y rosa**, con toques de negro y vegetación, que refleje la calma y la energía del salón físico.

> *"Cuidar de ti es el primer paso para cuidar del mundo. En Meimei, sanamos con amor y buenas energías."*

---

## 🌐 Visita la web

👉 **[https://meimei-website.onrender.com](https://meimei-website.onrender.com)**

Te invitamos a descubrir los servicios, conocer la historia del salón, ver la galería de trabajos y ponerte en contacto para reservar tu cita.

> ⏳ **Nota:** La web está desplegada en el plan gratuito de Render, por lo que puede tardar unos segundos en despertar tras un periodo de inactividad. **UptimeRobot** se encarga de mantenerla viva con pings periódicos.

---

## ✨ Funcionalidades

- 🏠 **Home** con presentación, filosofía y servicios destacados
- 👩‍🦳 **Quiénes somos** — historia, origen del nombre y motivación
- 💆 **Servicios de masaje** — catálogo dinámico desde la base de datos
- ✂️ **Servicios de peluquería** — catálogo dinámico desde la base de datos
- 🖼️ **Galería** — imágenes gestionadas desde el admin, almacenadas en Cloudflare R2
- 📬 **Contacto** — formulario funcional con envío de email y panel de gestión de mensajes
- 🎨 **Diseño responsive** — móvil, tablet y escritorio con la paleta del salón

---

## 🛠️ Stack tecnológico

| Capa | Tecnología |
|---|---|
| **Backend** | Django 5.2 (full-stack, sin API separada) |
| **Base de datos** | PostgreSQL (Neon, plan gratuito permanente) |
| **Almacenamiento de media** | Cloudflare R2 (10 GB gratis, sin cargo por salida) |
| **Estáticos** | WhiteNoise + `CompressedManifestStaticFilesStorage` |
| **Servidor WSGI** | Gunicorn |
| **Deploy** | Render (plan Free) |
| **Anti-sleep** | UptimeRobot (ping cada 10 min) |
| **Email** | Gmail SMTP |

---

## 🚀 Desarrollo local

### Requisitos previos

- Python 3.11+
- Git
- Cuenta en Neon (PostgreSQL) y Cloudflare R2 (opcional para desarrollo, necesario para probar subidas)

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/Luisroh/Meimei-website.git
cd Meimei_website

# 2. Crear y activar el entorno virtual
python -m venv .venv
# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
# Linux/macOS
source .venv/bin/activate

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Configurar variables de entorno
# Crea un archivo .env en la raíz con las variables del apartado "Variables de entorno"

# 5. Aplicar migraciones
python manage.py migrate

# 6. Crear superusuario
python manage.py createsuperuser

# 7. Recolectar estáticos
python manage.py collectstatic --no-input

# 8. Arrancar el servidor
python manage.py runserver
```

La web estará disponible en `http://127.0.0.1:8000/` y el admin en `http://127.0.0.1:8000/admin/`.

### Variables de entorno (`.env`)

```bash
# Seguridad
SECRET_KEY='...'
DEBUG='True'
ALLOWED_HOSTS='.onrender.com,localhost,127.0.0.1'

# Base de datos (Neon)
DATABASE_URL='postgresql://usuario:password@ep-xxx-pooler.eu-west-2.aws.neon.tech/neondb?sslmode=require'

# Cloudflare R2
R2_ACCESS_KEY_ID='...'
R2_SECRET_ACCESS_KEY='...'
R2_BUCKET_NAME='meimei-media'
R2_ENDPOINT_URL='https://<account-id>.r2.cloudflarestorage.com'
R2_PUBLIC_DOMAIN='pub-xxxxx.r2.dev'

# Email
CONTACT_EMAIL='mei.info.contacto@gmail.com'
DEFAULT_FROM_EMAIL='Meimei Estética <mei.info.contacto@gmail.com>'
EMAIL_HOST='smtp.gmail.com'
EMAIL_HOST_USER='mei.info.contacto@gmail.com'
EMAIL_HOST_PASSWORD='...'
EMAIL_PORT='587'
EMAIL_USE_TLS='True'
```

> 🔒 El archivo `.env` **nunca** se sube al repositorio (está en `.gitignore`).

---

## 📦 Despliegue en Render

El proyecto está preparado para desplegarse en Render con el plan gratuito. La configuración clave:

- **Build Command**: `./build.sh`
- **Start Command**: `gunicorn config.wsgi:application --bind 0.0.0.0:$PORT`
- **Python Version**: `3.11.4` (vía variable de entorno `PYTHON_VERSION`)
- **Variables de entorno**: las mismas que en `.env`, con `DEBUG=False`

### `build.sh`

```bash
#!/usr/bin/env bash
set -o errexit

pip install -r requirements.txt
python manage.py collectstatic --no-input --clear
python manage.py migrate
```

> ⚠️ **Importante**: no uses `--no-post-process` en `collectstatic`, o los archivos con hash no se generarán y WhiteNoise devolverá 404 en producción.

---

## 📁 Estructura del proyecto

```
Meimei_website/
├── config/                  # Proyecto Django
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── frontend/                # App principal
│   ├── migrations/
│   ├── static/              # CSS, JS, imágenes del código
│   ├── templates/frontend/  # Plantillas
│   │   ├── includes/
│   │   │   ├── header.html
│   │   │   └── footer.html
│   │   ├── base.html
│   │   ├── home.html
│   │   ├── quienes_somos.html
│   │   ├── masajes.html
│   │   ├── peluqueria.html
│   │   ├── galeria.html
│   │   ├── contacto.html
│   │   └── panel_mensajes.html
│   ├── admin.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── build.sh
├── manage.py
├── requirements.txt
└── README.md
```

---

## 🤝 Contribuciones

Este es un proyecto personal para el negocio familiar. Si detectas un bug o tienes una sugerencia, abre un *issue* o envía un *pull request*. Toda ayuda es bienvenida. 💖

---

## 📄 Licencia

Proyecto privado. Todos los derechos reservados © Meimei Estética.

---

<p align="center">
  Hecho con <span style="color:#D4708A">♥</span> y buenas energías para Paola y Meimei.
</p>
