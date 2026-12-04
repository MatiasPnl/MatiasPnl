# Hola, soy Matias 👋

Analista de datos y desarrollador en Argentina. Trabajo en el área comercial de una distribuidora de bebidas, donde armo herramientas internas, automatizaciones y reportes para la fuerza de ventas. En paralelo desarrollo productos web propios como freelance: SaaS, ecommerce, sistemas de gestión, CRMs, turneros y webs para profesionales.

🌐 [matiaspun.com](https://matiaspun.com)

**Stack:** Python · Flask · Playwright · Node.js / Express · Next.js · React · Vite · Tailwind · React Native (Expo / EAS) · SQLite · MySQL · PostgreSQL · Neon · Supabase · Vercel · Upstash Redis · Resend · VPS Ubuntu (Hostinger) · Mercado Pago

---

## Proyectos

> El código de estos proyectos es privado (son productos comerciales o herramientas internas). Si querés ver una demo, escribime.

### Productos freelance

#### 🦺 Hise: SaaS de Higiene y Seguridad laboral · [herramientahise.tech](https://herramientahise.tech)
Plataforma para profesionales de HyS en Argentina: gestionan empresas y establecimientos, y generan documentos técnicos oficiales (RGRL, RAR, Evaluación de Riesgos, Investigación de Enfermedades Profesionales) con firma digital y exportación a PDF, basados en los catálogos reales de la SRT. Membresía con 3 planes, cobro por Mercado Pago o transferencia con comprobante, panel admin y landing con precios. En desarrollo: protocolos de medición (iluminación y ruido), capacitaciones generadas con IA y app móvil nativa con modo offline y dictado por voz.

`Node.js` `Express` `SQLite` `JWT` `React` `Vite` `Puppeteer` `Expo`

#### 🏥 Sistema de gestión para internación domiciliaria · *nuevo*
Sistema a medida para una empresa que intermedia entre pacientes y obras sociales. Panel web de administración para órdenes de prestatarias, visitas, alarmas, cobros y pagos, y comodatos de equipamiento, con importación de datos desde el sistema anterior. Suma una app Android para los profesionales, con base local cifrada, que marcan cada visita en el domicilio. Se comercializa como abono mensual.

`Next.js` `PostgreSQL` `Neon` `Vercel` `Expo` `EAS` `Resend`

#### 📇 CRM para agencia de viajes · *nuevo*
CRM de uso interno para una sucursal de una agencia de viajes: login de administración, gestión de clientes y operaciones a partir de la base que antes vivía en Google Sheets (migrada a PostgreSQL), y alta de usuarios para el resto del personal. Beta en Vercel, con migración planificada a VPS propio.

`Vercel` `Neon` `PostgreSQL` `Google Sheets`

#### 🎾 Sistema de gestión para clubes de pádel
Template white-label para clubes: reserva de turnos por cancha con pago online (Mercado Pago, transferencia o efectivo), tienda de paletas e indumentaria, carta del bar, chat y panel admin. Incluye app móvil con área interna para el administrador.

`Next.js` `PostgreSQL` `Vercel` `Expo` `Mercado Pago`

#### ⚖️ Webs para estudios jurídicos
Plantilla de web para abogados con turnero integrado, captación de leads y chat en vivo con panel de atención. Cada estudio tiene su propia base y se ofrece en paquetes con montaje, dominio, hosting y mantenimiento incluidos.

`React` `Supabase` `Vercel`

#### 🛍️ Ecommerce: base reutilizable para tiendas online
Tienda completa con carrito, cuentas de clientes, variantes con stock, cupones, chat de ayuda y pagos por transferencia con comprobante y Mercado Pago. El dueño gestiona todo desde un panel admin propio y recibe avisos por correo de cada compra. Las imágenes se sirven a través de un proxy con caché y redimensionado. Ya está en producción para un cliente, desplegada en VPS con dominio propio.

`Express` `MySQL` `EJS` `React` `Vite` `Tailwind` `Resend` `VPS Ubuntu`

---

### Herramientas internas (distribuidora)

#### 💰 Buscador de precios + app para la fuerza de ventas
Sistema que calcula el precio final de cada artículo por cliente combinando acciones comerciales, escalas, topes, combos, descuentos negociados y percepciones impositivas. Un servidor local sincroniza los datos desde el ERP con Playwright y los publica en la nube. Los vendedores consultan desde una web en Vercel o desde una app Android offline que se actualiza sola y recibe notificaciones push, con módulos de precios y simulador de descuento, clientes (con ruta en Google Maps y volumen por marca), combos, vencimientos, tareas de campo y KPIs de venta contra objetivo. El panel admin suma altas/bajas de clientes, editor de pedidos, monitoreo de dispositivos en mapa y métricas de uso de la app.

`Python` `Flask` `Playwright` `Upstash Redis` `Vercel` `React Native / Expo` `SQLite`

#### 📦 Gestión de pedidos Supervisión → Gerencia → Logística
Web con login por sector: los supervisores cargan pedidos con las promociones vigentes, gerencia las aprueba y administra promociones con vigencia, y logística actualiza los estados de entrega.

`Vercel` `SQLite`

#### 📝 Carga de excepciones por distribuidora · *nuevo*
Formulario web donde cada distribuidora carga sus excepciones comerciales, más un área admin con login que centraliza todas las cargas y exporta el Excel con el formato exacto del template oficial.

`Vercel` `Neon` `Excel`

#### 🏷️ Generador de etiquetas de precio · *nuevo*
Web para armar etiquetas de góndola (nombre y precio) en dos tamaños combinables en la misma hoja. Calcula cuántas etiquetas más entran y exporta a PDF listo para imprimir.

`Vercel` `PDF`

#### 📊 Reportes y tableros comerciales
Webs y automatizaciones que reemplazan planillas armadas a mano: avance de focos del mes por promotor y mesa de supervisión, tendencia de volumen por supervisor contra el mes anterior, consolidación del censo de puntos de venta con comparativa de share por período, y filtro/exportación de tareas de campo cruzado con la cartera de clientes. También armo un reporte antifraude que detecta cuentas compartidas entre puntos de venta.

`Vercel` `Python` `Excel`

#### 📸 Auditoría de campo con IA
Analiza las fotos que sacan los vendedores en los puntos de venta y verifica con modelos de visión si se cumplieron las tareas. Tiene una app de escritorio y un dashboard web.

`Python` `Tkinter` `Ollama` `Gemini` `Vercel`
