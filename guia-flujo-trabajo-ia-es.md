# Guía de flujo de trabajo con IA

*Cuatro técnicas de prompting que hacen las respuestas de la IA más claras, más fáciles de entender y más fáciles de aplicar — y el flujo de trabajo paso a paso que las une todas.*

Inspirada en técnicas compartidas por Andrej Karpathy. Escrita para usarse, no solo para leerse: cada técnica trae un prompt listo para copiar y pegar en cualquier asistente de IA.

---

## El cambio de mentalidad

La IA hace que construir cosas sea barato. Código, documentos, herramientas, explicaciones — todo se puede generar en minutos. Por eso la habilidad valiosa ya no es *hacer* la cosa a mano. La habilidad es:

1. **Dirigir** — decirle a la IA exactamente qué resultado quieres.
2. **Revisar** — verificar el resultado, detectar lo que está mal y pedir la corrección.

Piensa en cada resultado como una **herramienta personalizada y desechable**: hecha para un solo trabajo, se usa, y se bota o se guarda solo si se gana su lugar. Tú eres el director. La IA es el equipo.

---

## Técnica 1 — Inglés técnico simplificado

**Qué es:** ASD-STE100 es el estándar de escritura que se usa en los manuales aeroespaciales, donde una oración mal entendida puede costar vidas. Sus reglas obligan a la claridad: oraciones cortas, una idea por oración, palabras simples, voz activa, sin modismos. Aplicar cerca del 80% de esas reglas a las respuestas de la IA las hace mucho más claras sin perder el tono natural.

**Cuándo usarla:** explicaciones, instrucciones, notas de estudio, documentación, cualquier cosa que necesites entender a la primera lectura.

**Prompt para copiar y pegar:**

```text
Explica [TEMA] usando inglés técnico simplificado (estilo ASD-STE100):
- Oraciones cortas. Una idea por oración.
- Palabras simples y comunes. Sin modismos ni jerga.
- Voz activa.
- Define cada término técnico la primera vez que lo uses.
- Mantén un tono natural y amigable.
```

**Por qué funciona:** los modelos de IA por defecto escriben párrafos largos y densos. Las reglas STE actúan como un filtro — el mismo conocimiento sale en piezas pequeñas y fáciles de verificar.

---

## Técnica 2 — Diagramas en vez de muros de texto

**Qué es:** En vez de leer diez párrafos sobre cómo funciona un sistema, pide un diagrama. Una imagen muestra la estructura, el orden y las relaciones de un vistazo.

**Cuándo usarla:** sistemas, procesos, redes, líneas de tiempo, cualquier cosa con partes que se conectan.

**Prompts para copiar y pegar:**

```text
Dibuja un diagrama de [SISTEMA / PROCESO]. Muestra cada parte como una
caja con su nombre y dibuja flechas para indicar cómo fluyen los datos
o los pasos entre ellas.
Usa sintaxis Mermaid para poder verlo en cualquier lugar.
```

```text
Haz una tabla comparando [A] contra [B]: qué hace cada uno, cuándo
usarlo, una fortaleza y una debilidad.
```

**Por qué funciona:** tus ojos procesan la estructura más rápido que las oraciones. Un diagrama también expone los huecos — si la IA no puede dibujarlo con claridad, probablemente la explicación tampoco estaba clara.

---

## Técnica 3 — Páginas HTML interactivas (herramientas desechables)

**Qué es:** En vez de pedirle a la IA que *describa* una calculadora, un planificador o un registro, pídele que lo *construya* como una sola página HTML que puedas abrir en el navegador. Controles, botones, campos — una herramienta real, hecha con un solo prompt, para tu situación exacta.

**Cuándo usarla:** calculadoras, listas de verificación, planificadores, comparaciones, tarjetas de estudio, paneles, cualquier cosa que harías a mano o en una hoja de cálculo.

**Prompt para copiar y pegar:**

```text
Construye una sola página HTML autocontenida que [HAGA EL TRABAJO].
- Todo el CSS y JavaScript dentro del archivo, sin archivos externos.
- Campos para [VALORES QUE VOY A CAMBIAR].
- Muestra el resultado actualizándose en vivo al cambiar los valores.
- Diseño limpio y legible que funcione en el teléfono.
Dame el archivo completo, listo para guardar y abrir.
```

