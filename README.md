<p align="center"><img src="banner.png" width="100%" alt="Mega banco de recursos para agentes de IA"></p>

# 🎁 Mega banco de recursos para agentes de IA

![Prompts](https://img.shields.io/badge/prompts-69-4F46E5) ![Idioma](https://img.shields.io/badge/idioma-español-14B8A6) ![Licencia](https://img.shields.io/badge/licencia-CC%20BY%204.0-0E1428) ![Precio](https://img.shields.io/badge/precio-gratis-F59E0B)

**69 prompts listos para copiar** y construir agentes de verdad: n8n, MCP, Python (LangChain, LangGraph, CrewAI, Agent Framework), RAG, calidad, seguridad, publicar, voz y proyectos completos. Gratis y en español.

📄 **¿Prefieres el PDF?** [Descárgalo aquí](https://drive.google.com/file/d/1qttP1dpnPoajICYc5WDxMWcaWKd2t6dJ/view) (29 páginas).

## Cómo usarlo

1. **Lee el índice completo.** No construyas todavía.
2. **Marca cada bloque:** ✅ me sirve · ❌ no · ⏳ después.
3. **Elige una ruta** (R1 a R8) o pide la tuya con el bloque A0.1.
4. **Copia el prompt** en tu IA y cambia todo lo que está `[ENTRE CORCHETES]`. No lo uses tal cual.
5. **Une** con A1, **revisa** con A2 y, **si falla**, A3.

> **Reglas fijas.** Claves solo en `.env` o en las credenciales de n8n, nunca en el chat de una IA. `.gitignore` siempre con `.env` y `venv`. Modelo en Groq: `openai/gpt-oss-120b`. Sin clave: Ollama con `qwen2.5:7b`. Si un tutorial dice `pip install autogen`, es viejo: hoy es Agent Framework.

> **El contrato que une los bloques.** Todos usan el mismo servidor MCP `solicitudes` con `registrar_solicitud(tema, detalle)`. Si tu proyecto es otro, cambia **solo** ese nombre y sus campos, igual en todos. Variables del `.env`: `GROQ_API_KEY`, `MCP_URL`, `MCP_TOKEN`, `MODELO`.

## Secciones

| Sección | Bloques | De qué va |
|---|---|---|
| [Empezar bien](prompts/00-empezar-bien.md) | 5 | Antes de construir: ordena tu proyecto, tu carpeta y tus claves. Hazlos una sola vez. |
| [Agentes en n8n](prompts/01-agentes-en-n8n.md) | 10 | Todo sin código: tu n8n es el centro de operaciones del proyecto. |
| [MCP: tu n8n como enchufe universal](prompts/02-mcp.md) | 6 | Un solo servidor, muchas IAs. Lo que hagas aquí lo usan Claude, VS Code y tus agentes Python. |
| [Agentes en Python](prompts/03-agentes-en-python.md) | 15 | Lo mismo que en n8n, pero en código: más control, traza completa y lo que n8n no hace. |
| [Agentes con tus documentos (RAG)](prompts/04-agentes-con-tus-documentos.md) | 3 | RAG conectado a tus agentes: que respondan con TUS datos y citen la fuente. |
| [Calidad: medir y vigilar](prompts/05-calidad.md) | 6 | Lo que no se mide no mejora. Esto es lo que separa un juguete de un producto. |
| [Seguridad](prompts/06-seguridad.md) | 6 | Basado en el OWASP Top 10 para aplicaciones con LLM 2026: inyección de prompt (n.º 1), agencia excesiva (n.º 3) y consumo sin límite (n.º 6). |
| [Publicar y mostrar](prompts/07-publicar-y-mostrar.md) | 4 | Que tu proyecto funcione sin tu PC y se vea profesional. |
| [Voz](prompts/08-voz.md) | 3 | Para los que quieren más: que tu agente escuche y hable. |
| [Proyectos completos (recetas)](prompts/09-proyectos-completos.md) | 5 | Proyectos reales armados con bloques del banco. |
| [Prompts maestros](prompts/10-prompts-maestros.md) | 6 | Los que usas con cualquier bloque. |
| [Anexos](prompts/11-anexos.md) | 3 | Errores típicos, las 5 formas de orquestar y glosario |

## Rutas que ya sabemos que encajan

| Ruta | Bloques | Para quién |
|---|---|---|
| R1 · Solo n8n | N1 → N2 → N5 → N7 → Q1 | No quieres tocar Python |
| R2 · n8n en el móvil | N1 → N4 → N9 → N8 → S1 | Tu agente en Telegram, con memoria y horario |
| R3 · Enchufe universal | M1 → M2 → M3 o M4 → S3 | Usar tu n8n desde Claude o VS Code |
| R4 · Código simple | A0.3 → M1 → P1 → P2 → S1 | Primer agente en Python |
| R5 · Código con control | P1 → P3 → P4 → P5 → Q1 | Aprobación humana y memoria |
| R6 · Equipo | P6 o P8 → P9 → Q3 → S1 | Tu proyecto tiene varios roles |
| R7 · Con tus documentos | R1 → R3 → Q1 → S2 | Responder con tus datos y citar |
| R8 · Pro | Cualquier ruta + Q4 + D1/D2 + D4 | Publicado, medido y en tu portafolio |

¿Te sirvió? Dale una ⭐ al repo y compártelo con quien esté armando agentes.

## ¿Quieres aportar?

Si un prompt te falló o encontraste una mejor forma, abre un *issue* o lee [CONTRIBUTING.md](CONTRIBUTING.md).

## Honestidad

Bloques basados en sistemas construidos y probados (n8n 2.35.7; LangChain 1.x, CrewAI y Agent Framework 1.x contra servidores de prueba). Marcados «Aún no probado»: P10, P13, P15. No se probó cada prompt tal cual en una IA real. Versiones a diciembre de 2026: si algo cambió, usa el bloque A3.

---

Hecho por **Tomás Arancibia** · AI Engineer · Navidad 2026 🎄
Hecho con apoyo de IA y revisado por mí. Úsalo y compártelo gratis, citando la fuente. Licencia [CC BY 4.0](LICENSE).
