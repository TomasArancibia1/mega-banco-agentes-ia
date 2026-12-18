# Prompts maestros

Los que usas con cualquier bloque.

[← Volver al índice](../README.md)

| Bloque | Qué hace | Nivel |
|---|---|---|
| [A1 · Ensamblar](#a1-ensamblar) | Unir varios bloques en un sistema | ⭐ |
| [A2 · Auditar](#a2-auditar) | Revisión de ingeniero senior antes de darlo por terminado | ⭐ |
| [A3 · Diagnosticar un error](#a3-diagnosticar-un-error) | Entender y arreglar un error en minutos | ⭐ |
| [A4 · Explícame mi código](#a4-explícame-mi-código) | Entender lo que tu IA escribió | ⭐ |
| [A5 · Mejorar las instrucciones de mi agente](#a5-mejorar-las-instrucciones-de-mi-agente) | Que tu agente se porte mejor sin cambiar el código | ⭐ |
| [A6 · De n8n a Python (y al revés)](#a6-de-n8n-a-python-y-al-revés) | Pasar un sistema de una herramienta a otra | ⭐⭐ |

---

## A1 Ensamblar

**Sirve para:** Unir varios bloques en un sistema · Nivel ⭐

```text
Tengo estos bloques funcionando por separado: [LISTA]. Mi proyecto: [2 FRASES].
Únelos: mismo .env (GROQ_API_KEY, MCP_URL, MCP_TOKEN, MODELO), mismo nombre de
herramienta en todos. Primero el mapa en texto y espera mi OK. Después el código o
JSON y cómo probar el camino completo con 1 caso real. No borres lo que funciona.
```

✅ **Salió bien si:** Un caso real recorre todo el sistema.  
⚠️ **Si falla:** Si rompe algo: «vuelve a la versión anterior y cambia solo X».

---

## A2 Auditar

**Sirve para:** Revisión de ingeniero senior antes de darlo por terminado · Nivel ⭐

```text
Audita mi sistema [código / JSON] como ingeniero senior. Semáforo para: claves,
frenos, acciones sin aprobación, inyección de prompt, errores sin manejar, pruebas
y mantenibilidad. Para cada AMARILLO o ROJO: el arreglo exacto, sin reescribir todo.
```

✅ **Salió bien si:** Todo en VERDE o con su arreglo anotado.  
⚠️ **Si falla:** Pídele prioridad: «¿qué 3 arreglo primero?».

---

## A3 Diagnosticar un error

**Sirve para:** Entender y arreglar un error en minutos · Nivel ⭐

```text
Me sale este error (copiado completo, sin claves): [ERROR].
Estaba haciendo: [COMANDO O BOTÓN]. Uso: [Windows / Mac, versión de Python o n8n].
Qué significa (2 líneas), causa más probable, arreglo paso a paso, y cómo
distinguir si hay 2 causas posibles.
```

✅ **Salió bien si:** Arreglado en menos de 15 minutos.  
⚠️ **Si falla:** Más de 30 min: pide ayuda con el error completo y lo que ya probaste.

---

## A4 Explícame mi código

**Sirve para:** Entender lo que tu IA escribió · Nivel ⭐

```text
Explícame este código como si no supiera programar: [PEGA EL CÓDIGO].
Bloque por bloque, 1 línea cada uno. Después: las 3 líneas más importantes, qué
pasaría si borro cada una, y una pregunta para comprobar que lo entendí.
```

✅ **Salió bien si:** Puedes explicar tu código a otra persona.  
⚠️ **Si falla:** Si sigue confuso: «con una analogía de la vida real».

---

## A5 Mejorar las instrucciones de mi agente

**Sirve para:** Que tu agente se porte mejor sin cambiar el código · Nivel ⭐

```text
Estas son las instrucciones de mi agente: [PEGA]. Estos son 3 casos donde falla:
[CASOS]. Reescríbelas: máximo 10 líneas, rol claro, cuándo usar cada herramienta,
qué NUNCA hacer, formato de respuesta. Explícame qué cambiaste y por qué.
```

✅ **Salió bien si:** Los 3 casos ahora salen bien (comprueba con Q1).  
⚠️ **Si falla:** Si mejora uno y empeora otro: cambia de a una regla.

---

## A6 De n8n a Python (y al revés)

**Sirve para:** Pasar un sistema de una herramienta a otra · Nivel ⭐⭐

```text
Te paso mi flujo de n8n (JSON, sin credenciales): [PEGA]. Rehazlo en Python con
[LangChain / LangGraph], mismas instrucciones y herramientas (vía mi servidor MCP).
Tabla final: qué gané, qué perdí y cuál recomiendas mantener.
```

✅ **Salió bien si:** Las 2 versiones dan la misma respuesta al mismo caso.  
⚠️ **Si falla:** No migres por moda: si n8n funciona, n8n está bien.
