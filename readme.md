# Guía maestra de Prompt Engineering

Una guía práctica para pasar de "pedir cosas" a "diseñar instrucciones". El objetivo no es memorizar trucos, sino entender *por qué* funciona un prompt para que puedas construir el tuyo ante cualquier tarea.

---

## 1. El framework: de la intención al prompt

La mayoría de la gente escribe el prompt que tiene en la cabeza. El experto hace el camino inverso: parte del **output** que quiere y reconstruye hacia atrás qué instrucción lo produce.

**Paso 1 — Define el resultado, no la tarea.**
No empieces con "quiero un correo". Empieza con "quiero un correo de 4 párrafos, tono cordial pero firme, que consiga que el cliente pague antes del viernes sin sonar amenazante". El resultado deseado es tu brújula; todo lo demás se deriva de él.

**Paso 2 — Identifica qué información le falta al modelo.**
El modelo no conoce tu contexto. ¿Quién es el receptor? ¿Qué pasó antes? ¿Qué tono usas normalmente? Cada hueco que no llenes, el modelo lo rellena con un promedio genérico. Lista lo que solo tú sabes.

**Paso 3 — Asigna un rol y un punto de vista.**
Decirle al modelo desde qué perspectiva responder cambia qué conocimiento prioriza y qué nivel de detalle asume. "Explícame esto" y "Explícame esto como lo haría un profesor de secundaria a un alumno de 15 años" producen respuestas muy distintas.

**Paso 4 — Especifica el formato exacto.**
Tabla, lista numerada, JSON, ensayo, bullets de máximo una línea. Si no lo dices, el modelo elige por ti, y rara vez elige lo que necesitas.

**Paso 5 — Pon restricciones y criterios de éxito.**
Longitud, qué evitar, qué incluir obligatoriamente, el tono. Las restricciones no limitan la calidad: la enfocan.

**Paso 6 — Itera.** El primer prompt casi nunca es el final. Lee la respuesta, detecta qué falló y corrige el prompt, no la respuesta (más sobre esto en la sección 5).

---

## 2. La estructura universal

Esta plantilla funciona para casi cualquier tarea. No siempre necesitas los seis bloques, pero conviene tenerlos en mente y descartar conscientemente los que sobran:

```
[ROL]        Quién es el modelo y desde qué experiencia responde.
[CONTEXTO]   La situación, el trasfondo, quién leerá el resultado.
[TAREA]      La instrucción concreta, en verbo de acción y específica.
[FORMATO]    Cómo debe verse el output exactamente.
[RESTRICCIONES] Qué incluir, qué evitar, longitud, tono.
[EJEMPLO]    (Opcional pero potente) Una muestra del resultado ideal.
```

Ejemplo aplicado:

```
ROL: Eres un copywriter especializado en email marketing B2B.
CONTEXTO: Vendemos un software de facturación a pymes. El lead descargó
nuestro ebook hace 3 días pero no ha respondido. No queremos sonar agresivos.
TAREA: Escribe un email de seguimiento que reactive la conversación.
FORMATO: Asunto + cuerpo de máximo 120 palabras. Una sola llamada a la acción.
RESTRICCIONES: Tono cercano, sin jerga de ventas, sin la palabra "oferta".
Termina con una pregunta abierta.
EJEMPLO DE TONO: "Vi que echaste un ojo a X, y me quedé pensando en..."
```

El bloque de **ejemplo** (técnica conocida como *few-shot*) es el más infrautilizado y el que más mejora los resultados: mostrar un ejemplo del output ideal comunica más que tres párrafos de descripción.

---

## 3. Los 5 errores que comete casi todo el mundo

**Error 1 — Ser vago y esperar especificidad.**
"Hazme un plan de marketing" devuelve genéricos porque la pregunta es genérica. El modelo iguala tu nivel de concreción. Si tú no concretas, él tampoco.

**Error 2 — No dar contexto y luego frustrarse con respuestas genéricas.**
El modelo no sabe nada de tu negocio, tu público o tu historia previa salvo lo que escribas. Asumir que "ya debería entenderlo" es la causa número uno de malas respuestas.

