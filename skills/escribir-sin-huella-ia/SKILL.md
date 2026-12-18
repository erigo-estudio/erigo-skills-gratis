---
name: escribir-sin-huella-ia
description: Reescribe o genera texto en español que no suene a IA, quitando los marcadores que delatan a un modelo — adjetivación evaluativa vacía ("crucial", "robusto", "transformador"), metáfora muerta y calcos ("jugar un papel", "punto de inflexión"), anuncios de estructura huecos ("cabe destacar que"), sicofancia, falso equilibrio y cierres con pregunta retórica o proyección vaga. Úsala cuando haya que escribir copy, artículos, fichas de producto, correos o guiones que van a leer personas, o cuando el usuario diga que un texto "suena a ChatGPT", "suena a IA" o "es muy genérico".
---

# Escribir sin huella de IA

Los modelos escriben con tics reconocibles. Esta skill los quita. **No es una herramienta
antidetección** — eso no funciona (§ Lo que no funciona) — es una guía de estilo apoyada en
la evidencia de qué reglas mejoran la prosa en español y cuáles la empeoran.

## Las cuatro reglas que más valen

### 1. Fuera la adjetivación evaluativa vacía
*clave, crucial, esencial, potente, robusto, fascinante, innegable, transformador, invaluable, revolucionario.*

**Prueba operativa: si el adjetivo no cambia el valor de verdad de la frase, sobra.**
"Un resultado crucial" no dice nada que no diga "un resultado". "Un resultado que invalida la
hipótesis previa" sí.

### 2. Fuera la metáfora lexicalizada muerta — y ojo con los calcos
*piedra angular, hoja de ruta, punto de inflexión, papel fundamental, en el corazón de,
abrir puertas, marcar un antes y un después, sentar las bases, un mundo de posibilidades.*

Varias son calcos del inglés o el francés: **"jugar un papel"** es *play a role* / *jouer un
rôle*; en español una función **se desempeña**. "Punto de inflexión" es un tecnicismo
matemático gastado por el uso metafórico.

### 3. Nada de sicofancia ni de falso equilibrio
Es la regla más valiosa y **es de contenido, no de estilo**. El "por un lado… por otro lado"
automático presenta como equiprobables posiciones con soporte empírico muy distinto.

Cuidado con la ejecución: prohibir la simetría **no** es prohibir matizar. Es prohibir *fingir*
que no tienes una conclusión.

### 4. No abras con definición ni contexto histórico
Por defecto, entra directo. El lector que busca la respuesta no necesita "Desde tiempos
inmemoriales…". **Es una heurística, no una ley**: en texto didáctico o para lector no experto,
la definición inicial es funcional.

## Las tres que hay que aplicar con condición

### 5. Hedging: calibrar, no eliminar
Suprimir la atenuación por defecto produce **sobreconfianza**, que es el fallo peor. La
atenuación es una función retórica necesaria. Lo correcto es sustituir el hedge vago por
incertidumbre cuantificada:

- ❌ "Podría considerarse que en cierta medida influye" — hedge vacío.
- ❌ "Influye" — sobreconfianza.
- ✅ "Influye; el efecto es de ~15 % en el único estudio que lo midió, con muestra pequeña."

### 6. Metadiscurso: distingue dos cosas que casi todos confunden
- **Conectores lógicos** (*sin embargo, por tanto, aunque, en cambio*): **consérvalos**. El
  español tolera peor que el inglés la yuxtaposición sin conector. Quitarlos por regla produce
  prosa entrecortada y anglicada: es un tic de traducción, no de calidad.
- **Anuncios de estructura y realces huecos** (*cabe destacar que, es importante señalar que,
  vale la pena mencionar*): **fuera casi siempre**, porque escribir la frase ya la destaca.
  En textos largos, "en resumen" sí cumple función de navegación.

