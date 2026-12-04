# Ficha del Build con IA

## Equipo
ChispaLab

## Integrantes
- Dilan Garcia — 
- Steven Lerma — 
- Isabella Perez 

## App en PartyRock
https://partyrock.aws/u/digi26/MHTEkB6qK45l/ChispaLab

## Problema
Muchas personas tienen curiosidad, intereses variados y ganas de crear algo propio, pero se bloquean al momento de generar una idea. Solemos pensar dentro de nuestra propia área (lo que estudiamos, lo que trabajamos, lo que ya conocemos) y no vemos que muchas innovaciones nacen al conectar dos mundos que parecen no tener nada que ver, como una red de hongos y el tráfico de una ciudad.

Le pasa sobre todo a estudiantes, emprendedores y personas creativas **sin conocimientos técnicos** que buscan ideas para desarrollar. Las herramientas que combinan conocimientos suelen usar lenguaje de expertos y resultados difíciles de entender.

Lo que les ayudaría es una herramienta sencilla, en español y sin jerga, que les muestre conexiones sorprendentes entre sus temas y las convierta en ideas concretas con un primer paso que puedan dar esta misma semana.

## Cómo funciona
ChispaLab convierte varios temas que le interesan a la persona en ideas listas para desarrollar, en 3 pasos:

1. **La persona ingresa:** de 3 a 7 temas o conceptos (pueden ser muy distintos entre sí) y lo que le gustaría crear, resolver o descubrir.
2. **La IA trabaja en cadena**, y cada widget usa el resultado del anterior:
   - Explica cada tema con palabras simples y analogías de la vida diaria.
   - Encuentra 5 conexiones sorprendentes entre los temas, ordenadas de la más a la menos prometedora, evitando parecidos superficiales de palabras.
   - Genera 3 ideas originales con un ejemplo de uso real, un primer paso fácil, riesgos y cómo crecer.
   - La persona elige el número de una conexión (o escribe la suya) y la IA la explora a fondo.
3. **La persona recibe:** una explicación fácil de la conexión elegida, 3 cosas que puede comprobar, otros usos posibles, 3 pruebas pequeñas, un plan de 30 días y un resumen final para llevar.

Flujo de widgets: Conceptos + Objetivo → Análisis → Conexiones → Ideas → Elección → Exploración → Resumen.

## Prompts
Todos los widgets de IA están configurados para escribir en español, con frases cortas, sin jerga técnica y con analogías cotidianas.

### Widget "Bienvenido" (Texto estático)
```
Convierte tus temas favoritos en ideas nuevas. Solo necesitas 3 pasos: 1) Cuéntanos qué temas te interesan, 2) Mira qué conexiones sorprendentes encontramos, 3) Elige una idea y te ayudamos a empezar. ¡Todo se genera solo!
```

### Widget "Conceptos" (Entrada de usuario)
Etiqueta:
```
Paso 1: ¿Qué temas o ideas te interesan? (escribe entre 3 y 7, separados por comas)
```
Ayuda:
```
Pueden ser cosas muy distintas entre sí, eso es lo divertido. Ejemplo: hongos, tráfico, economía colaborativa, datos
```

### Widget "Objetivo" (Entrada de usuario)
Etiqueta:
```
¿Qué te gustaría crear, resolver o descubrir?
```
Ayuda:
```
Escríbelo con tus palabras. Ejemplo: Quiero crear una forma nueva de moverse por mi ciudad
```

### Widget "Analisis" (Generación de texto) — título visible: "Qué aprendimos de cada tema"
```
Usa @Conceptos y @Objetivo. Primero verifica que haya entre 3 y 7 conceptos. Si hay menos de 3 o más de 7, responde solo con un mensaje amable pidiendo corregir la lista y no generes nada más. Si es válido, para cada concepto escribe exactamente esto, en lenguaje simple y sin jerga:
**[Nombre del concepto]**
- En pocas palabras: qué es, en una frase.
- Cómo funciona: explícalo con una analogía de la vida diaria.
- Qué lo hace especial: 2 características clave.
- Cómo podría ayudar a tu objetivo: 1 frase concreta.
```

### Widget "Conexiones" (Generación de texto) — título visible: "Paso 2: Conexiones sorprendentes"
```
Usa @Conceptos, @Objetivo y @Analisis. Encuentra 5 conexiones sorprendentes entre los conceptos, evitando parecidos superficiales de palabras. Ordénalas de la más prometedora a la menos prometedora. Para cada una usa exactamente este formato:
**Conexión 1: [título corto y atractivo, máximo 8 palabras]**
- Qué conceptos se unen: [lista]
- La idea en simple: explica en 2 o 3 frases la relación de fondo, con una analogía cotidiana. No uses términos técnicos.
- Por qué sorprende: 1 frase.
- Nivel: ⭐ Muy original / 👍 Original / 🙂 Interesante
Al final agrega: 'Para el siguiente paso, elige el número de la conexión que más te llame la atención.'
```

