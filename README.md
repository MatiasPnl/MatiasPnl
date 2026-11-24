## Hola, soy Matias 👋

Analista de datos y desarrollador en Argentina. Trabajo en el área comercial de una distribuidora de bebidas, donde armo herramientas internas, automatizaciones y reportes para la fuerza de ventas. En paralelo desarrollo productos web propios como freelance: SaaS, ecommerce, sistemas de turnos y webs para profesionales.

🌐 **[matiaspun.com](https://matiaspun.com)**

**Stack:** Python · Flask · Playwright · Node.js / Express · Next.js · React · Vite · Tailwind · React Native (Expo / EAS) · SQLite · MySQL · PostgreSQL · Supabase · Vercel · Upstash Redis · VPS Ubuntu · Mercado Pago

---

### Proyectos

> El código de estos proyectos es privado (son productos comerciales o herramientas internas). Si querés ver una demo, escribime.

#### Productos freelance

**🦺 Hise: SaaS de Higiene y Seguridad laboral** · [herramientahise.tech](https://herramientahise.tech)<br>
Plataforma para profesionales de HyS en Argentina: gestionan empresas y establecimientos, y generan documentos técnicos oficiales (RGRL, RAR, Evaluación de Riesgos, Investigación de Enfermedades Profesionales) con firma digital y exportación a PDF, basados en los catálogos reales de la SRT. Membresía con 3 planes, cobro por Mercado Pago o transferencia con comprobante, panel admin y landing con precios. En desarrollo: protocolos de medición (iluminación y ruido), capacitaciones generadas con IA y app móvil nativa con modo offline y dictado por voz.<br>
`Node.js` `Express` `SQLite` `JWT` `React` `Vite` `Puppeteer` `Expo`

**🎾 Sistema de gestión para clubes de pádel**<br>
Template white-label para clubes: reserva de turnos por cancha con pago online (Mercado Pago, transferencia o efectivo), tienda de paletas e indumentaria, carta del bar, chat y panel admin. Incluye app móvil con área interna para el administrador.<br>
`Next.js` `PostgreSQL` `Vercel` `Expo` `Mercado Pago`

**⚖️ Webs para estudios jurídicos**<br>
Plantilla de web para abogados con turnero integrado, captación de leads y chat en vivo con panel de atención. Cada estudio tiene su propia base y se ofrece en paquetes con montaje, dominio, hosting y mantenimiento incluidos.<br>
`React` `Supabase` `Vercel`

**🛍️ Ecommerce: base reutilizable para tiendas online**<br>
Tienda completa con carrito, cuentas de clientes, variantes con stock, cupones, chat de ayuda y pagos por transferencia y Mercado Pago. El dueño gestiona todo desde un panel admin propio. Las imágenes se sirven a través de un proxy con caché y redimensionado. Pensada como base para adaptar a distintos clientes.<br>
`Express` `MySQL` `EJS` `React` `Vite` `Tailwind`

#### Herramientas internas (distribuidora)

**💰 Buscador de precios + app para la fuerza de ventas**<br>
Sistema que calcula el precio final de cada artículo por cliente combinando acciones comerciales, escalas, topes, combos, descuentos negociados y percepciones impositivas. Un servidor local sincroniza los datos desde el ERP con Playwright y los publica en la nube. Los vendedores consultan desde una web en Vercel o desde una app Android offline que se actualiza sola y recibe notificaciones push, con módulos de clientes, combos, vencimientos, tareas de campo y KPIs de venta contra objetivo. El panel admin suma altas/bajas de clientes, editor de pedidos y monitoreo de dispositivos en mapa.<br>
`Python` `Flask` `Playwright` `Upstash Redis` `Vercel` `React Native / Expo` `SQLite`

**📦 Gestión de pedidos Supervisión → Gerencia → Logística**<br>
Web con login por sector: los supervisores cargan pedidos con las promociones vigentes, gerencia las aprueba y administra promociones con vigencia, y logística actualiza los estados de entrega.<br>
`Vercel` `SQLite`

**📊 Reportes y tableros comerciales**<br>
Webs que reemplazan planillas armadas a mano: avance de focos del mes por promotor y mesa de supervisión a partir de los exports de ventas, y filtro/exportación de tareas de campo cruzado con la cartera de clientes. También armo un reporte antifraude que detecta cuentas compartidas entre puntos de venta.<br>
`Vercel` `Python` `Excel`

**📸 Auditoría de campo con IA**<br>
Analiza las fotos que sacan los vendedores en los puntos de venta y verifica con modelos de visión si se cumplieron las tareas. Tiene una app de escritorio y un dashboard web.<br>
`Python` `Tkinter` `Ollama` `Gemini` `Vercel`
