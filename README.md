<p align="center">
  <img src="banner.svg" alt="Andrés Gómez · Automatización e integraciones con n8n y TypeScript" width="100%">
</p>

<p align="center">
  <a href="https://andygomezdev.vercel.app"><img src="https://img.shields.io/badge/Portfolio-andygomezdev.vercel.app-0A0E17?style=for-the-badge&logo=astro&logoColor=22D3EE" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/andr%C3%A9s-p-g%C3%B3mez/"><img src="https://img.shields.io/badge/LinkedIn-Andrés_Gómez-0A0E17?style=for-the-badge&logo=linkedin&logoColor=22D3EE" alt="LinkedIn"></a>
  <a href="mailto:andygomez.dev@gmail.com"><img src="https://img.shields.io/badge/Email-andygomez.dev-0A0E17?style=for-the-badge&logo=gmail&logoColor=22D3EE" alt="Email"></a>
</p>

## Sobre mí

Automatizo procesos y construyo webs, también en 3D, para pequeños negocios y profesionales. Me gusta entender qué necesita un negocio antes de pensar en la tecnología.

Trabajo con **n8n** y **TypeScript**, un solo lenguaje de la web a la API. Desarrollo con ayuda de agentes de IA y reviso todo lo que generan antes de que llegue a producción. Ahora mismo estoy construyendo el panel de gestión de clientes de **JadixTech**, sobre su propia API.

## Cómo trabajo

| | Paso | Entrego |
|---|---|---|
| 1 | **Analizo el proceso:** qué se hace a mano, cuánto tiempo consume y dónde se pierden datos o clientes. | Mapa del proceso |
| 2 | **Diseño y construyo la automatización:** conecto las herramientas con n8n y APIs, con código TypeScript cuando el flujo lo necesita. | Flujo funcionando |
| 3 | **La dejo lista para funcionar sola:** alertas si algo falla, copias de seguridad y documentación clara. | Guía y alertas |

## Stack

Agrupado por lo que resuelvo con cada parte.

**Automatización**: conectar herramientas y que los procesos funcionen solos.

