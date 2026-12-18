# Proyectos completos (recetas)

Proyectos reales armados con bloques del banco.

[← Volver al índice](../README.md)

| Bloque | Qué hace | Nivel |
|---|---|---|
| [Z1 · Profe de inglés personal](#z1-profe-de-inglés-personal) | Practicar conversación con correcciones | ⭐⭐ |
| [Z2 · Agencia de contenido automatizada](#z2-agencia-de-contenido-automatizada) | n8n hace lo repetitivo, la IA lo creativo | ⭐⭐⭐ |
| [Z3 · Mesa de expertos para decidir](#z3-mesa-de-expertos-para-decidir) | 3 expertos de tu sector opinan antes de que actúes | ⭐⭐ |
| [Z4 · Asistente personal («Jarvis»)](#z4-asistente-personal-jarvis) | Un asistente que organiza tu día | ⭐⭐⭐ |
| [Z5 · Atención al cliente con escalado](#z5-atención-al-cliente-con-escalado) | Responde lo fácil, pasa a humano lo difícil | ⭐⭐⭐ |

---

## Z1 Profe de inglés personal

**Sirve para:** Practicar conversación con correcciones · Nivel ⭐⭐

```text
Arma mi profe de inglés con los bloques N9 (Telegram) + N4 (memoria) + V1 (voz):
conversa en inglés sobre [MIS TEMAS], corrige cada error al final del mensaje
(frase original → corregida → por qué) y guarda mis errores en una tabla para
repasarlos el domingo (bloque N8). Nivel: [A2 / B1 / B2].
```

✅ **Salió bien si:** Te corrige y el domingo te llega tu repaso.  
⚠️ **Si falla:** Si corrige demasiado: «máximo 2 correcciones por mensaje».

---

## Z2 Agencia de contenido automatizada

**Sirve para:** n8n hace lo repetitivo, la IA lo creativo · Nivel ⭐⭐⭐

```text
Mi agencia procesa [videos / artículos] para redes. Divide el trabajo:
n8n hace lo mecánico (bajar, transcribir con V1, cortar, ordenar en tabla) y la IA
solo lo creativo (ganchos, textos por red). Equipo CrewAI (P6): Analista →
Redactor → Revisor. Mide tokens antes y después (Q6). Usa solo material con
derechos o propio.
```

✅ **Salió bien si:** Gastas menos tokens que haciéndolo todo con la IA.  
⚠️ **Si falla:** Bloqueos por derechos: usa contenido propio o con licencia.

---

## Z3 Mesa de expertos para decidir

**Sirve para:** 3 expertos de tu sector opinan antes de que actúes · Nivel ⭐⭐

```text
Adapta mi mesa (P8) a [MI SECTOR]: [EXPERTO 1], [EXPERTO 2], [EXPERTO 3] y una
Jueza. Entrada: [DECISIÓN QUE TOMO SEGUIDO]. Salida: tabla con a favor, en contra,
riesgo principal y veredicto. Que registre el veredicto en mi n8n (P9).
```

✅ **Salió bien si:** Cada decisión queda con su tabla y su fila.  
⚠️ **Si falla:** Eco (todos de acuerdo): roles más opuestos.

---

## Z4 Asistente personal («Jarvis»)

**Sirve para:** Un asistente que organiza tu día · Nivel ⭐⭐⭐

```text
Arma mi asistente personal con N9 (Telegram) + N4 (memoria) + N8 (programado):
cada mañana me manda [agenda / pendientes / clima]; durante el día anoto tareas
por mensaje; al final del día me hace un resumen. Herramientas: [tabla de tareas,
calendario]. Todo con aprobación antes de crear o borrar algo.
```

✅ **Salió bien si:** Recibes tu resumen diario y puedes anotar tareas por Telegram.  
⚠️ **Si falla:** Empieza con 1 función; añade una por semana.

---

## Z5 Atención al cliente con escalado

**Sirve para:** Responde lo fácil, pasa a humano lo difícil · Nivel ⭐⭐⭐

```text
Para [MI NEGOCIO]: N3 clasifica el mensaje; lo frecuente lo responde un agente
con R1 (documentos); lo delicado ([QUEJAS / COBROS]) crea solicitud con
registrar_solicitud y avisa a un humano (N5). Batería Q1 con 8 casos reales.
```

✅ **Salió bien si:** Lo fácil se responde solo; lo delicado llega a una persona.  
⚠️ **Si falla:** Si escala todo: revisa el clasificador con más ejemplos.