**Por qué funciona:** esta es la idea de la herramienta desechable en acción. La página no tiene que ser perfecta ni permanente. Tiene que responder tu pregunta hoy. Si resulta útil, la guardas y la mejoras. Si no, la borras y mañana construyes una mejor.

---

## Técnica 4 — Videos explicativos personalizados

**Qué es:** En vez de buscar un video que casi cubre tu tema, genera un explicativo corto hecho para tu pregunta exacta, tu nivel y tus ejemplos.

**Cuándo usarla:** aprender un concepto nuevo, repasar antes de un examen, entender un proceso que es más fácil ver que leer.

**Prompt para copiar y pegar (primero el guion):**

```text
Escribe el guion de un video explicativo de 2 minutos sobre [TEMA]
para un principiante.
- Una idea por escena. Numera las escenas.
- Para cada escena: la línea de narración y qué debe verse en pantalla.
- Usa una analogía de la vida diaria que recorra todo el video.
- Termina con un resumen de una oración que pueda memorizar.
```

Luego lleva el guion a una herramienta de video, o léelo en voz alta sobre diapositivas. Primero el guion, después lo visual — nunca al revés.

**Por qué funciona:** un video genérico le enseña a una audiencia genérica. Uno personalizado te enseña a *ti*, con tu analogía, a tu ritmo.

---

## El flujo de trabajo paso a paso

Junta las cuatro técnicas y obtienes un ciclo que puedes repetir:

### Paso 1 — Define el resultado
Antes de escribir el prompt, escribe una oración: *"Cuando esto termine, tendré ___ y lo usaré para ___."* Si no puedes completar esa oración, todavía no estás listo para el prompt.

### Paso 2 — Pide en lenguaje simplificado
Plantea el trabajo con las reglas de la Técnica 1. Oraciones cortas. Una idea por oración. Nombra el formato que quieres recibir: lista, tabla, diagrama, página, guion.

### Paso 3 — Pide la imagen
Para cualquier cosa con estructura, pide el diagrama o la tabla (Técnica 2) antes de la explicación larga. Primero mira la forma, después lee los detalles.

### Paso 4 — Construye la herramienta desechable
Si vas a repetir la tarea o cambiar los números, no te conformes con una respuesta de texto. Pide la página interactiva (Técnica 3). Un prompt, un archivo, una herramienta funcionando.

### Paso 5 — Revisa como un director
Compara el resultado con tu oración del Paso 1. Prueba la herramienta con números que ya conoces. Lee la explicación buscando la oración que no tiene sentido. Tu trabajo no es arreglarlo a mano — tu trabajo es *nombrar* lo que está mal y devolverlo.

### Paso 6 — Itera en pasos pequeños
Una corrección por mensaje. "El total sale mal cuando el envío es gratis — arregla solo eso." Las correcciones pequeñas y nombradas evitan que la IA rompa lo que ya funciona.

### Paso 7 — Guarda lo que se gana su lugar
Guarda los prompts que funcionaron. Guarda las herramientas que reutilizas. Borra el resto sin culpa — eran desechables por diseño. Con el tiempo, tus prompts guardados se convierten en tu manual personal.

---

## Resumen rápido

| Situación | Técnica | Pide |
|---|---|---|
| "No entiendo esto" | 1 — Lenguaje simplificado | Oraciones cortas, términos definidos |
| "¿Cómo encaja este sistema?" | 2 — Diagrama | Cajas con nombres y flechas |
| "Sigo calculando esto a mano" | 3 — Herramienta desechable | Una página HTML, valores en vivo |
| "Aprendo mejor viendo" | 4 — Video explicativo | Escenas numeradas, una analogía |
| "La respuesta está casi bien" | Ciclo de revisión | Una corrección nombrada por mensaje |

---

## Reglas de oro

1. **El resultado primero.** Una oración antes de cada prompt.
2. **El formato es parte del pedido.** Lista, tabla, diagrama, página, guion — di cuál.
3. **Correcciones pequeñas.** Una a la vez.
4. **Verifica con respuestas conocidas.** Prueba las herramientas con números que puedas comprobar.
5. **Desechable por defecto.** Guarda solo lo que se gana su lugar.
6. **Tú diriges, la IA construye.** Nunca aceptes el primer borrador como final — revísalo.