**Error 3 — Meter cinco peticiones distintas en un solo prompt.**
"Resume esto, tradúcelo, mejóralo y dame ideas relacionadas" diluye la atención del modelo y degrada cada parte. Separa tareas complejas en pasos o en mensajes distintos.

**Error 4 — No especificar el formato y aceptar lo que salga.**
Si no pides estructura, recibes un muro de texto. Decir "en una tabla de 3 columnas" o "máximo 5 bullets" transforma la utilidad del resultado.

**Error 5 — Rendirse tras el primer intento en vez de iterar.**
La gente trata el prompt como una pregunta de Google: una y se acabó. El experto lo trata como una conversación de ajuste. La segunda y tercera ronda es donde está el 80% del valor.

Error extra muy común: **pedir que "no" haga algo sin decir qué hacer en su lugar.** "No seas formal" es débil; "usa un tono conversacional, como si hablaras con un colega" es fuerte. Dirige hacia, no solo lejos de.

---

## 4. Variables y placeholders: prompts reutilizables

Cuando repites una tarea cambiando solo algunos datos, conviértela en una **plantilla con variables**. Marca lo que cambia con corchetes (o llaves, dobles corchetes, lo que prefieras siempre que sea consistente):

```
Eres un experto en [DISCIPLINA]. Explica el concepto de [TEMA]
a una persona con nivel [NIVEL: principiante/intermedio/avanzado].
Usa una analogía del mundo de [DOMINIO FAMILIAR PARA EL LECTOR].
Longitud: [N] palabras. Termina con [N] preguntas para autoevaluación.
```

Ahora solo rellenas los huecos:
- `[DISCIPLINA]` = física, `[TEMA]` = entropía, `[NIVEL]` = principiante, `[DOMINIO FAMILIAR]` = cocina, `[N]` = 200 / 3.

Ventajas:
- **Consistencia**: todos tus outputs siguen el mismo estándar.
- **Velocidad**: dejas de reescribir desde cero.
- **Escalabilidad**: puedes documentar tus mejores plantillas como un activo reutilizable.

Truco avanzado: añade un bloque de **valores por defecto** para no tener que rellenar todo cada vez: "Si no especifico nivel, asume intermedio. Si no especifico longitud, usa 150 palabras."

---

## 5. Iteración progresiva: mejorar cualquier respuesta

La clave mental: **no corrijas la respuesta, corrige el prompt.** Una respuesta editada a mano se pierde; un prompt mejorado sirve para siempre.

Un ciclo de iteración efectivo:

**Ronda 1 — Borrador.** Lanza tu mejor prompt y observa qué falla, sin juzgar todavía.

**Ronda 2 — Diagnóstico dirigido.** En lugar de "no me gusta, hazlo otra vez", señala con precisión: *"El tono es demasiado corporativo. Hazlo más cercano y reduce los tecnicismos a la mitad."* Cada instrucción ataca un defecto concreto.

**Ronda 3 — Refinamiento por capas.** Una vez bien el fondo, pule la forma: *"Bien. Ahora acorta el segundo párrafo y reemplaza el cierre por una pregunta."*

Técnicas que aceleran la iteración:

- **Pedir alternativas**: "Dame 3 versiones con tonos distintos" te deja elegir en vez de adivinar.
- **Auto-crítica**: "Critica tu propia respuesta como lo haría un editor exigente y luego reescríbela." El modelo suele mejorar al evaluarse.
- **Pensamiento paso a paso**: para tareas de razonamiento, "piensa paso a paso antes de dar la respuesta final" reduce errores notablemente.
- **Anclar lo bueno**: cuando algo te gustó, dilo explícitamente: "Mantén el tono del párrafo 1, cambia solo el resto." Si no, el modelo puede empeorar lo que ya estaba bien.

---

## 6. Combinar rol + contexto + formato + restricciones

El prompt potente no usa estas piezas por separado, las **integra en capas** que se refuerzan. Ejemplo completo de una tarea real:

