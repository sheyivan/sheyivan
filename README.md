# Hola, soy Ivan Cedeño 👋

**Desarrollador backend Python/Django** en Ecuador. Construyo y opero productos SaaS en producción, con foco en facturación electrónica, sistemas multiempresa y procesos de negocio reales.

- 🇪🇨 Ecuador · disponible para trabajo remoto y presencial
- 🧾 Más de 10 años de experiencia con ERP y reportes tributarios del SRI en la empresa de desarrollo de software **Sistemas Informáticos Genesis** (Portoviejo)
- 🚀 Actualmente: desarrollando y operando **Salomón**, un SaaS POS/ERP con clientes reales

---

## ⭐ Proyecto principal: Salomón

**SaaS POS/ERP con facturación electrónica SRI** para negocios ecuatorianos.
🌐 [salomon-ec.com](https://salomon-ec.com)

- **Facturación electrónica SRI**: emisión de comprobantes electrónicos integrada al flujo de venta.
- **Multiempresa**: arquitectura multi-tenant con `django-tenants`, **un schema de PostgreSQL por empresa** para aislar los datos de cada cliente.
- **En producción con clientes reales**.
- **Despliegue en Railway** con ambientes separados de **staging** y **producción**.
- **Pruebas automatizadas con pytest** (con cobertura) que corren en **GitHub Actions** sobre PostgreSQL en cada push; Railway espera a que pasen antes de desplegar en staging o producción.
- **Stack**: Python, Django/DRF, PostgreSQL, Redis, Celery, React, Docker, Cloudflare.

🔎 **Demo en vivo:** [ferreteria.staging.salomon-ec.com](https://ferreteria.staging.salomon-ec.com/)
> ⚠️ Es un **ambiente de pruebas (staging)**: los datos son de ejemplo, la facturación apunta al **ambiente de pruebas del SRI** y puede reiniciarse o cambiar sin aviso.
>
> 🔑 **Acceso de solo lectura**
>
> | | |
> |---|---|
> | Usuario | `demo` |
> | Contraseña | `DEMO123456` (en mayúsculas) |
>
> **Pasos para entrar:**
> 1. Abre [ferreteria.staging.salomon-ec.com](https://ferreteria.staging.salomon-ec.com/).
> 2. Ingresa el usuario y la contraseña de arriba y entra al sistema.
> 3. Recorre el panel principal, **Facturación** (ventas, punto de venta, notas de crédito, proformas, clientes), **Inventario** (productos, kardex, existencias), **Cartera** y **Reportes**.
>
> 👁️ El sistema tiene más opciones de las que verás en la demo: por seguridad, al usuario demo se le han restringido ciertas funciones (configuración de la empresa, firma electrónica, usuarios y permisos, y cualquier acción de crear, modificar o eliminar).

> 🔒 El código fuente es **privado** por tratarse de un producto comercial. Con gusto muestro la arquitectura y partes del código en una entrevista.

<p align="center">
  <img src="img/salomon-pos.png" alt="Salomón - punto de venta con facturación electrónica" width="49%">
  <img src="img/salomon-admin.png" alt="Salomón - panel de administración multiempresa" width="49%">
</p>
<p align="center"><sub>Punto de venta con facturación electrónica · Panel de administración multiempresa (planes, suscripciones, respaldos)</sub></p>

---

## 🛠️ Otros proyectos

### PCLAB Pool Manager
Sistema de **gestión de reservas** para un centro de eventos.
- Backend con **Django / Django REST Framework**.
- Integración con **WhatsApp** para la comunicación con clientes.
- Integración con **Google Calendar** para sincronizar las reservas.

<!-- Captura de Pool Manager: agrega img/pool-manager.png y quita esta línea y la de cierre
<p align="center"><img src="img/pool-manager.png" alt="PCLAB Pool Manager" width="70%"></p>
-->

### API de procesamiento de documentos con IA
API para **extracción y análisis automatizado de documentos** usando inteligencia artificial.
- **Django** como base de la API.
- Procesamiento asíncrono con **Celery** y **Redis**.
- Soporte para **varios proveedores de IA**, intercambiables según el caso de uso.

<!-- Captura de la API de documentos: agrega img/api-documentos.png y quita esta línea y la de cierre
<p align="center"><img src="img/api-documentos.png" alt="API de procesamiento de documentos con IA" width="70%"></p>
-->

---

## 💼 Experiencia

**Más de 10 años con SQL Anywhere / Sybase y PowerBuilder** en el desarrollo y mantenimiento del sistema ERP de **Sistemas Informáticos Genesis**:
- Desarrollo de módulos y mantenimiento de bases de datos SQL Anywhere/Sybase.
- **Reportes tributarios del SRI** (Servicio de Rentas Internas de Ecuador).
- Conocimiento profundo de los procesos contables, de inventario y facturación de empresas ecuatorianas.

---

## 🧰 Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST_Framework-A30000?style=flat&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat&logo=celery&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)

---

## 📫 Contacto

- LinkedIn: [ivan-cedeño](https://www.linkedin.com/in/ivan-cede%C3%B1o-78416077/)
- Email: ivancedenoutm@gmail.com
