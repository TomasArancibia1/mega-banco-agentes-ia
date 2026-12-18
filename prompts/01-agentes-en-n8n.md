# Agentes en n8n

Todo sin código: tu n8n es el centro de operaciones del proyecto.

[← Volver al índice](../README.md)

| Bloque | Qué hace | Nivel |
|---|---|---|
| [N1 · Agente con herramientas](#n1-agente-con-herramientas) | Que una IA lea un mensaje y decida qué herramienta usar | ⭐ |
| [N2 · Sub-flujo como herramienta](#n2-sub-flujo-como-herramienta) | Reutilizar un flujo tuyo como herramienta del agente | ⭐⭐ |
| [N3 · Clasificador / router](#n3-clasificador--router) | Mandar cada mensaje al camino correcto | ⭐⭐ |
| [N4 · Memoria que no se pierde](#n4-memoria-que-no-se-pierde) | Que el agente recuerde a cada persona entre conversaciones | ⭐⭐ |
| [N5 · Aprobación humana](#n5-aprobación-humana) | La IA prepara, tú apruebas antes de enviar, borrar o cobrar | ⭐⭐ |
| [N6 · Webhook con candado](#n6-webhook-con-candado) | Que otros sistemas llamen a tu flujo, solo con clave | ⭐⭐ |
| [N7 · Aviso cuando algo falla](#n7-aviso-cuando-algo-falla) | Enterarte de los errores antes que tu cliente | ⭐ |
| [N8 · Agente programado](#n8-agente-programado) | Que tu agente trabaje solo cada día a una hora | ⭐⭐ |
| [N9 · Bot de Telegram](#n9-bot-de-telegram) | Hablar con tu agente desde el móvil | ⭐⭐ |
| [N10 · Del flujo al JSON y vuelta](#n10-del-flujo-al-json-y-vuelta) | Pedir cambios a tu IA sin romper el flujo | ⭐ |

---

## N1 Agente con herramientas

**Sirve para:** Que una IA lea un mensaje y decida qué herramienta usar · Nivel ⭐

```text
Contexto: n8n versión [TU VERSIÓN]. Mi proyecto es [2 FRASES].
Quiero: Chat Trigger → AI Agent con modelo Groq openai/gpt-oss-120b (credencial
«Groq»), Simple Memory de 10 mensajes y [1 a 3] herramientas: [NOMBRE + QUÉ HACE].
Reglas: nombres en minúsculas_con_guiones; cada descripción dice CUÁNDO usarla;
Max Iterations = 5; instrucciones de máximo 6 líneas; nunca decir que hizo algo
si la herramienta no confirmó.
No debe: inventar herramientas, poner claves en el JSON, usar nodos de pago.
Formato: JSON importable + lista de nodos.
Prueba: 3 mensajes (usa herramienta / no la usa / ambiguo) y qué debe pasar.
```

✅ **Salió bien si:** El mensaje concreto pinta la herramienta en verde; el saludo no la usa.  
⚠️ **Si falla:** «Agent stopped due to max iterations»: mejora la descripción de la herramienta.

---

## N2 Sub-flujo como herramienta

**Sirve para:** Reutilizar un flujo tuyo como herramienta del agente · Nivel ⭐⭐

```text
Tengo el flujo [NOMBRE] que hace [QUÉ HACE] y recibe [CAMPOS].
Conviértelo en sub-flujo: Execute Workflow Trigger con esos campos, y al final un
Edit Fields con un solo campo «resultado» (texto corto que entienda una IA).
Luego, en mi agente [NOMBRE], agrega Call n8n Workflow Tool que lo llame, con los
campos rellenados por la IA ($fromAI) y una descripción de 1 frase con CUÁNDO usarlo.
Dime cómo publicar el sub-flujo y dónde copiar su ID.
```

✅ **Salió bien si:** El agente llama al sub-flujo y responde con el texto de «resultado».  
⚠️ **Si falla:** «Workflow not found»: publica el sub-flujo y revisa el ID.

---

## N3 Clasificador / router

**Sirve para:** Mandar cada mensaje al camino correcto · Nivel ⭐⭐

```text
Quiero que cada mensaje que llega a mi flujo [NOMBRE] se clasifique en:
[CATEGORÍA 1], [CATEGORÍA 2], [CATEGORÍA 3] u «otro».
Usa el nodo Text Classifier (o un Basic LLM Chain con salida JSON) con Groq
openai/gpt-oss-120b, y después un Switch con una salida por categoría.
Dame 2 ejemplos por categoría para las instrucciones y 6 mensajes de prueba
(incluido uno ambiguo que debe ir a «otro»).
```

✅ **Salió bien si:** Los 6 mensajes de prueba caen en la salida correcta.  
⚠️ **Si falla:** Si todo cae en «otro»: agrega ejemplos más parecidos a los reales.

---

## N4 Memoria que no se pierde

**Sirve para:** Que el agente recuerde a cada persona entre conversaciones · Nivel ⭐⭐

```text
Mi agente [NOMBRE] usa Simple Memory y olvida todo al reiniciar n8n.
Quiero memoria persistente por persona: [Postgres Chat Memory con Supabase / tabla].
La clave de sesión debe ser el id de la persona ([correo / id de Telegram]).
Dime qué credencial crear, qué nodo cambiar y cómo comprobar que recuerda
después de reiniciar. Limita a los últimos [10] mensajes.
```

✅ **Salió bien si:** Reinicias n8n, preguntas «¿cómo me llamo?» y lo sabe.  
⚠️ **Si falla:** Si mezcla personas: la clave de sesión no es única.

---

## N5 Aprobación humana

**Sirve para:** La IA prepara, tú apruebas antes de enviar, borrar o cobrar · Nivel ⭐⭐

```text
En mi flujo [NOMBRE], antes de la acción [ENVIAR / BORRAR / REGISTRAR], quiero
aprobarla. Usa «Send and Wait for Response» de [Gmail / Telegram] con lo que la IA
va a hacer y dos botones: Aprobar / Rechazar.
Si apruebo: ejecuta. Si rechazo o pasan [30] minutos: no hace nada y avisa.
Las herramientas que solo LEEN no piden permiso.
Dame los nodos a agregar y cómo probar los dos caminos.
```

✅ **Salió bien si:** Sin tu clic no aparece la fila / no sale el correo.  
⚠️ **Si falla:** Si nunca llega el aviso: revisa la credencial de Gmail/Telegram.

---

## N6 Webhook con candado

**Sirve para:** Que otros sistemas llamen a tu flujo, solo con clave · Nivel ⭐⭐

```text
Quiero que mi flujo [NOMBRE] reciba datos por Webhook (POST) con autenticación
Header Auth (credencial «Candado [NOMBRE]»).
Respuestas: 200 si todo bien, 400 si faltan campos [LISTA], 403 si la clave es mala,
500 si algo falla adentro (con un mensaje claro, sin detalles internos).
Dame un comando curl de prueba para cada caso, sin poner mi clave real.
```

✅ **Salió bien si:** Los 4 curl devuelven 200, 400, 403 y 500 respectivamente.  
⚠️ **Si falla:** 404: el flujo no está publicado o usas la URL de test.

---

## N7 Aviso cuando algo falla

**Sirve para:** Enterarte de los errores antes que tu cliente · Nivel ⭐

```text
Crea un flujo «Avisos de error» con Error Trigger que me mande a [Telegram /
correo] 4 datos: qué flujo falló, en qué nodo, el mensaje de error y la hora.
Dime cómo asignarlo como Error Workflow en la configuración de mis flujos
[LISTA] y cómo provocar un error de prueba.
```

✅ **Salió bien si:** Provocas un error y te llega el aviso con los 4 datos.  
⚠️ **Si falla:** Si no llega: el flujo que falla no tiene asignado el Error Workflow.

---

## N8 Agente programado

**Sirve para:** Que tu agente trabaje solo cada día a una hora · Nivel ⭐⭐

```text
Quiero que cada [DÍA / HORA, tu zona horaria] mi agente [NOMBRE] haga:
[TAREA: revisar la tabla, resumir pendientes, mandar informe].
Schedule Trigger → leer [TABLA] → AI Agent que resume en máximo 8 líneas →
enviar por [Telegram / Gmail]. Si no hay nada nuevo, no envía nada.
Agrega un interruptor «modo prueba» (Set) para mandarme el informe a mí y no al cliente.
```

✅ **Salió bien si:** Con «ejecutar flujo» recibes el informe; el horario aparece en el Schedule Trigger.  
⚠️ **Si falla:** Hora corrida: revisa la zona horaria del flujo en Settings.

---

## N9 Bot de Telegram

**Sirve para:** Hablar con tu agente desde el móvil · Nivel ⭐⭐

```text
Quiero hablar con mi agente [NOMBRE] por Telegram. Paso a paso:
1. Crear el bot con @BotFather y guardar el token como credencial de n8n.
2. Telegram Trigger → AI Agent (memoria por chat id) → Telegram Send Message.
3. Que solo responda a mi chat id [lo saco con @userinfobot] y a nadie más.
4. Que si el mensaje es una nota de voz, diga «todavía no entiendo audios».
```

✅ **Salió bien si:** Le escribes desde el móvil y responde; desde otra cuenta, no.  
⚠️ **Si falla:** Si no recibe: n8n local necesita URL pública (bloque D1, túnel).

---

## N10 Del flujo al JSON y vuelta

**Sirve para:** Pedir cambios a tu IA sin romper el flujo · Nivel ⭐

```text
Te pego el JSON de mi flujo de n8n (sin credenciales): [PEGA EL JSON].
1. Explícame en lista qué hace cada nodo, en una línea.
2. Quiero este cambio: [CAMBIO]. Devuélveme el JSON completo modificado.
3. Mantén los mismos nombres de nodos y credenciales.
4. Al final, dime exactamente qué nodos cambiaste.
```

✅ **Salió bien si:** Importas el JSON y solo cambió lo que pediste.  
⚠️ **Si falla:** Si se rompen conexiones: pídele que «revise el bloque connections».
