# Empezar bien

Antes de construir: ordena tu proyecto, tu carpeta y tus claves. Hazlos una sola vez.

[← Volver al índice](../README.md)

| Bloque | Qué hace | Nivel |
|---|---|---|
| [A0.1 · Diagnóstico de mi proyecto](#a01-diagnóstico-de-mi-proyecto) | Saber qué bloques de este banco te sirven | ⭐ |
| [A0.2 · El mapa de mi sistema](#a02-el-mapa-de-mi-sistema) | Ver en un dibujo qué llama a qué antes de construir | ⭐ |
| [A0.3 · Carpeta Python lista](#a03-carpeta-python-lista) | Preparar una carpeta para cualquier bloque de código | ⭐ |
| [A0.4 · Mis claves en orden](#a04-mis-claves-en-orden) | Tener todas las claves seguras y en un solo sitio | ⭐ |
| [A0.5 · Mi proyecto a GitHub (privado)](#a05-mi-proyecto-a-github-privado) | Guardar versiones y poder volver atrás | ⭐⭐ |

---

## A0.1 Diagnóstico de mi proyecto

**Sirve para:** Saber qué bloques de este banco te sirven · Nivel ⭐

```text
Eres mi tutor de AI Engineering. Mi proyecto es: [DESCRÍBELO EN 3 FRASES].
Hoy tengo funcionando: [QUÉ YA FUNCIONA]. Me falta: [QUÉ QUIERO LOGRAR].
Te paso el índice de mi banco de recursos: [PEGA LA TABLA DEL ÍNDICE].
1. Dime los 5 bloques que más me sirven, en orden, con 1 línea de por qué.
2. Dime 3 bloques que NO necesito todavía.
3. Propón una ruta de 3 semanas (un objetivo por semana).
No inventes bloques que no estén en el índice.
```

✅ **Salió bien si:** Tienes 5 bloques elegidos y una ruta con 3 objetivos.  
⚠️ **Si falla:** Si te propone de todo: pídele «solo 5, los más importantes».

---

## A0.2 El mapa de mi sistema

**Sirve para:** Ver en un dibujo qué llama a qué antes de construir · Nivel ⭐

```text
Mi proyecto es [DESCRÍBELO]. Las piezas que tengo o quiero son: [LISTA: n8n,
agente, tabla, Telegram, Python...].
Dibújame el sistema en texto (cajas y flechas), de izquierda a derecha:
qué entra, qué decide, qué herramientas usa, dónde se guarda, qué sale.
Marca con (!) cada punto donde algo puede fallar o donde hay una clave.
Después, explícame el recorrido de 1 caso real paso a paso.
```

✅ **Salió bien si:** Puedes explicar tu sistema en 30 segundos mirando el dibujo.  
⚠️ **Si falla:** Si sale enorme: «hazlo con máximo 7 cajas».

---

## A0.3 Carpeta Python lista

**Sirve para:** Preparar una carpeta para cualquier bloque de código · Nivel ⭐

```text
Prepara conmigo una carpeta llamada [NOMBRE] para un proyecto de agentes en
Python. Soy principiante y uso [Windows / Mac]. Paso a paso, con el texto
exacto para la terminal de VS Code:
1. Crear la carpeta y abrirla en VS Code.
2. Crear el entorno virtual venv y activarlo (y qué hacer si PowerShell no me deja).
3. Instalar: [LISTA DE LIBRERÍAS DEL BLOQUE QUE VOY A USAR] y python-dotenv.
4. Crear .env con las líneas vacías GROQ_API_KEY=, MCP_URL=, MCP_TOKEN=, MODELO=.
5. Crear .gitignore con .env y venv.
6. Un comando para comprobar que todo quedó instalado y qué debería ver.
No me pidas mis claves: yo las escribo a mano en el .env.
```

✅ **Salió bien si:** La terminal muestra (venv) al inicio y el comando de prueba no da error.  
⚠️ **Si falla:** «No se reconoce python»: reinstala Python marcando «Add to PATH».

---

## A0.4 Mis claves en orden

**Sirve para:** Tener todas las claves seguras y en un solo sitio · Nivel ⭐

```text
Ayúdame a ordenar mis claves de API sin que nunca las veas.
Tengo cuentas en: [Groq / Google AI Studio / OpenRouter / Supabase / otras].
1. Dime dónde se crea cada clave (menú exacto) y qué permisos darle (el mínimo).
2. Hazme una plantilla de .env con el nombre de cada variable, vacía.
3. Explícame cómo cargarlas en n8n (credenciales) y en Python (python-dotenv).
4. Dime qué hago si una clave se filtra (paso a paso).
```

✅ **Salió bien si:** Tienes un .env de plantilla y cada clave tiene nombre fijo.  
⚠️ **Si falla:** Si una clave aparece en GitHub: bórrala en el proveedor YA y crea otra.

---

## A0.5 Mi proyecto a GitHub (privado)

**Sirve para:** Guardar versiones y poder volver atrás · Nivel ⭐⭐

```text
Quiero subir mi carpeta [NOMBRE] a un repositorio PRIVADO de GitHub. Soy
principiante, uso [Windows / Mac] y VS Code.
1. Revisa primero que .gitignore tenga .env, venv y __pycache__.
2. Pasos para crear el repo privado y subirlo (desde VS Code, sin terminal si se puede).
3. Cómo crear una rama «experimento» para probar cosas sin romper lo que funciona.
4. Cómo volver a la versión anterior si rompo algo.
5. Un README de 10 líneas: qué hace, cómo se instala, cómo se prueba.
```

✅ **Salió bien si:** En GitHub ves tus archivos, pero NO el .env.  
⚠️ **Si falla:** Si subiste el .env: cambia TODAS las claves y bórralo del historial (pídeselo a tu IA).