![n8n](https://img.shields.io/badge/n8n-0A0E17?style=flat-square&logo=n8n&logoColor=22D3EE)
![Webhooks](https://img.shields.io/badge/APIs_REST_y_webhooks-0A0E17?style=flat-square&logo=openapiinitiative&logoColor=22D3EE)
![Resend](https://img.shields.io/badge/Resend-0A0E17?style=flat-square&logo=resend&logoColor=22D3EE)

**Web y 3D**: páginas rápidas, con SEO real y JavaScript solo donde hace falta.

<a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=ts,astro,react,tailwind,threejs&theme=dark" alt="TypeScript, Astro, React, Tailwind CSS, Three.js"></a>

![React Three Fiber](https://img.shields.io/badge/React_Three_Fiber-0A0E17?style=flat-square&logo=threedotjs&logoColor=22D3EE)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-0A0E17?style=flat-square&logo=reacthookform&logoColor=22D3EE)
![Zod](https://img.shields.io/badge/Zod-0A0E17?style=flat-square&logo=zod&logoColor=22D3EE)
![Turnstile](https://img.shields.io/badge/Turnstile-0A0E17?style=flat-square&logo=cloudflare&logoColor=22D3EE)

**API y datos**: validar, guardar y avisar.

![Hono](https://img.shields.io/badge/Hono-0A0E17?style=flat-square&logo=hono&logoColor=22D3EE)
![Drizzle](https://img.shields.io/badge/Drizzle_ORM-0A0E17?style=flat-square&logo=drizzle&logoColor=22D3EE)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_(Neon)-0A0E17?style=flat-square&logo=postgresql&logoColor=22D3EE)
![OpenAPI](https://img.shields.io/badge/OpenAPI-0A0E17?style=flat-square&logo=openapiinitiative&logoColor=22D3EE)

**Cloudflare**: alojamiento, API y seguridad en el mismo sitio.

<a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=cloudflare,workers&theme=dark" alt="Cloudflare, Cloudflare Workers"></a>

![Hyperdrive](https://img.shields.io/badge/Hyperdrive-0A0E17?style=flat-square&logo=cloudflare&logoColor=22D3EE)
![Email Routing](https://img.shields.io/badge/Email_Routing-0A0E17?style=flat-square&logo=cloudflare&logoColor=22D3EE)

**Calidad y despliegue**: publicar con garantías.

<a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=vitest,githubactions,docker,pnpm,git&theme=dark" alt="Vitest, GitHub Actions, Docker, pnpm, Git"></a>

![Playwright](https://img.shields.io/badge/Playwright-0A0E17?style=flat-square&logoColor=22D3EE)
![ESLint](https://img.shields.io/badge/ESLint-0A0E17?style=flat-square&logo=eslint&logoColor=22D3EE)

**IA en el desarrollo**: agentes que aceleran, código que reviso yo.

![Claude Code](https://img.shields.io/badge/Claude_Code-0A0E17?style=flat-square&logo=claude&logoColor=22D3EE)
![MCP](https://img.shields.io/badge/MCP_·_Context7-0A0E17?style=flat-square&logo=modelcontextprotocol&logoColor=22D3EE)
![AGENTS.md](https://img.shields.io/badge/AGENTS.md-0A0E17?style=flat-square&logo=markdown&logoColor=22D3EE)

## Cómo encaja

```mermaid
flowchart LR
    V["Visitante"] --> W["Web Astro<br/>+ isla 3D (R3F)"]
    W -->|"formulario<br/>RHF + Zod + Turnstile"| A["API Hono<br/>Cloudflare Workers"]
    A -->|"Drizzle + Hyperdrive"| DB[("PostgreSQL<br/>Neon")]
    A -->|"aviso"| R["Resend"]
    A -.->|"webhook"| N["n8n<br/>automatizaciones"]
    N -.-> C["CRM, WhatsApp,<br/>emails, hojas"]
```

## Proyectos

### [JadixTech](https://jadixtech.com/): web en 3D y captación de clientes

- **Problema:** la agencia necesitaba una web que no pareciera una plantilla y una forma fiable de recibir solicitudes sin spam.
- **Qué hice:** landing con Astro y una escena 3D a medida (React Three Fiber), con versión sin animación en móviles lentos. API propia en Cloudflare Workers con Hono y Zod que filtra bots con Turnstile, guarda cada lead en PostgreSQL (Neon) con Drizzle y avisa por email con Resend.
- **Resultado:** en producción desde noviembre de 2026, con la web y la API en el dominio de la agencia.

![Astro](https://img.shields.io/badge/Astro-0A0E17?style=flat-square&logo=astro&logoColor=22D3EE)
![React Three Fiber](https://img.shields.io/badge/R3F-0A0E17?style=flat-square&logo=threedotjs&logoColor=22D3EE)
![Hono](https://img.shields.io/badge/Hono-0A0E17?style=flat-square&logo=hono&logoColor=22D3EE)
![Drizzle](https://img.shields.io/badge/Drizzle-0A0E17?style=flat-square&logo=drizzle&logoColor=22D3EE)
![Cloudflare Workers](https://img.shields.io/badge/Workers-0A0E17?style=flat-square&logo=cloudflare&logoColor=22D3EE)

### [DagaVision](https://dagavision.com/): landing en 3D

- **Problema:** una empresa de videovigilancia, energía solar y software necesitaba presentar sus tres servicios en una página y recibir los contactos por WhatsApp.
- **Qué hice:** secciones a pantalla completa y una escena 3D basada en su logo que cambia con el scroll. Cada botón abre WhatsApp con un mensaje ya escrito según el servicio.
- **Resultado:** publicada en su dominio; el cliente recibe cada contacto sabiendo ya qué servicio le interesa.

![Astro](https://img.shields.io/badge/Astro-0A0E17?style=flat-square&logo=astro&logoColor=22D3EE)
![Three.js](https://img.shields.io/badge/Three.js-0A0E17?style=flat-square&logo=threedotjs&logoColor=22D3EE)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0A0E17?style=flat-square&logo=tailwindcss&logoColor=22D3EE)
![Playwright](https://img.shields.io/badge/Playwright-0A0E17?style=flat-square&logoColor=22D3EE)

## Estudiando ahora

- [ ] Drizzle a fondo: esquemas, migraciones con Drizzle Kit y ramas de Neon para probarlas.
- [ ] Cloudflare Workers: Hyperdrive, entornos de Wrangler y `secrets.required`.
- [ ] Pruebas E2E con Playwright de los recorridos críticos (la página carga y el contacto funciona).
- [ ] n8n en un VPS con Docker, Cloudflare Tunnel y Access, con copias diarias a R2.
- [ ] Panel interno: React + Vite, TanStack Query y login con Better Auth.
- [ ] Shopify Storefront API (GraphQL) para tiendas headless con Astro.

## Actividad

<p align="center">
  <img width="70%" src="https://streak-stats.demolab.com/?user=Landryx-Gmz&background=0A0E17&border=1E293B&stroke=1E293B&ring=2563EB&fire=22D3EE&currStreakNum=F8FAFC&sideNums=F8FAFC&currStreakLabel=22D3EE&sideLabels=94A3B8&dates=64748B&locale=es" alt="Racha de contribuciones en GitHub">
</p>
