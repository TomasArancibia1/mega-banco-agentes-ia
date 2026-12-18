# Agentes en Python

Lo mismo que en n8n, pero en código: más control, traza completa y lo que n8n no hace.

[← Volver al índice](../README.md)

| Bloque | Qué hace | Nivel |
|---|---|---|
| [P1 · Agente LangChain con tu MCP](#p1-agente-langchain-con-tu-mcp) | Tu primer agente en código usando tu n8n | ⭐⭐ |
| [P2 · Salida con formato fijo](#p2-salida-con-formato-fijo) | Que el agente devuelva siempre los mismos campos | ⭐⭐ |
| [P3 · Aprobación humana con LangGraph](#p3-aprobación-humana-con-langgraph) | Pausa antes de actuar; tú dices sí o no | ⭐⭐⭐ |
| [P4 · Memoria que sobrevive](#p4-memoria-que-sobrevive) | Retomar una conversación aunque cierres el programa | ⭐⭐⭐ |
| [P5 · Grafo de pasos con LangGraph](#p5-grafo-de-pasos-con-langgraph) | Un proceso con pasos claros y decisiones | ⭐⭐⭐ |
| [P6 · Equipo CrewAI secuencial](#p6-equipo-crewai-secuencial) | Roles en cadena: uno investiga, otro escribe, otro revisa | ⭐⭐ |
| [P7 · Equipo CrewAI jerárquico](#p7-equipo-crewai-jerárquico) | Un jefe que reparte el trabajo | ⭐⭐⭐ |
| [P8 · Mesa redonda (Agent Framework)](#p8-mesa-redonda-agent-framework) | Agentes que debaten y deciden | ⭐⭐ |
| [P9 · Mesa + tu n8n](#p9-mesa--tu-n8n) | Que el que decide registre la decisión | ⭐⭐⭐ |
| [P10 · Traspaso entre especialistas](#p10-traspaso-entre-especialistas) | Un recepcionista que pasa el caso al experto | ⭐⭐⭐ |
| [P13 · Trabajo en paralelo (concurrente)](#p13-trabajo-en-paralelo-concurrente) | Varios agentes a la vez sobre lo mismo y se juntan las respuestas | ⭐⭐⭐ |
| [P14 · Moderador con IA](#p14-moderador-con-ia) | Que una IA decida quién habla en la mesa | ⭐⭐⭐ |
| [P15 · Jefe que planifica (Magentic)](#p15-jefe-que-planifica-magentic) | Un jefe arma el plan, reparte y revisa el avance | ⭐⭐⭐ |
| [P11 · Todo gratis en tu PC (Ollama)](#p11-todo-gratis-en-tu-pc-ollama) | Correr cualquier bloque sin clave ni internet | ⭐⭐ |
| [P12 · Otros frameworks para curiosear](#p12-otros-frameworks-para-curiosear) | Probar OpenAI Agents SDK, Google ADK o PydanticAI | ⭐⭐⭐ |

---

## P1 Agente LangChain con tu MCP

**Sirve para:** Tu primer agente en código usando tu n8n · Nivel ⭐⭐

```text
Usa mi carpeta preparada (A0.3) con: langchain langgraph langchain-mcp-adapters
langchain-groq python-dotenv. MODELO=groq:openai/gpt-oss-120b en el .env.
Escribe agente.py: create_agent (LangChain 1.x) con las herramientas de
MultiServerMCPClient (transport "streamable_http", url=MCP_URL, headers
Authorization "Bearer " + MCP_TOKEN). Instrucciones: [ROL], español, máximo 2
frases, nunca confirmar sin respuesta de la herramienta.
Bucle en la terminal hasta «salir» e imprime la traza (HumanMessage, AIMessage,
ToolMessage con herramienta y argumentos). Explícame cada bloque en 1 línea.
```

✅ **Salió bien si:** En la traza ves ToolMessage con «Registrada como pendiente».  
⚠️ **Si falla:** 401: clave Groq. 403: token MCP. 404 model: usa openai/gpt-oss-120b.

---

## P2 Salida con formato fijo

**Sirve para:** Que el agente devuelva siempre los mismos campos · Nivel ⭐⭐

```text
Quiero que mi agente devuelva siempre un objeto con estos campos:
[campo1: tipo, campo2: tipo, prioridad: alta/media/baja, resumen: texto].
Defínelo con una clase Pydantic y úsalo como response_format en create_agent.
Muéstrame cómo leer el resultado (structured_response) y guardarlo en un CSV.
Prueba con 3 mensajes distintos.
```

✅ **Salió bien si:** Los 3 mensajes dan el mismo formato y el CSV tiene 3 filas.  
⚠️ **Si falla:** Error de validación: simplifica los tipos (texto en vez de listas).

---

## P3 Aprobación humana con LangGraph

**Sirve para:** Pausa antes de actuar; tú dices sí o no · Nivel ⭐⭐⭐

```text
Modifica agente.py para que pida mi aprobación antes de [registrar_solicitud].
HumanInTheLoopMiddleware(interrupt_on={"[registrar_solicitud]": True}) +
checkpointer InMemorySaver + thread_id fijo. Al pausar: muestra qué quiere
ejecutar y pregunta s/n. Sí → Command(resume={"decisions":[{"type":"approve"}]}).
No → {"type":"reject","message":"No aprobado"}.
```

✅ **Salió bien si:** Ves «PAUSA» antes de la fila; con «n» no hay fila.  
⚠️ **Si falla:** KeyError __interrupt__: la herramienta no coincide con el nombre en interrupt_on.

---

## P4 Memoria que sobrevive

**Sirve para:** Retomar una conversación aunque cierres el programa · Nivel ⭐⭐⭐

```text
Cambia el InMemorySaver de mi agente por SqliteSaver (archivo memoria.db).
Que el thread_id se pida al inicio (ej. el nombre de la persona).
Muéstrame: cerrar el programa, volver a abrirlo con el mismo thread_id y que
recuerde. Y cómo borrar la memoria de una persona.
```

✅ **Salió bien si:** Cierras, abres, y recuerda lo anterior.  
⚠️ **Si falla:** «No module named langgraph.checkpoint.sqlite»: pip install langgraph-checkpoint-sqlite.

---

## P5 Grafo de pasos con LangGraph

**Sirve para:** Un proceso con pasos claros y decisiones · Nivel ⭐⭐⭐

```text
Hazme un grafo con LangGraph (StateGraph) para [MI PROCESO] con estos nodos:
[1 entender → 2 clasificar → 3a responder / 3b registrar → 4 avisar].
Estado con los campos [LISTA]. Una arista condicional después de «clasificar».
Dibuja el grafo en texto (o get_graph().draw_mermaid()) antes del código.
Prueba con 1 caso por cada camino.
```

✅ **Salió bien si:** Cada caso pasa por los nodos correctos (imprime el nombre de cada nodo).  
⚠️ **Si falla:** Bucle infinito: falta la arista a END.

---

## P6 Equipo CrewAI secuencial

**Sirve para:** Roles en cadena: uno investiga, otro escribe, otro revisa · Nivel ⭐⭐

```text
Carpeta con venv: pip install crewai python-dotenv. equipo.py con [2-3] agentes
para [MI PROYECTO]: [ROL 1] → [ROL 2] → [ROL 3].
Cada Agent: role, goal, backstory cortos. Cada Task: description y expected_output
concretos. LLM(model="groq/openai/gpt-oss-120b"). Process.sequential.
Solo el agente que ACTÚA lleva mcps=[MCPServerHTTP(url=MCP_URL, headers=
{"Authorization": "Bearer " + MCP_TOKEN})]. kickoff con inputs={"mensaje": "[CASO]"}.
Imprime la salida de cada tarea.
```

✅ **Salió bien si:** Cada tarea imprime su salida; solo el último toca tu n8n.  
⚠️ **Si falla:** 429: menos agentes o un modelo más pequeño en los que no deciden.

---

## P7 Equipo CrewAI jerárquico

**Sirve para:** Un jefe que reparte el trabajo · Nivel ⭐⭐⭐

```text
Convierte mi equipo de CrewAI a Process.hierarchical con un manager_llm
(groq/openai/gpt-oss-120b). Explícame la diferencia con el secuencial en 3 líneas,
cuántas llamadas extra hace el jefe y cuándo NO conviene. Agrega max_iter=5 a cada
agente y cuenta las llamadas al modelo al final.
```

✅ **Salió bien si:** Funciona y sabes cuántas llamadas costó comparado con el secuencial.  
⚠️ **Si falla:** Si el jefe se pierde: vuelve al secuencial; es más barato y predecible.

---

## P8 Mesa redonda (Agent Framework)

**Sirve para:** Agentes que debaten y deciden · Nivel ⭐⭐

```text
pip install agent-framework-core agent-framework-openai agent-framework-orchestrations
mcp tenacity python-dotenv. mesa.py con 3 agentes sobre [TEMA]: [A defiende],
[B busca riesgos], [C decide SÍ / NO / PROBAR].
OpenAIChatCompletionClient(model="openai/gpt-oss-120b", api_key=GROQ_API_KEY,
base_url="https://api.groq.com/openai/v1"). GroupChatBuilder con selection_func por
turnos, max_rounds=3, output_from="all". Imprime cada intervención con su autor.
```

✅ **Salió bien si:** 3 bloques, uno por agente, y «reached max_rounds» (normal).  
⚠️ **Si falla:** Solo habla el moderador: falta output_from="all".

---

## P9 Mesa + tu n8n

**Sirve para:** Que el que decide registre la decisión · Nivel ⭐⭐⭐

```text
En mi mesa.py, dale al agente [C] la herramienta MCPStreamableHTTPTool(name="n8n",
url=MCP_URL, static_headers={"Authorization": "Bearer " + MCP_TOKEN}) y que
registre la decisión con registrar_solicitud. Solo C tiene la herramienta.
OJO: static_headers, NO headers (headers se ignora y da 403).
```

✅ **Salió bien si:** Aparece 1 fila en tu tabla con la decisión.  
⚠️ **Si falla:** 403 = headers= en vez de static_headers=. Falta tenacity: pip install tenacity.

---

## P10 Traspaso entre especialistas

**Sirve para:** Un recepcionista que pasa el caso al experto · Nivel ⭐⭐⭐

```text
Con Agent Framework, arma un traspaso (HandoffBuilder) para [MI NEGOCIO]:
un «Recepción» que entiende el caso y lo pasa a [ESPECIALISTA 1] o [ESPECIALISTA 2].
Cada especialista con instrucciones de 4 líneas. Que el traspaso quede impreso
(quién pasó a quién). Si tu versión no trae HandoffBuilder, dímelo y hazlo con
un clasificador + if en Python.
```

✅ **Salió bien si:** Ves «Recepción → Especialista» y la respuesta del especialista.  
⚠️ **Si falla:** Aún no probado: si la API cambió, usa la alternativa del clasificador.

---

## P13 Trabajo en paralelo (concurrente)

**Sirve para:** Varios agentes a la vez sobre lo mismo y se juntan las respuestas · Nivel ⭐⭐⭐

```text
Con Agent Framework, arma una orquestación concurrente (ConcurrentBuilder) para
[MI CASO]: [AGENTE 1: mira X], [AGENTE 2: mira Y], [AGENTE 3: mira Z] trabajan a
la vez sobre el mismo texto; al final un agente «Resumen» junta todo en una tabla.
Mide el tiempo total y compáralo con hacerlo uno tras otro (secuencial).
Si tu versión cambió la API, dímelo y hazlo con asyncio.gather.
```

✅ **Salió bien si:** Las 3 respuestas llegan juntas y la tabla las combina.  
⚠️ **Si falla:** Aún no probado: si da error de import, usa la alternativa con asyncio.gather.

---

## P14 Moderador con IA

**Sirve para:** Que una IA decida quién habla en la mesa · Nivel ⭐⭐⭐

```text
En mi mesa.py cambia la selection_func fija por un moderador IA (agente
orquestador del GroupChatBuilder) con instrucciones: «elige quién habla según lo
que falta discutir; cuando haya acuerdo, da la palabra a la Jueza».
Mantén max_rounds=6 y una condición de fin (termination_condition) cuando la Jueza
diga «VEREDICTO». Compara llamadas y calidad con el moderador fijo.
```

✅ **Salió bien si:** La mesa termina con VEREDICTO antes de max_rounds.  
⚠️ **Si falla:** Más caro: el moderador también gasta llamadas. Si no mejora, vuelve al fijo.

---

## P15 Jefe que planifica (Magentic)

**Sirve para:** Un jefe arma el plan, reparte y revisa el avance · Nivel ⭐⭐⭐

```text
Explícame la orquestación Magentic de Agent Framework con mi proyecto [DESCRÍBELO]:
qué hace el jefe (plan, reparte, revisa avance), cuándo conviene (tareas largas y
ambiguas) y cuándo no (tareas cortas). Luego arma un ejemplo mínimo con
MagenticBuilder, 2 especialistas y un límite de rondas, e imprime el plan del jefe.
```

✅ **Salió bien si:** Ves el plan del jefe y quién hizo cada parte.  
⚠️ **Si falla:** Aún no probado y es la más cara: úsala solo para procesos largos.

---

## P11 Todo gratis en tu PC (Ollama)

**Sirve para:** Correr cualquier bloque sin clave ni internet · Nivel ⭐⭐

```text
Quiero correr mi [agente / equipo / mesa] con Ollama en mi PC, sin Groq.
Tengo [RAM] GB de RAM y [tarjeta gráfica / sin tarjeta]. Recomiéndame un modelo
(ej. qwen2.5:7b) que soporte herramientas, el comando ollama pull, y el cambio
exacto en mi código: LangChain MODELO=ollama:qwen2.5:7b; CrewAI
LLM(model="ollama/qwen2.5:7b", base_url="http://localhost:11434"); Agent Framework
base_url="http://localhost:11434/v1". Avísame qué esperar de velocidad.
```

✅ **Salió bien si:** Responde con Ollama sin conexión a Groq.  
⚠️ **Si falla:** Muy lento: modelo más pequeño (qwen2.5:3b) o menos rondas.

---

## P12 Otros frameworks para curiosear

**Sirve para:** Probar OpenAI Agents SDK, Google ADK o PydanticAI · Nivel ⭐⭐⭐

```text
Quiero comparar mi agente de LangChain con [OpenAI Agents SDK / Google ADK /
PydanticAI]. Rehaz el mismo agente (mismas instrucciones, misma herramienta MCP,
modelo por Groq o Ollama si el framework lo permite) en el otro framework.
Hazme una tabla: líneas de código, facilidad de leer, soporte MCP, soporte de
modelos gratis, y cuál me conviene para [MI PROYECTO].
Si el framework exige un modelo de pago, dímelo antes de escribir código.
```

✅ **Salió bien si:** Tienes 2 versiones del mismo agente y una tabla para elegir.  
⚠️ **Si falla:** Si exige claves de pago: quédate con el que ya tienes.
