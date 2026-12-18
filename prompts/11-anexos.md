# Anexos

[← Volver al índice](../README.md)

## Errores típicos

| Error | Qué significa | Arreglo |
|---|---|---|
| `401 / invalid_api_key` | Clave mala o con espacios | Revisa .env: sin comillas ni espacios |
| `403 en MCP` | Token malo, o headers= en Agent Framework | Token correcto / static_headers= |
| `404 en MCP o webhook` | Flujo sin publicar o URL de test | Publica y usa la Production URL |
| `404 model not found` | Modelo retirado | openai/gpt-oss-120b |
| `429 rate limit` | Demasiadas llamadas | Menos rondas, espera 1 min, llama-3.1-8b-instant |
| `No module named …` | Falta paquete o venv apagado | Activa venv y pip install |
| `Agent stopped due to max iterations` | Herramienta mal descrita o tarea ambigua | Descripción con CUÁNDO usarla |
| `Failed to create MCP session` | Token, URL o falta tenacity | Revisa los tres; pip install tenacity |
| `reached max_rounds` | Límite de la mesa | Normal: es tu freno |
| `Dice «registrado» y no hay fila` | No revisa la respuesta de la herramienta | «Nunca confirmes sin respuesta OK» + Q3 |
| `Response body is not valid JSON` | El nodo espera JSON y recibe texto | Response Format = Text |
| `PowerShell no deja activar venv` | Política de scripts | Usa cmd o Set-ExecutionPolicy -Scope Process Bypass |

## Las 5 formas de orquestar agentes

| Forma | Cómo funciona | Úsala para |
|---|---|---|
| **Secuencial** | Uno tras otro, cada paso usa lo del anterior | Procesos fijos (CrewAI sequential, LangGraph) |
| **Concurrente** | Varios a la vez, se juntan las respuestas | Revisar lo mismo desde varios ángulos (P13) |
| **Mesa (group chat)** | Conversan por turnos hasta decidir | Decisiones con pros y contras (P8, P14) |
| **Traspaso (handoff)** | Uno pasa el caso al especialista | Atención al cliente, recepción (P10) |
| **Magentic** | Un jefe planifica, reparte y revisa avance | Tareas largas y ambiguas (P15) |

## Glosario de bolsillo

| Palabra | Qué es |
|---|---|
| **Agente** | IA que decide qué herramienta usar para cumplir un objetivo |
| **Herramienta** | Algo que el agente puede hacer: buscar, registrar, enviar |
| **MCP** | Enchufe estándar entre una IA y tus herramientas |
| **Orquestación** | Cómo se reparten el trabajo varios agentes |
| **Moderador** | Quien da la palabra en una mesa (regla fija o IA) |
| **max_rounds / Max Iterations** | Freno: máximo de vueltas |
| **Checkpointer** | Donde se guarda la memoria de una conversación (LangGraph) |
| **Traza** | El registro paso a paso de lo que hizo el agente |
| **Batería** | Las mismas preguntas de prueba, siempre, para comparar |
| **Inyección de prompt** | Texto ajeno que intenta dar órdenes a tu agente |
| **venv** | Caja aislada para las librerías de un proyecto Python |
| **.env** | Archivo con tus claves, que nunca se sube a GitHub |
