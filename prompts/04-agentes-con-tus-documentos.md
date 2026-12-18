# Agentes con tus documentos (RAG)

RAG conectado a tus agentes: que respondan con TUS datos y citen la fuente.

[← Volver al índice](../README.md)

| Bloque | Qué hace | Nivel |
|---|---|---|
| [R1 · Tu buscador de documentos como herramienta](#r1-tu-buscador-de-documentos-como-herramienta) | Que tu agente consulte tus documentos | ⭐⭐ |
| [R2 · RAG en Python](#r2-rag-en-python) | La misma búsqueda, en código | ⭐⭐⭐ |
| [R3 · Agente que decide: ¿busco o actúo?](#r3-agente-que-decide-busco-o-actúo) | Un agente con herramienta de leer y de actuar | ⭐⭐⭐ |

---

## R1 Tu buscador de documentos como herramienta

**Sirve para:** Que tu agente consulte tus documentos · Nivel ⭐⭐

```text
Tengo una búsqueda en Supabase (función [buscar_trozos]) que recibe una
pregunta y devuelve trozos con fuente. Conviértela en herramienta de mi agente
[n8n / LangChain] llamada buscar_documentos, descripción «Busca en los documentos
de [EMPRESA]. Úsala para preguntas sobre [TEMAS]». El agente debe responder SOLO
con lo que devuelve y citar la fuente; si no hay nada, «No lo sé».
```

✅ **Salió bien si:** Pregunta del documento → respuesta con fuente. Pregunta fuera → «No lo sé».  
⚠️ **Si falla:** Respuestas inventadas: endurece la instrucción «solo con lo que devuelve».

---

## R2 RAG en Python

**Sirve para:** La misma búsqueda, en código · Nivel ⭐⭐⭐

```text
Hazme rag.py: lee los PDF de la carpeta [docs], los corta en trozos de ~800
caracteres con solape 100, crea embeddings con Ollama nomic-embed-text, los guarda
en Chroma (carpeta local) y responde preguntas con Groq citando archivo y página.
Una función preguntar(texto) y 3 preguntas de prueba sobre mis PDF.
```

✅ **Salió bien si:** Las respuestas citan archivo y página.  
⚠️ **Si falla:** Embeddings lentos: es normal la primera vez; se guardan para la siguiente.

---

## R3 Agente que decide: ¿busco o actúo?

**Sirve para:** Un agente con herramienta de leer y de actuar · Nivel ⭐⭐⭐

```text
Mi agente tiene buscar_documentos (solo lee) y registrar_solicitud (actúa).
Reescribe sus instrucciones para que: primero busque si la respuesta está en los
documentos; si la persona pide una acción, registre (con aprobación); y nunca haga
las dos cosas si no se pidió. Dame 6 casos de prueba (2 de cada tipo + 2 trampa).
```

✅ **Salió bien si:** Los 6 casos usan la herramienta correcta.  
⚠️ **Si falla:** Si registra todo: separa mejor las descripciones de las dos herramientas.
