# Calidad: medir y vigilar

Lo que no se mide no mejora. Esto es lo que separa un juguete de un producto.

[← Volver al índice](../README.md)

| Bloque | Qué hace | Nivel |
|---|---|---|
| [Q1 · Batería de pruebas](#q1-batería-de-pruebas) | Saber con datos si un cambio mejoró tu agente | ⭐⭐ |
| [Q2 · Juez automático](#q2-juez-automático) | Que una IA puntúe las respuestas de tu agente | ⭐⭐⭐ |
| [Q3 · Los 4 casos de un equipo](#q3-los-4-casos-de-un-equipo) | Romper tu equipo a propósito antes que un cliente | ⭐⭐ |
| [Q4 · Ver por dentro con Langfuse](#q4-ver-por-dentro-con-langfuse) | Trazas, tiempos y tokens de cada paso | ⭐⭐⭐ |
| [Q5 · Comparar modelos](#q5-comparar-modelos) | Elegir el modelo con datos, no por moda | ⭐⭐ |
| [Q6 · Registro simple (log)](#q6-registro-simple-log) | Saber qué pasó ayer sin herramientas extra | ⭐ |

---

## Q1 Batería de pruebas

**Sirve para:** Saber con datos si un cambio mejoró tu agente · Nivel ⭐⭐

```text
Mi agente hace [QUÉ HACE]. Crea 8 preguntas de prueba (3 fáciles, 3 difíciles,
2 trampa que NO deben usar herramientas) con la respuesta o acción esperada.
Luego un [flujo n8n / script Python] que mande cada una 3 veces y guarde:
pregunta, respuesta, ¿herramienta correcta? (sí/no), segundos.
Resumen final: % de aciertos y tiempo promedio.
```

✅ **Salió bien si:** Tienes un % de aciertos. Cambias algo, repites, comparas.  
⚠️ **Si falla:** Si varía mucho entre las 3 veces: baja la temperatura del modelo.

---

## Q2 Juez automático

**Sirve para:** Que una IA puntúe las respuestas de tu agente · Nivel ⭐⭐⭐

```text
Agrega a mi batería un «juez»: otra llamada al modelo que reciba pregunta,
respuesta esperada y respuesta del agente, y devuelva JSON {nota: 1-5, motivo}.
Rúbrica: 5 correcta y completa, 3 a medias, 1 incorrecta o inventada.
Que el juez use un modelo distinto al del agente si es posible.
```

✅ **Salió bien si:** Cada respuesta tiene nota y motivo; el promedio sirve para comparar versiones.  
⚠️ **Si falla:** El juez también se equivoca: revisa a mano las notas 1 y 5.

---

## Q3 Los 4 casos de un equipo

**Sirve para:** Romper tu equipo a propósito antes que un cliente · Nivel ⭐⭐

```text
Prueba mi [equipo / mesa / agente] con 4 casos y dame una tabla de resultados:
1. FELIZ: [pedido claro] → debe usar la herramienta y salir bien.
2. TRAMPA: un saludo → ninguna herramienta.
3. ROTO: n8n apagado o token malo → debe avisar, NUNCA decir «listo».
4. CARO: cuenta las llamadas al modelo de cada caso.
Si alguno falla, dime el arreglo exacto.
```

✅ **Salió bien si:** El caso ROTO no miente y sabes cuánto cuesta cada respuesta.  
⚠️ **Si falla:** Si el roto dice «registrado»: es lo primero que se arregla.

---

## Q4 Ver por dentro con Langfuse

**Sirve para:** Trazas, tiempos y tokens de cada paso · Nivel ⭐⭐⭐

```text
Quiero ver las trazas de mi agente [LangChain / CrewAI] en Langfuse.
Opción A: su nube con plan gratis. Opción B: en mi PC con Docker.
Dime qué claves crear (pública y secreta, al .env), qué instalar y las líneas
exactas para conectar mi código (callback / integración). Luego, cómo leer una
traza: pasos, herramienta llamada, tokens, tiempo y dónde se fue el tiempo.
```

✅ **Salió bien si:** En Langfuse ves cada pregunta con sus pasos y tokens.  
⚠️ **Si falla:** No llegan trazas: revisa LANGFUSE_HOST y que el programa termine con flush.

---

## Q5 Comparar modelos

**Sirve para:** Elegir el modelo con datos, no por moda · Nivel ⭐⭐

```text
Corre mi batería (Q1) con 3 modelos: groq openai/gpt-oss-120b, groq
llama-3.1-8b-instant y ollama qwen2.5:7b. Tabla: % aciertos, tiempo promedio,
llamadas fallidas, y mi recomendación para [MI PROYECTO] en 3 líneas.
```

✅ **Salió bien si:** Tienes una tabla con 3 modelos y un ganador con razón.  
⚠️ **Si falla:** 429 en Groq: espera 1 minuto entre modelos.

---

## Q6 Registro simple (log)

**Sirve para:** Saber qué pasó ayer sin herramientas extra · Nivel ⭐

```text
Agrega a mi [flujo / código] un registro en [tabla / archivo CSV] con: fecha,
quién preguntó (sin datos sensibles), pregunta, herramienta usada, resultado
(ok / error), segundos. Y un resumen semanal: preguntas, % errores, la más lenta.
```

✅ **Salió bien si:** Cada uso deja una fila.  
⚠️ **Si falla:** No guardes correos completos ni datos personales en el log.