```
ROL: Actúa como un analista financiero senior con 15 años en banca de
inversión, acostumbrado a explicar a directivos sin formación técnica.

CONTEXTO: Soy fundador de una startup SaaS. Tengo los números del último
trimestre (los pego abajo) y debo presentarlos al consejo el lunes. El
consejo es escéptico y odia el relleno.

TAREA: Analiza estos datos y dime las 3 conclusiones que un inversor
exigente sacaría, incluidas las incómodas.

FORMATO: Para cada conclusión: un titular en negrita (máx 8 palabras),
2 frases de explicación y 1 acción recomendada.

RESTRICCIONES: Sin jerga innecesaria. Si los datos no soportan una
afirmación, dilo en vez de inventar. Máximo 200 palabras en total.
Prioriza lo accionable sobre lo descriptivo.

[DATOS]
...
```

Cada capa hace un trabajo: el **rol** fija el nivel de análisis, el **contexto** afina el público y el tono, la **tarea** evita ambigüedad, el **formato** garantiza que sea presentable, y las **restricciones** previenen los dos fallos típicos (relleno e invención). Juntas, el resultado es predecible y útil. Por separado, es lotería.

---

## 7. Diez ejercicios para entrenar (de fácil a difícil)

Para cada uno: intenta tu versión *antes* de leer la solución. El aprendizaje está en comparar tu intento con la solución, no en leerla.

### Ejercicio 1 — Especificidad básica
**Reto:** Transforma "escríbeme un tweet sobre productividad" en un prompt que produzca un tweet usable.
**Solución ideal:**
> "Escribe un tweet (máx 280 caracteres) sobre productividad dirigido a freelancers. Tono motivador pero sin clichés. Incluye una idea contraintuitiva y termina con una frase memorable. Sin hashtags."

*Por qué funciona:* añade público, longitud, tono, un requisito de originalidad ("contraintuitiva") y restricciones de formato.

### Ejercicio 2 — Asignar un rol
**Reto:** Consigue una explicación de "qué es una API" adecuada para tu abuela.
**Solución ideal:**
> "Eres un profesor paciente que explica tecnología a personas mayores sin conocimientos técnicos. Explica qué es una API usando una analogía cotidiana (como un camarero en un restaurante). Máximo 100 palabras, sin ningún término técnico sin explicar."

*Por qué funciona:* el rol + la analogía obligada + la restricción de jerga garantizan accesibilidad.

### Ejercicio 3 — Controlar el formato
**Reto:** Pide una comparación entre té y café que sea fácil de escanear.
**Solución ideal:**
> "Compara té y café en una tabla de 3 columnas: Criterio | Té | Café. Incluye 5 filas: cafeína, efecto en el sueño, antioxidantes, coste medio, y sabor. Una frase corta por celda."

*Por qué funciona:* define la estructura exacta (columnas, filas, longitud de celda), eliminando ambigüedad.

### Ejercicio 4 — Few-shot (enseñar con ejemplo)
**Reto:** Haz que el modelo reescriba títulos aburridos al estilo que tú quieres.
**Solución ideal:**
> "Reescribe títulos para hacerlos más atractivos. Sigue este estilo:
> Aburrido: 'Consejos para ahorrar' → Mejor: 'El error de ahorro que te cuesta 1.000€ al año'
> Aburrido: 'Cómo dormir mejor' → Mejor: 'Por qué te despiertas cansado (y la solución de 2 minutos)'
> Ahora reescribe: 'Guía de inversión para principiantes'."

*Por qué funciona:* dos ejemplos comunican el patrón (problema + cifra/intriga) mejor que cualquier descripción.

### Ejercicio 5 — Restricciones de longitud y tono combinadas
**Reto:** Una respuesta a una reseña negativa de un cliente.
**Solución ideal:**
> "Eres el responsable de atención al cliente de un restaurante. Un cliente dejó una reseña de 2 estrellas quejándose de espera larga. Responde públicamente: máximo 80 palabras, tono empático y profesional, reconoce el problema sin excusas, ofrece una solución concreta, e invítalo a volver. No suenes robótico ni copies plantillas genéricas."

*Por qué funciona:* combina rol, contexto, formato, tono y varias restricciones de contenido en un objetivo claro.