### Widget "Ideas" (Generación de texto) — título visible: "Tres ideas que podrías desarrollar"
```
Usa @Objetivo, @Conexiones y @Analisis, priorizando las primeras conexiones. Genera 3 ideas originales y fáciles de entender. Para cada una usa exactamente este formato:
**💡 [Nombre atractivo de la idea]**
- Qué es: explícalo en 2 frases, como se lo contarías a un amigo.
- Cómo se vería en la vida real: un ejemplo corto con una persona usándola (por ejemplo, 'María abre la app y...').
- A quién ayuda: 1 frase.
- Tu primer paso fácil: una acción que se pueda hacer esta semana sin dinero ni conocimientos técnicos.
- Cómo crecer después: 2 o 3 pasos simples.
- Qué podría salir mal: 2 riesgos explicados sin jerga, cada uno con una posible solución.
- Nace de: Conexión [número y título].
```

### Widget "Eleccion" (Entrada de usuario)
Etiqueta:
```
Paso 3: ¿Qué conexión quieres explorar a fondo?
```
Ayuda:
```
Escribe solo el número (1, 2, 3, 4 o 5). Si lo dejas vacío, exploraremos la más prometedora. También puedes escribir tu propia idea con tus palabras.
```

### Widget "Exploracion" (Generación de texto) — título visible: "Profundicemos en tu conexión"
```
Usa @Eleccion, @Conexiones, @Analisis, @Ideas y @Objetivo. Si @Eleccion está vacía, usa la Conexión 1. Si trae un número, busca esa conexión en @Conexiones. Si trae un texto propio, úsalo tal cual. Responde en lenguaje simple con estas secciones:
1. 🔍 La idea explicada fácil: qué pasa realmente, con una analogía cotidiana (máximo 6 líneas).
2. 🤔 Tres cosas que podrías comprobar: formula 3 suposiciones como preguntas simples (ejemplo: '¿La gente usaría esto si...?'). No uses términos como hipótesis o variables.
3. 🌍 Otros usos posibles: 4 áreas distintas donde esta idea también funcionaría, con un ejemplo de una línea cada una.
4. 🧪 Tres pruebas pequeñas para empezar: para cada una indica qué hacer paso a paso, qué necesitas (que sea barato y accesible), cuánto tiempo toma y cómo sabrás que funcionó.
5. 🚀 Tu plan de 30 días: 4 semanas, con una acción concreta por semana.
```

### Widget "Resumen" (Generación de texto) — título visible: "Tu resumen para llevar"
```
Usa @Objetivo, @Ideas y @Exploracion. Escribe un resumen de máximo 10 líneas con: tu objetivo, la mejor idea, por qué vale la pena y las 3 primeras acciones a realizar. Cierra con una frase motivadora.
```

## Cómo probarla
1. Abre la app: https://partyrock.aws/u/digi26/MHTEkB6qK45l/ChispaLab
2. En **Conceptos**, copia y pega:
   ```
   hongos, tráfico urbano, IA, tickets, economía
   ```
3. En **Objetivo**, copia y pega:
   ```
   Quiero crear una forma nueva de moverse por mi ciudad
   ```
4. Espera a que se generen solos los resultados de Análisis, Conexiones e Ideas.
5. En **Eleccion**, escribe `1` (o déjalo vacío para explorar la conexión más prometedora).
6. Revisa la Exploración y el Resumen final.

**Qué debería salir:**
- Una explicación sencilla de cada tema, con analogías de la vida diaria.
- 5 conexiones con título corto y nivel de originalidad (⭐ 👍 🙂).
- 3 ideas con un ejemplo de uso y un primer paso fácil. Por ejemplo, con estos datos la app propuso **RedVital: La Ciudad que Respira Tráfico**, un sistema de semáforos que se ajusta solo, inspirado en cómo los hongos reparten nutrientes, y **Boletos Vivos**, tickets de transporte cuyo precio cambia según la demanda.
- Una exploración a fondo con cosas por comprobar, otros usos, 3 pruebas pequeñas y un plan de 30 días.
- Un resumen final de máximo 10 líneas.

Si se escriben menos de 3 o más de 7 conceptos, la app pide amablemente corregir la lista.

## Capturas
![Entrada de conceptos de la app](capturas/entrada-conceptos.png)

![Ideas a desarrollar generadas por la app](capturas/ideas-a-desarrollar.png)

## Siguiente paso
Agregar un botón o widget **"Hazlo más extraño"**: si la persona no queda satisfecha con las conexiones, la IA buscaría relaciones todavía menos evidentes entre sus temas, manteniendo la coherencia lógica y explicando el porqué. Así podría explorar varias veces con los mismos conceptos y descubrir ideas que no esperaba.
