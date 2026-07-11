# EnergIA — Plataforma de Optimización Energética Automatizada

Repositorio base (solo estructura de carpetas) para el sistema de climatización e
iluminación inteligente por zonas, con mantenimiento predictivo.

## Estructura

- **sensores/** — Firmware y esquemas de los dispositivos de captura (presencia, accesos, CO2, temperatura/humedad).
- **actuadores/** — Firmware y control de dispositivos que ejecutan acciones (termostatos, ventanas, A/C, iluminación).
- **gateway-iot/** — Middleware de borde: protocolo MQTT y firmware de los gateways que enlazan sensores/actuadores con el backend.
- **backend/**
  - **api-rest/** — Servicios expuestos al frontend y a integraciones externas.
  - **motor-ia/** — Modelos de IA: predicción de ocupación, mantenimiento predictivo y motor de reglas de confort.
  - **base-datos/** — Esquemas, migraciones y series de tiempo.
  - **servicio-alertas/** — Generación y envío de alertas (mantenimiento, anomalías).
- **frontend/** — Dashboard administrativo, panel de monitoreo en tiempo real y app para mantenimiento.
- **infraestructura/** — Docker, CI/CD y configuración de red de los dispositivos IoT.
- **seguridad/** — Autenticación, cifrado de datos en tránsito/reposo y auditoría.
- **pruebas/** — Unitarias, integración y simulación de sensores (para desarrollo sin hardware físico).
- **documentacion/** — Arquitectura, manuales de usuario y reportes de mantenimiento generados por el sistema.
