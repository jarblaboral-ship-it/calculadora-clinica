# CLAUDE.md — Calculadora de scores clínicos

Este archivo son las instrucciones fijas del proyecto. Léelo al empezar cada sesión y respétalo sin que haga falta repetirlo.

## Qué es este proyecto

Una calculadora de scores clínicos de Medicina Interna en **un único archivo HTML**, pensada para abrirse en el **móvil, a pie de cama en la planta**. Debe ser rápida, sin instalación y funcionar sin conexión.

El autor es residente de Medicina Interna (España). No es programador: describe lo que quiere en lenguaje natural. Explica tus decisiones en términos claros, no en jerga técnica.

## Cómo quiero que trabajes (importante)

- **Antes de cambiar nada, propón el plan** (Plan Mode): qué vas a tocar y por qué. Espera mi visto bueno antes de escribir código.
- Trabaja en pasos pequeños y verificables. Después de cada bloque funcional, propón un **commit** con un mensaje claro en español.
- No añadas funciones que no haya pedido. Si detectas algo que mejoraría, propónmelo primero; no lo implementes por tu cuenta.
- Si una fórmula o un punto de corte no lo tienes claro al 100 %, **dilo y márcalo como "a verificar"**. Nunca inventes un valor para rellenar el hueco.

## Restricciones técnicas (no negociables)

- **Un solo archivo `.html`**, autocontenido: HTML, CSS y JavaScript en el mismo fichero.
- **Sin dependencias externas**: nada de CDN, frameworks ni librerías. JavaScript puro (vanilla). Debe funcionar abriendo el archivo directamente, incluso sin internet.
- **Sin almacenamiento de datos**: no uses `localStorage`, `sessionStorage`, ni envíes nada a ningún servidor. Todos los cálculos ocurren en memoria, en el propio dispositivo.
- **Interfaz en español**, diseño *mobile-first*: botones y campos grandes, legible con una mano, buen contraste. Debe verse bien en pantalla de móvil.
- Navegación cómoda: al haber varios scores, organízalos por áreas (respiratorio, trombosis/cardiovascular, hepático, comorbilidad, gravedad) con un menú o pestañas para encontrarlos rápido.
- Código ordenado y comentado en español, de forma que otra persona (o yo dentro de seis meses) entienda cada score.

## Scores a incluir

Cada score debe implementarse **a partir de su fuente**, no de memoria. Junto a cada resultado, mostrar de dónde sale la fórmula/estratificación para poder verificarla. Para cada uno: nombre completo, variables de entrada con sus unidades, cálculo, resultado numérico y su **interpretación/estratificación de riesgo** con la fuente.

**Respiratorio / infeccioso**
- **CURB-65** — gravedad de neumonía adquirida en la comunidad.
- **Fine / PSI (Pneumonia Severity Index)** — estratificación de riesgo en neumonía (clases I–V). Complementa a CURB-65; tiene bastantes variables, cuida la usabilidad en móvil.

**Trombosis / cardiovascular**
- **CHA₂DS₂-VASc** — riesgo tromboembólico en fibrilación auricular.
- **Wells** — probabilidad de TVP / TEP (dejar claro cuál de las dos escalas es).
- **Padua (Padua Prediction Score)** — riesgo de enfermedad tromboembólica venosa en el **paciente médico ingresado**; orienta la profilaxis.

**Hepático**
- **MELD** — enfermedad hepática (indicar variante: MELD, MELD-Na…).
- **FIB-4** — fibrosis hepática.

**Comorbilidad**
- **Índice de Charlson** — comorbilidad (indicar si se usa la versión ajustada por edad).

**Gravedad / deterioro clínico**
- **NEWS (National Early Warning Score; indicar si NEWS o NEWS2)** — alerta precoz de deterioro clínico a partir de constantes.
- **SOFA (Sequential Organ Failure Assessment)** — disfunción orgánica, contexto de sepsis. Indicar la fuente de cada subescala (respiratoria, coagulación, hepática, cardiovascular, neurológica, renal).

Esta lista es ampliable: si pido añadir más escalas, incorpóralas siguiendo el mismo formato y agrupación por áreas.

## Seguridad clínica (obligatorio)

- Cada score debe mostrar de forma visible: (1) la **fuente** de la fórmula y de los puntos de corte, y (2) el aviso **"Esta herramienta es de apoyo y no sustituye el juicio clínico"**.
- Marca explícitamente cualquier valor, umbral o unidad **"a verificar"** si hay la menor duda. Prefiero un hueco señalado a un dato inventado.
- Comprueba las **unidades** con cuidado (p. ej. creatinina y bilirrubina en MELD y SOFA, plaquetas y transaminasas en FIB-4, PaO₂/FiO₂ en SOFA, constantes en NEWS). Un error de unidad es un error clínico.
- En escalas con muchos ítems (Fine/PSI, SOFA, NEWS), verifica que la **suma de puntos** y la estratificación final coinciden exactamente con la fuente.

## Regla cero — datos de pacientes

**Nunca** metas datos identificables de pacientes reales en el código, en ejemplos ni en commits. Todo se prueba con **casos sintéticos** inventados. Si en algún momento se plantea usar esto con datos reales, eso requiere hablar antes con dirección médica y el DPD del hospital; no es una decisión que tomemos aquí.

## Control de versiones

- Cada cambio funcional termina en un **commit** con mensaje en español, breve y descriptivo (p. ej. "Añade cálculo e interpretación de Padua").
- Antes de un cambio grande, sugiere hacer commit del estado actual para tener un punto de retorno seguro.
