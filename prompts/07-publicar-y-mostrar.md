# Publicar y mostrar

Que tu proyecto funcione sin tu PC y se vea profesional.

[← Volver al índice](../README.md)

| Bloque | Qué hace | Nivel |
|---|---|---|
| [D1 · Túnel para tu n8n](#d1-túnel-para-tu-n8n) | Que tu n8n local reciba webhooks y Telegram | ⭐⭐ |
| [D2 · Agente Python en Render](#d2-agente-python-en-render) | Tu agente en la nube con plan gratis | ⭐⭐⭐ |
| [D3 · Interfaz en 10 minutos](#d3-interfaz-en-10-minutos) | Una ventanita de chat para mostrar tu agente | ⭐⭐ |
| [D4 · README y video de portafolio](#d4-readme-y-video-de-portafolio) | Mostrar tu proyecto a un cliente o empleo | ⭐ |

---

## D1 Túnel para tu n8n

**Sirve para:** Que tu n8n local reciba webhooks y Telegram · Nivel ⭐⭐

```text
Quiero exponer mi n8n local (puerto 5678) a internet con Cloudflare Tunnel en
[Windows / Mac], gratis. Paso a paso: instalar cloudflared, túnel rápido para
probar, y qué variable de n8n (WEBHOOK_URL) cambiar para que los webhooks usen la
URL pública. Riesgos y cómo protegerlo (candados de bloque N6).
```

✅ **Salió bien si:** Un curl desde fuera llega a tu webhook.  
⚠️ **Si falla:** La URL rápida cambia cada vez: para algo fijo necesitas un dominio.

---

## D2 Agente Python en Render

**Sirve para:** Tu agente en la nube con plan gratis · Nivel ⭐⭐⭐

```text
Quiero publicar mi agente Python en Render (plan gratis). Conviértelo en una
API mínima con FastAPI (POST /preguntar). Dame requirements.txt, el start command,
cómo subir las claves como Environment Variables (nunca en GitHub) y cómo
probarlo con curl. Dime qué pasa cuando el servicio se duerme.
```

✅ **Salió bien si:** curl a tu URL de Render responde.  
⚠️ **Si falla:** Primera respuesta lenta: se estaba despertando (normal en el plan gratis).

---

## D3 Interfaz en 10 minutos

**Sirve para:** Una ventanita de chat para mostrar tu agente · Nivel ⭐⭐

```text
Hazme una interfaz de chat para mi agente con [Gradio / Streamlit] que corra en
mi PC: caja de texto, historial, y un panel que muestre la herramienta usada.
Que lea las claves del .env. Comando para abrirla en el navegador.
```

✅ **Salió bien si:** Se abre en el navegador y conversa con tu agente.  
⚠️ **Si falla:** No compartas el enlace público si tu agente tiene herramientas que actúan.

---

## D4 README y video de portafolio

**Sirve para:** Mostrar tu proyecto a un cliente o empleo · Nivel ⭐

```text
Escríbeme el README de mi proyecto [NOMBRE] para GitHub: problema que
resuelve, demo (gif o video), cómo funciona (mi mapa A0.2), tecnologías,
cómo instalarlo, cómo probarlo, límites conocidos. Y un guion de video de 60 s:
problema (10 s), demo (35 s), cómo está hecho (10 s), cierre (5 s).
```

✅ **Salió bien si:** Alguien que no te conoce entiende tu proyecto en 1 minuto.  
⚠️ **Si falla:** Muy largo: «máximo 40 líneas».