### 7. Cierres: mata la pregunta retórica, no la síntesis
Ruido puro: la pregunta retórica final y la proyección genérica ("el tiempo dirá", "sin duda
seguiremos viendo avances"). Pero **prohibir la síntesis** en texto técnico largo perjudica la
comprensión. La síntesis mala repite; la buena añade el juicio que solo cabe tras el desarrollo.

## Lo que sí delata en español y casi nadie lista

- **Sintaxis anglicada**: posesivos redundantes ("levantó su mano"), orden SVO rígido, gerundio
  de posterioridad ("cayó, muriendo al instante").
- **Pasiva perifrástica** donde el español pide impersonal con *se*: "fue analizado por el
  equipo" → "se analizó".
- **Guion largo al estilo inglés** — el español usa coma, paréntesis o dos puntos.
- **Abuso de "poder + infinitivo"** y de los verbos comodín *permitir, proporcionar, facilitar*.
- **Desnominalización**: recupera el verbo de todo sustantivo en *-ción, -miento, -idad*.
  "La realización de X" → "hacer X".
- **No cambies de sinónimo por no repetir.** La repetición léxica es cohesión legítima; la
  sinonimia forzada delata corrección automática.

## Pasada de verificación final

Relee el borrador con cuatro preguntas, y borra lo que no las pase:
- ¿Si quito esta frase, el lector pierde algo? Si no, fuera.
- ¿Los elementos de esta lista dicen cosas distintas? Si son intercambiables, fuera (ver mito ⑨).
- ¿Esto ya estaba dicho más arriba con otras palabras? Fuera.
- ¿Esta frase solo anuncia que lo siguiente es importante? Fuera; que lo demuestre.

## Lo que NO funciona (y por qué) — tres mitos muy repetidos

**⑧ "Busca alta perplejidad, elige la palabra menos predecible."**
Mito y activamente dañino. Maximizar la improbabilidad léxica es sinónimo de rebuscamiento:
sinónimos raros y giros insólitos. Ninguna tradición estilística lo recomienda; recomiendan la
palabra exacta, que suele ser la común. Además, como instrucción a un modelo es inejecutable:
el muestreo se controla con `temperature`/`top_p`, no desde el prompt.

**⑨ "Prohíbe el tricolon (enumeraciones de tres)."**
Mito por sobregeneralización. El tricolon tiene soporte empírico: en contextos persuasivos el
número óptimo de afirmaciones positivas es exactamente tres, y a partir de la cuarta se activa
el escepticismo del lector (Shu & Carlson, *Journal of Marketing*, 2014). Lo que delata a la IA
no es el tricolon sino el **tricolon decorativo**: tres adjetivos intercambiables que no aportan
información distinta. "Veni, vidi, vici" no sobra; "una solución robusta, escalable y
transformadora" sobra entera.

**⑩ "Varía la longitud de frase para tener burstiness alta."**
Mito metricista. Que la buena prosa varíe el ritmo es cierto; optimizar la *distribución
estadística* de longitudes es cargo cult. El óptimo de legibilidad ronda las **15-20 palabras
de media** y la comprensión se desploma por encima de ~43. La variación debe seguir a la
**estructura del argumento** —frase corta para el golpe, larga para la cadena causal—, no a un
objetivo de varianza. Perseguirla produce el tic contrario: frases cortas gratuitas
intercaladas. Como esta. Que no aportan nada.

## Sobre los detectores de IA — léelo antes de usar esto para eso

- **Perplejidad y burstiness ya no son el mecanismo** de los detectores comerciales líderes
  desde otoño de 2023. GPTZero lo dice en su propia web: usa una arquitectura de aprendizaje
  profundo que *no* usa perplejidad directamente.
- Aplicar una lista de tics estilísticos **no evade nada**: contra ese tipo exacto de
  instrucciones, Pangram 4 reporta un 0,34 % de falsos negativos (sigue detectando ~99,6 %).
- **El problema real de los detectores no es que se evadan, es que acusan a inocentes**, con
  sesgo documentado contra hablantes no nativos. El clasificador de OpenAI se retiró en julio
  de 2023 por baja precisión: acertaba el 26 % del texto IA y marcaba como IA el 9 % del
  humano.
- Una marca de agua (SynthID, *Nature* 2024) no responde "¿es IA?" sino "¿salió de *este*
  modelo?", y por construcción no puede acusar a un humano en falso. Es categorialmente
  distinta de un detector.

**Conclusión operativa:** usa esta skill para escribir mejor. Si el objetivo es pasar un
detector, ninguna instrucción de estilo lo consigue de forma fiable, y perseguirlo empeora
el texto.

## Cuándo NO aplicarla

En documentación técnica, READMEs y código, "en primer lugar" y las listas de tres son
claridad, no relleno. Esto es para prosa que leen personas y que compite por atención.

## Prompt para usar fuera de Claude Code

`references/prompt-para-pegar.md` resume estas reglas en un prompt listo para copiar en
cualquier modelo. Ya incorpora las correcciones de esta skill: no pide perplejidad alta, no
prohíbe las enumeraciones de tres y no persigue variar la longitud de frase por sistema.
