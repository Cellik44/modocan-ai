# MODO CAN AI TEAM — Guía de Instalación

## Variables de entorno (configurar en n8n Settings → Variables)

| Variable | Valor |
|----------|-------|
| `ANTHROPIC_API_KEY` | Tu nueva API key (rotar en console.anthropic.com) |
| `BRAVE_API_KEY` | BSAyqsx83PQh6eRAnyT4SEe6UHDj9G9 |
| `N8N_WEBHOOK_CONTENIDO` | URL del webhook de agente-contenido |
| `N8N_WEBHOOK_DISENO` | URL del webhook de agente-diseno |
| `N8N_WEBHOOK_EMAIL` | URL del webhook de agente-email |
| `N8N_WEBHOOK_PROSPECTOR` | URL del webhook de agente-prospector |
| `N8N_WEBHOOK_ESTUDIO` | URL del webhook de agente-estudio |
| `N8N_WEBHOOK_VIDEO` | URL del webhook de agente-video |
| `N8N_WEBHOOK_EMPLEOS` | URL del webhook de agente-empleos |

## Orden de instalación

1. Importar cada JSON en n8n (en orden numérico: 01, 02, 03...)
2. Activar cada workflow de agente → copiar su webhook URL
3. Pegar las URLs en las variables de entorno
4. Importar y activar el Orquestador (00_orchestrator.json) al final
5. Conectar Gmail OAuth2 en el agente de email

## Cómo usar desde Telegram

Escríbele al bot:
- `"haz un post sobre puts y calls"` → Agente Contenido
- `"necesito diseño para un Reel de seguros de vida"` → Agente Diseño
- `"explícame qué es un mutual fund"` → Agente Estudio
- `"haz un script de Reel sobre por qué necesitas seguro de vida"` → Agente Video
- `"busca vacantes en Edward Jones"` → Agente Empleos
- `"busca realtors en Marietta"` → Agente Prospector

## Archivos del proyecto

```
modocan-ai/
├── agents/
│   ├── 00_orchestrator.json   ← Router principal (importar último)
│   ├── 01_contenido.json      ← Posts de Instagram
│   ├── 02_diseno.json         ← Guías visuales Canva/CapCut
│   ├── 03_estudio.json        ← Serie 6 / Licencia 214
│   ├── 04_video.json          ← Scripts de Reels
│   └── 05_empleos.json        ← Búsqueda de empleo + cover letters
├── scripts/
│   └── (scripts Python)
└── docs/
    └── SETUP.md               ← Este archivo
```
