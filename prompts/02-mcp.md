# MCP: tu n8n como enchufe universal

Un solo servidor, muchas IAs. Lo que hagas aquí lo usan Claude, VS Code y tus agentes Python.

[← Volver al índice](../README.md)

| Bloque | Qué hace | Nivel |
|---|---|---|
| [M1 · Servidor MCP en n8n](#m1-servidor-mcp-en-n8n) | Que cualquier IA use tus flujos como herramientas | ⭐⭐ |
| [M2 · Más herramientas en el mismo servidor](#m2-más-herramientas-en-el-mismo-servidor) | Que tu servidor haga más que registrar | ⭐⭐ |
| [M3 · Conectar Claude Code](#m3-conectar-claude-code) | Usar tu n8n desde Claude Code | ⭐ |
| [M4 · Conectar VS Code / Copilot](#m4-conectar-vs-code--copilot) | Usar tu n8n desde el chat de VS Code | ⭐ |
| [M5 · Agente n8n que usa un MCP externo](#m5-agente-n8n-que-usa-un-mcp-externo) | Que TU agente use herramientas de otros | ⭐⭐ |
| [M6 · Servidor MCP en Python](#m6-servidor-mcp-en-python) | Crear tu propio servidor MCP con código | ⭐⭐⭐ |

---

## M1 Servidor MCP en n8n

**Sirve para:** Que cualquier IA use tus flujos como herramientas · Nivel ⭐⭐

```text
Contexto: n8n [VERSIÓN]. Tengo el sub-flujo publicado «[registrar_solicitud]»
(entrada [tema, detalle], salida «resultado») y la credencial Bearer Auth
«Token MCP solicitudes».
Quiero: flujo «Servidor MCP solicitudes» con MCP Server Trigger (ruta «solicitudes»,
Bearer con esa credencial) + Call n8n Workflow Tool al sub-flujo, nombre
registrar_solicitud, descripción «Registra una solicitud con tema y detalle. Úsala
solo si la persona pide algo concreto». Campos con $fromAI.
No debe: poner el token en el JSON.
Formato: JSON + pasos para publicar y copiar la Production URL.
Prueba: cómo ver en MCP Inspector la herramienta y el 403 sin token.
```

✅ **Salió bien si:** Inspector lista registrar_solicitud; con token malo da 403.  
⚠️ **Si falla:** 404 = sin publicar. Usa la Production URL, no la de test.

---

## M2 Más herramientas en el mismo servidor

**Sirve para:** Que tu servidor haga más que registrar · Nivel ⭐⭐

```text
Mi servidor MCP de n8n ya tiene registrar_solicitud. Agrega 2 herramientas:
1. listar_solicitudes: lee la tabla [TABLA] y devuelve las últimas [5] pendientes (solo LEE).
2. [TU HERRAMIENTA]: [QUÉ HACE].
Cada una con nombre en minúsculas_con_guiones y descripción con CUÁNDO usarla.
Marca cuáles solo leen y cuáles actúan. Las que actúan: dime cómo pedir aprobación.
```

✅ **Salió bien si:** Inspector lista 3 herramientas.  
⚠️ **Si falla:** Si la IA usa la equivocada: las descripciones se parecen demasiado.

---

## M3 Conectar Claude Code

**Sirve para:** Usar tu n8n desde Claude Code · Nivel ⭐

```text
Quiero conectar mi servidor MCP de n8n a Claude Code en [Windows / Mac].
Transporte HTTP, cabecera Authorization: Bearer con el token desde una variable de
entorno (no escrito en el comando). Dame el comando claude mcp add exacto, cómo
comprobarlo con claude mcp list y un mensaje de prueba que use registrar_solicitud.
```

✅ **Salió bien si:** claude mcp list lo muestra «connected».  
⚠️ **Si falla:** «Failed to connect»: URL de producción y token.

---

## M4 Conectar VS Code / Copilot

**Sirve para:** Usar tu n8n desde el chat de VS Code · Nivel ⭐

```text
Quiero usar mi servidor MCP de n8n en VS Code con Copilot (modo agente).
Dame el archivo .vscode/mcp.json para un servidor HTTP con cabecera Authorization
Bearer, pidiendo el token con un input secreto (no escrito en el archivo).
Dime cómo iniciarlo, cómo ver sus herramientas y un mensaje de prueba.
```

✅ **Salió bien si:** En el chat de Copilot aparece la herramienta y la puede usar.  
⚠️ **Si falla:** Si no aparece: inicia el servidor desde el mcp.json (botón «Start»).

---

## M5 Agente n8n que usa un MCP externo

**Sirve para:** Que TU agente use herramientas de otros · Nivel ⭐⭐

```text
En mi agente de n8n [NOMBRE], agrega un MCP Client Tool que se conecte a
[URL DEL SERVIDOR MCP / mi propio servidor] con autenticación [Bearer / ninguna].
Que solo exponga las herramientas [LISTA] (no todas).
Dime cómo comprobar en la ejecución qué herramienta MCP usó y con qué datos.
```

✅ **Salió bien si:** En la ejecución ves la llamada a la herramienta MCP con sus argumentos.  
⚠️ **Si falla:** Si trae 30 herramientas: filtra; demasiadas confunden al agente.

---

## M6 Servidor MCP en Python

**Sirve para:** Crear tu propio servidor MCP con código · Nivel ⭐⭐⭐

```text
En una carpeta con venv, instala mcp (SDK oficial de Python). Escribe
servidor.py con FastMCP, nombre «[MI SERVIDOR]», con 2 herramientas:
[HERRAMIENTA 1: qué hace, qué recibe] y [HERRAMIENTA 2].
Que corra con transporte streamable-http en el puerto 8000.
Explícame cómo probarlo con MCP Inspector y cómo conectarlo a mi agente de
LangChain (bloque P1) en vez del de n8n.
```

✅ **Salió bien si:** Inspector se conecta a http://localhost:8000/mcp y lista tus 2 herramientas.  
⚠️ **Si falla:** Puerto ocupado: cambia a 8001.
