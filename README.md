# Sistema de Reservas — Club Campestre Santa Lucía (Aprocalab)

**Aplicación web full-stack bilingüe (ES/EN) para la reserva y gestión de canchas deportivas en producción.**

🔗 **Ver en vivo:** [aprocalab.com](https://aprocalab.com)

![Vista previa del sistema de reservas en producción](docs/preview.png)

---

## Resumen

| | |
| --- | --- |
| **Cliente** | Club Campestre Santa Lucía / Aprocalab (Boquete, Chiriquí, Panamá) |
| **Rol** | Diseño y desarrollo integral (frontend, backend, datos y despliegue) |
| **Estado** | En producción |
| **Stack** | React · Vite · JavaScript · Supabase (PostgreSQL, Auth, Storage) · Cloudflare |

## El reto

El club necesitaba sustituir la gestión manual de reservas de canchas de tenis y canchas mixtas (8:00 a. m. – 6:00 p. m., todos los días) por una plataforma accesible desde cualquier dispositivo, que manejará simultáneamente pagos por transferencia bancaria, membresías VIP y tres perfiles de usuario con reglas distintas, sin perder trazabilidad de cada reserva.

## Solución implementada

- **Cuentas y seguridad:** registro, inicio de sesión, recuperación y restablecimiento de contraseña, y perfil personal con Supabase Auth.
- **Reservas en tiempo real:** calendario de disponibilidad por cancha y franja horaria, con control de límites diarios según el rol del usuario.
- **Pagos verificables:** pagos por transferencia bancaria (cuenta a nombre de APROCALAB) con carga de comprobante en imagen o PDF y validación manual por un administrador antes de confirmar la reserva.
- **Membresía VIP:** planes mensuales ($40/mes) y semestrales ($240/6 meses) que habilitan confirmación automática e inmediata de reservas sin adjuntar comprobante en cada una.
- **Roles y permisos:**
  - *Administrador:* gestión completa de reservas y usuarios.
  - *Instructor:* sin límite diario de reservas.
  - *Miembro:* máximo de 4 reservas por día.
- **Panel administrativo:** aprobar, rechazar y cancelar reservas, activar membresías VIP, administrar usuarios y atender el formulario de contacto.
- **Internacionalización:** interfaz bilingüe español/inglés para miembros locales y visitantes extranjeros.

## Arquitectura

```mermaid
flowchart LR
    U[Miembro / Instructor] -->|HTTPS| R[Frontend React + Vite · ES/EN]
    A[Administrador] -->|Panel de gestión| R
    R -->|Auth, consultas y reglas| S[(Supabase PostgreSQL + RLS)]
    R -->|Comprobantes de pago| F[(Supabase Storage)]
    C[Cloudflare · DNS / SSL / CDN] --> R
```

## Decisiones técnicas

- **Supabase como backend unificado:** Auth, base de datos relacional y Storage en un solo servicio reducen la superficie de integración y facilitan el despliegue sin servidores propios.
- **Roles y límites en el servidor:** las reglas de reserva y los permisos se validan del lado del backend para que no dependan únicamente de la interfaz.
- **Flujo de pago auditable:** el comprobante queda almacenado y asociado a la reserva hasta que un administrador lo aprueba o rechaza.
- **Membresía como mejora de experiencia:** el plan VIP elimina la fricción de subir un comprobante por cada reserva, con confirmación instantánea.

## Resultado

Plataforma operativa en producción que centraliza la agenda de canchas, el control de pagos y la administración de miembros del club, con interfaz bilingüe y acceso desde móvil o escritorio.

> **Sobre el código fuente:** este proyecto pertenece al cliente, por lo que el repositorio público documenta el caso de estudio y no incluye el código de producción ni credenciales.

---

**Desarrollado por Deriz Gutiérrez** · [github.com/dero2383](https://github.com/dero2383) · [dero2383@gmail.com](mailto:dero2383@gmail.com)