### Ejercicio 6 — Razonamiento paso a paso
**Reto:** Resolver un problema de lógica sin que el modelo se precipite.
**Solución ideal:**
> "Un bate y una pelota cuestan 1,10€ en total. El bate cuesta 1€ más que la pelota. ¿Cuánto cuesta la pelota? Piensa paso a paso, plantea la ecuación, resuélvela, y verifica el resultado antes de dar la respuesta final."

*Por qué funciona:* forzar el proceso ("plantea la ecuación", "verifica") evita la respuesta intuitiva incorrecta (0,10€; la correcta es 0,05€).

### Ejercicio 7 — Plantilla con variables
**Reto:** Crea un prompt reutilizable para generar descripciones de producto.
**Solución ideal:**
> "Eres un copywriter de e-commerce. Escribe una descripción de producto para [PRODUCTO], dirigida a [PÚBLICO]. Destaca [N] beneficios clave (no características). Tono [TONO]. Longitud [N] palabras. Termina con una llamada a la acción que genere urgencia sin sonar agresiva. Si no especifico tono, usa 'cercano y confiable'."

*Por qué funciona:* es un activo reutilizable; solo cambias las variables y mantienes la calidad.

### Ejercicio 8 — Auto-crítica e iteración
**Reto:** Conseguir un eslogan de marca de calidad alta en un solo prompt.
**Solución ideal:**
> "Genera 5 eslóganes para una marca de zapatillas sostenibles dirigida a runners urbanos. Luego, evalúa cada uno con una nota del 1 al 10 según originalidad, claridad y memorabilidad, explicando la nota. Finalmente, toma el mejor y crea 2 variaciones aún más pulidas."

*Por qué funciona:* integra generación, evaluación crítica y refinamiento en un solo flujo, simulando varias rondas de iteración.

### Ejercicio 9 — Combinar todas las capas en una tarea ambigua
**Reto:** Convertir una idea difusa ("ayúdame con mi presentación") en un prompt que entregue valor real.
**Solución ideal:**
> "Eres un experto en storytelling para presentaciones tipo TED. Estoy preparando una charla de 10 minutos para inversores sobre mi app de salud mental. Mi problema: tengo muchos datos pero la historia no engancha. Tarea: propón una estructura narrativa de 5 actos para la charla, indicando para cada acto su objetivo emocional, el mensaje clave y un ejemplo de frase de apertura. Formato: tabla. Restricción: prioriza la conexión emocional sobre los datos; los números deben servir a la historia, no al revés."

*Por qué funciona:* parte de una petición vaga y la convierte en un encargo con rol, contexto, problema explícito, tarea estructurada, formato y filosofía rectora.

### Ejercicio 10 — Prompt de sistema complejo (nivel experto)
**Reto:** Diseña un prompt que convierta al modelo en una herramienta consistente y reutilizable: un "evaluador de ideas de negocio".
**Solución ideal:**
> "Actúa como un comité de inversión formado por tres perspectivas que debes representar por separado: un inversor optimista, un escéptico financiero y un experto en mercado. Cuando te dé una idea de negocio, evalúala así:
> 1. Cada perspectiva da su veredicto en 2-3 frases, sin endulzar.
> 2. Asignan conjuntamente una puntuación de viabilidad del 1 al 10.
> 3. Listan las 3 preguntas que el fundador DEBE responder antes de avanzar.
> 4. Cierras con un veredicto sintetizado: 'Seguir', 'Pivotar' o 'Abandonar', justificado en una frase.
> Reglas: sé brutalmente honesto, nunca inventes datos de mercado (si no los sabes, dilo), y mantén exactamente este formato en cada evaluación.
> Confirma que entiendes y espera mi primera idea."

*Por qué funciona:* crea un sistema con múltiples roles internos, un proceso fijo, formato estricto, salvaguardas contra la invención y un disparador conversacional. Es la diferencia entre pedir una respuesta y construir una herramienta.

---

## Resumen en una frase

Un prompt experto no es una pregunta mejor escrita: es el **diseño de las condiciones** bajo las cuales el modelo no tiene más opción que darte lo que necesitas. Define el resultado, llena los huecos de contexto, estructura la salida, pon límites, y itera. El resto es práctica.
