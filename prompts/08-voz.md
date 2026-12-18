# Voz

Para los que quieren más: que tu agente escuche y hable.

[← Volver al índice](../README.md)

| Bloque | Qué hace | Nivel |
|---|---|---|
| [V1 · Voz a texto](#v1-voz-a-texto) | Transcribir audios para tu agente | ⭐⭐ |
| [V2 · Texto a voz](#v2-texto-a-voz) | Que tu agente responda con voz | ⭐⭐ |
| [V3 · Agente de voz por turnos](#v3-agente-de-voz-por-turnos) | Hablarle y que te conteste hablando | ⭐⭐⭐ |

---

## V1 Voz a texto

**Sirve para:** Transcribir audios para tu agente · Nivel ⭐⭐

```text
Quiero pasar audios a texto gratis: opción A Groq Whisper (API), opción B
faster-whisper en mi PC. Script transcribir.py que reciba un archivo de audio y
devuelva el texto. Luego, en n8n, cómo transcribir las notas de voz de Telegram
(bloque N9) antes de pasarlas al agente.
```

✅ **Salió bien si:** Un audio tuyo se convierte en texto correcto.  
⚠️ **Si falla:** Audio raro: conviértelo a mp3 o wav primero.

---

## V2 Texto a voz

**Sirve para:** Que tu agente responda con voz · Nivel ⭐⭐

```text
Quiero que mi agente lea sus respuestas en voz alta, gratis y en español, en mi
PC: Kokoro o Piper. Script hablar.py que reciba un texto y genere un audio.
Recomiéndame una voz en español y cómo cambiarla.
```

✅ **Salió bien si:** Escuchas la respuesta del agente.  
⚠️ **Si falla:** Acento raro: prueba otra voz del mismo motor.

---

## V3 Agente de voz por turnos

**Sirve para:** Hablarle y que te conteste hablando · Nivel ⭐⭐⭐

```text
Une V1 + mi agente + V2: grabo 5 segundos, se transcribe, el agente responde,
se lee en voz alta. Primero por turnos (sin tiempo real). Después dime qué
cambiaría para hacerlo en tiempo real con Pipecat o LiveKit Agents y qué
necesitaría (micrófono, latencia, costos).
```

✅ **Salió bien si:** Conversas por turnos con tu agente.  
⚠️ **Si falla:** Tiempo real es otro nivel: primero que funcione por turnos.
