# Creador de Prompts — Despliegue en Vercel

Guía paso a paso para tener tu Creador de Prompts online, accesible desde cualquier dispositivo, 100% funcional.

---

## Qué vas a obtener

- Una URL pública tipo `https://tu-creador-de-prompts.vercel.app`
- IA real conectada (modelo Claude Haiku 4.5)
- Tu biblioteca de 258 prompts embebida
- Costo aproximado: ~$0.001 USD por prompt generado (prácticamente gratis para uso personal)

---

## Qué contiene este paquete

```
deploy/
├── index.html         ← La app (frontend completo con la biblioteca embebida)
├── api/
│   └── generate.js    ← Función serverless que habla con la API de Anthropic
├── vercel.json        ← Configuración de Vercel
├── package.json       ← Metadatos del proyecto
└── README.md          ← Este archivo
```

---

## Paso 1 — Conseguir una API key de Anthropic

1. Entra a **https://console.anthropic.com/**
2. Crea cuenta (o inicia sesión)
3. En el menú izquierdo ve a **API Keys** → **Create Key**
4. Dale un nombre (p.ej. `creador-prompts`) y **copia la key completa** (empieza con `sk-ant-...`)
5. En **Billing** → añade un método de pago y carga **$5 USD de crédito** (suficiente para miles de prompts)

> ⚠️ Guarda la key en un lugar seguro. **No la compartas ni la subas a GitHub** — la usarás sólo como variable de entorno en Vercel.

---

## Paso 2 — Crear cuenta en Vercel

1. Entra a **https://vercel.com/signup**
2. Regístrate (lo más fácil: usa tu cuenta de GitHub, Google o email)
3. Elige el plan **Hobby** (gratis — suficiente para este proyecto)

---

## Paso 3 — Desplegar (elige UNA de las dos opciones)

### Opción A — Drag & drop (la más simple, sin GitHub)

1. Descarga la carpeta `deploy/` completa desde este proyecto
2. En Vercel, haz click en **"Add New…"** → **"Project"**
3. En la parte inferior verás **"Deploy a folder"** o **"Import Third-Party Git Repository"** → elige **"Deploy without Git"** / arrastra la carpeta `deploy/`
4. Vercel la subirá y detectará automáticamente el proyecto

> Si tu versión de Vercel no permite drag & drop, usa la Opción B.

### Opción B — Con GitHub (recomendada si quieres actualizar fácil)

1. Crea un repo nuevo en GitHub (p.ej. `creador-de-prompts`, puede ser privado)
2. Sube el contenido de la carpeta `deploy/` al repo. Si nunca has usado git, puedes:
   - Crear el repo en github.com
   - Usar el botón **"uploading an existing file"** para arrastrar los archivos
3. En Vercel: **"Add New…"** → **"Project"** → **"Import Git Repository"**
4. Selecciona tu repo → **Import**

---

## Paso 4 — Configurar la API key en Vercel (CRÍTICO)

Antes de hacer click en "Deploy":

1. En la pantalla de configuración del proyecto, busca la sección **"Environment Variables"**
2. Añade una variable:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** pega aquí tu API key (`sk-ant-...`)
3. Asegúrate de que esté marcada para **Production, Preview y Development**
4. Haz click en **Deploy**

> Si olvidaste este paso y ya desplegaste: entra a **Settings → Environment Variables** del proyecto, añade la variable y luego en **Deployments** haz **Redeploy**.

---

## Paso 5 — ¡Listo!

Vercel tardará ~30 segundos en desplegar. Al terminar te dará una URL como:

```
https://creador-de-prompts-abc123.vercel.app
```

Ábrela desde tu móvil, PC, lo que sea. La app está online.

---

## Personalización opcional

### Dominio propio
En Vercel: **Settings → Domains** → añade un dominio que tengas (ej. `prompts.tusitio.com`). Vercel te guía con los registros DNS.

### Cambiar el modelo
En `api/generate.js`, línea con `model: 'claude-haiku-4-5'`. Opciones:
- `claude-haiku-4-5` → rápido y barato (recomendado)
- `claude-sonnet-4-5` → más potente, ~5x más caro
- `claude-opus-4` → máxima calidad, más caro aún

### Proteger con contraseña
Vercel Hobby permite proteger el proyecto completo con autenticación: **Settings → Deployment Protection**.

---

## Troubleshooting

**"ANTHROPIC_API_KEY no configurada"** → Olvidaste el Paso 4. Añade la variable y haz Redeploy.

**Error 401 / 403 de Anthropic** → La key es inválida o no tiene crédito. Revisa en console.anthropic.com.

**La IA tarda demasiado / timeout** → Sube `maxDuration` en `vercel.json` (máx 60 en plan Hobby).

**Quiero ver los logs** → Vercel Dashboard → tu proyecto → **Logs**.

---

## Costos reales

- **Vercel Hobby:** gratis (hasta 100GB de tráfico/mes — muchísimo para este caso)
- **Anthropic API:** pago por uso
  - Haiku 4.5: ~$0.001 por prompt generado
  - $5 USD de crédito = ~5,000 prompts
  - Si nadie lo usa, no pagas nada

---

Cualquier duda del despliegue, pregúntame.
