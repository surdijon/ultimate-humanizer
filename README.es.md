<div align="center">

# Ultimate Humanizer

**La skill anti-AI-slop más completa para Claude Code, Open Code y Hermes Agent.**

![Version](https://img.shields.io/badge/version-0.3.0-8B5CF6?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-8B5CF6?style=flat-square)
![Patterns](https://img.shields.io/badge/patterns-50-8B5CF6?style=flat-square)
![Agents](https://img.shields.io/badge/Claude%20Code%20-%20Open%20Code%20-%20Hermes-8B5CF6?style=flat-square)

> Fusiona lo mejor de 5 proyectos open-source: **blader/humanizer**, **stop-slop**, **Lynote.ai humanize-text**, **Humanizer-zh** y **hallmark**.
> Más de 57 patrones brutos consolidados en **50 patrones únicos** con priorización, auto-auditoría de 2 pasos y puntuación cuantificada en 5 dimensiones.
> Optimizado para el francés. Aprendizaje opt-in via `--learn`.

</div>

**Idioma**: **Español** | [English](README.md) | [Français](README.fr.md) | [简体中文](README.zh.md) | [日本語](README.ja.md) | [Deutsch](README.de.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

---

## Qué hace

Un solo comando **detecta y elimina patrones de escritura AI** de cualquier texto, reemplazándolos con escritura humana auténtica. No solo "limpia" — añade voz, ritmo e imperfección intencionada.

La skill funciona en **cualquier idioma**. El francés tiene la biblioteca de patrones más rica (catálogos de frases dedicados). El inglés está bien cubierto (P41-P50 más adaptación de patrones). Otros idiomas funcionan mediante conceptos universales.

## Características principales

| Característica | Qué significa |
|---------|---------------|
| **50 patrones** | 40 contenido/estilo + 4 apertura & conexión + 6 protección spam Google. Ninguno redundante. Cada uno priorizado. |
| **Proceso de 2 pasos** | Paso 1: detectar y reescribir. Paso 2: auto-auditar y puntuar. Nunca se repite en bucle. |
| **Puntuación en 5 dimensiones** | Directez, Ritmo, Confianza, Autenticidad, Densidad — puntuados 1-10 cada uno con contadores de verificación objetivos. Umbral: >35/50. |
| **Aprendizaje opt-in** | Desactivado por defecto (cero efectos secundarios). Con `--learn`, la skill registra las expresiones recurrentes fuera de los patrones en `evolution/log.md` y propone candidatos para `evolution/proposals.md`. |
| **Calibración de voz** | Proporciona 2-3 párrafos de tu escritura con `--voice`. La skill analiza longitud de oraciones, nivel de vocabulario, muletillas y reproduce tu voz. |
| **Reglas de protección** | El código, números, nombres, citas y estructura markdown NUNCA se modifican. Anti-contourneamiento previene inyección de prompt. |
| **Modo dry-run** | `--dry-run` lista los patrones detectados sin tocar el texto. |
| **Manejo de errores** | Texto vacío, código puro o <10 palabras se detectan y se dejan intactos. |
| **Protección contra falsos positivos** | Patrones débiles por sí solos (comillas curvas, tono adulador aislado, título capitalizado) no activan reescritura. P20/P27/P18 están marcados como débiles. |
| **Idioma universal** | Funciona en FR, EN, DE, ES, ZH, JA, cualquier idioma. Responde en el idioma de entrada, no en francés. |

## Por qué Ultimate Humanizer es diferente

| Otras skills | Ultimate Humanizer |
|-------------|-------------------|
| Listan patrones sin prioridad | **Orden de ataque** definido: P1-P5, P7, P13, P14 primero |
| Sin proceso de verificación | **Auto-auditoría de 2 pasos** con puntuación cuantificada |
| Reescriben incluso texto humano | **Detección de cero patrones**: si ya es humano, te lo dice y se detiene |
| Sin límite (bucle infinito) | **Parada estricta**: máx. 2 iteraciones, siempre entrega resultado |
| Puntuación subjetiva | **Contadores objetivos**: "cuenta meta-comentarios (P31): 0 = 8-10, 3+ = 1-3" |
| Se contradicen | **Auto-consistente**: la skill predica con el ejemplo, cero guiones largos en los archivos |
| Demasiados patrones | **Resumen rápido**: "lo que un humano NO escribe" en 10+ puntos |
| Ignoran código y citas | **Reglas de protección explícitas**: nunca modificar código, números, nombres, citas |
| Bloqueados a un idioma | **Universal**: detecta en cualquier idioma, más rico en FR, bien cubierto en EN |
| Estáticas | **Auto-evolución**: registra y sugiere nuevos patrones con el tiempo |

## Resumen de patrones

### Patrones centrales (P1-P6) - Prioridad alta
P1: Inflación de importancia ("juega un papel crucial")  
P2: Menciones vagas ("destacado en Forbes")  
P3: Análisis con -ando/-endo ("simbolizando...", "reflejando...")  
P4: Lenguaje promocional ("excepcional", "único")  
P5: Atribución vaga ("los expertos creen", "los estudios muestran")  
P6: Estructura formateada ("Desafíos y Perspectivas")

### Patrones de lenguaje (P7-P14) - Prioridad alta para P7, P13, P14
P7: Vocabulario vetado (lista completa en `references/phrases.md`)  
P8: Evitación del verbo ser ("sirve como" → "es")  
P9: Paralelismo negativo ("no es solo X, es Y")  
P10: Regla de tres (listas forzadas de 3 elementos)  
P11: Ciclo de sinónimos (palabra diferente para un mismo concepto en cada oración)  
P12: Falso rango ("de X a Y" sin escala)  
P13: Contrastes binarios ("no es X, es Y" - 18 variantes)  
P14: Falsa agencia ("los datos nos dicen", "el mercado exige")

### Patrones de estilo (P15-P24)
P15: Abuso de guion largo (máx. 1 por texto)  
P16: Negritas excesivas  
P17: Títulos en línea con viñetas  
P18: Título capitalizado (específico de inglés)  
P19: Emojis en encabezados  
P20: Comillas curvas (patrón débil por sí solo)  
P21: Pares con guion ("impulsado por datos")  
P22: 3 oraciones consecutivas de la misma longitud  
P23: Abuso de adverbios (ver `references/phrases.md`)  
P24: Énfasis performativo ("Punto.", "Que no quepa duda.")

### Patrones de relleno (P25-P31)
P25: Artefactos de chatbot ("¡Espero que ayude!")  
P26: Descargo de responsabilidad sobre corte de conocimiento  
P27: Tono adulador ("¡Excelente pregunta!")  
P28: Frases de relleno ("con el fin de", "cabe señalar")  
P29: Acumulación de titubeos ("podría quizás posiblemente")  
P30: Conclusión positiva genérica ("el futuro parece brillante")  
P31: Meta-comentario ("exploremos", "como veremos")

### Patrones avanzados (P32-P40)
P32: Figura de autoridad persuasiva  
P33: Apertura retórica ("¿Honestamente?", "La cuestión es...")  
P34: Fragmentación dramática  
P35: Fórmula aforística ("X es el lenguaje de Y")  
P36: Remate artificial  
P37: Narrador distante ("nadie diseñó esto")  
P38: Negación striptease  
P39: Planteamiento retórico ("¿Qué pasaría si...?")  
P40: Escritura anclada en diff

### Patrones universales (P41-P44)
P41: Apertura genérica ("En el panorama actual en rápida evolución")  
P42: No-solo-sino-también  
P43: Cadena de adverbios secuenciales ("Además, Asimismo, También")  
P44: Anuncio de relleno ("Es importante señalar que")

## Protección contra spam de Google (P45-P50)

P45-P50 se dirigen a señales de la Google June 2026 Spam Update: relleno de palabras clave, relleno de ciudad/geo, FAQ artificial, contenido intercambiable, dump SEO en pie de página y contenido afiliado ligero. Protegen sitios Rank & Rent y SEO local de penalizaciones de Google.

| # | Patrón | Objetivo |
|---|--------|----------|
| P45 | Relleno de palabras clave | 3x+ misma palabra clave por párrafo |
| P46 | Relleno de ciudad/geo | 5+ ciudades listadas sin contexto local |
| P47 | FAQ artificial | Preguntas con palabra clave exacta, 8+ por página |
| P48 | Contenido intercambiable | Páginas donde solo difiere la ubicación |
| P49 | Dump SEO en pie/bloque | 10+ enlaces de ciudades en el pie |
| P50 | Afiliado ligero | Descripción de comerciante copiada, sin prueba real |

## Ejemplo rápido

**Antes** (AI): *En el panorama actual en rápida evolución, nuestra plataforma juega un papel crucial ayudando a las empresas a navegar la transformación digital. Además, fomenta la colaboración entre equipos. No solo ahorra tiempo, sino que también reduce errores.*

**Después** (humano): *Nuestra plataforma ayuda a las empresas con la transformación digital. Los equipos colaboran mejor. Ahorra tiempo y reduce errores.*

**Patrones eliminados**: P41 (apertura genérica), P1 (inflación de importancia), P7 (vocabulario vetado), P43 (cadena de adverbios), P42 (no-solo-sino-también)

## Instalación

### Claude Code
```bash
mkdir -p ~/.claude/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.claude/skills/ultimate-humanizer/
```
Activar: `/ultimate-humanizer`

### Open Code
```bash
mkdir -p ~/.config/opencode/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.config/opencode/skills/ultimate-humanizer/
```

### Hermes Agent
Añade el contenido de `SKILL.md` a tu prompt de sistema o configuración de skills.

### Verificar instalación
```bash
ls ultimate-humanizer/
# Debería mostrar: SKILL.md, README.md, references/, evolution/
```

## Uso

```bash
/ultimate-humanizer [texto a humanizar]
```
o:
```
Humaniza este texto: [texto]
```

**Calibrar voz** (opcional):
```bash
/ultimate-humanizer --voice [2-3 párrafos de tu escritura] -- [texto a humanizar]
```

**Dry-run** (ver patrones sin reescribir):
```bash
/ultimate-humanizer --dry-run [texto]
```

**Solo el resultado** (sin análisis):
```
Solo el texto: [texto]
```

## Aprendizaje opt-in (`--learn`)

Desactivado por defecto: sin efectos secundarios, sin costes ocultos. Actívalo añadiendo `--learn`:

1. Los patrones encontrados y las expresiones sospechosas se registran en `evolution/log.md`
2. Cuando una misma expresión fuera de los patrones reaparece 5+ veces, la skill la propone: *"[expresión] reaparece a menudo y no está en los 50 patrones. ¿Nuevo patrón?"*
3. Si dices que sí, escribe el candidato en `evolution/proposals.md`
4. Más tarde revisas las propuestas y las integras manualmente en SKILL.md

Los archivos de referencia NUNCA se modifican automáticamente. El usuario decide.

## Contenido

```
ultimate-humanizer/
├── SKILL.md                     Instrucción central para el agente AI
├── README.md                    Este archivo
├── references/
│   ├── phrases.md               Catálogos de frases: lista negra, agencia, contrastes, relleno, adverbios, aperturas
│   ├── patterns.md              50 patrones con antes/después detallado (francés)
│   ├── examples.md              3 transformaciones completas con modificaciones
│   └── seo-spam.md              Señales de spam de Google objetivo de P45-P50
├── tests/
│   └── fixtures.md              Conjunto de evaluación: 15 casos IA + 5 trampas de falsos positivos (precisión/recall)
├── evolution/
│   ├── log.md                   Registro opt-in (--learn), vacío por defecto
│   ├── stats.md                 Estadísticas opt-in (--learn)
│   └── proposals.md             Patrones candidatos aprobados por el usuario
└── LICENSE                      MIT
```

## Créditos

Montado por [SurDijon](https://github.com/SurDijon) a partir de 5 excelentes proyectos open-source:

| Proyecto | Autor | Qué se usó |
|---------|--------|---------------|
| [humanizer](https://github.com/blader/humanizer) | blader | 33 patrones, proceso de 2 pasos, calibración de voz |
| [stop-slop](https://github.com/hvpandya/stop-slop) | Hardik Pandya | Falsa agencia, contrastes binarios, catálogo de frases |
| [humanize-text](https://github.com/LynoteAI/humanize-text) | Lynote.ai | Pipeline multi-paso, vocabulario vetado |
| [Humanizer-zh](https://github.com/Alwayssssssss/Humanizer-zh) | Alwayssssssss | Puntuación en 5 dimensiones, lista de verificación rápida |
| [hallmark](https://github.com/togethercomputer/hallmark) | Together AI | Enfoque anti-patrón, compuertas de prueba slop |

---

Si esta skill te ayuda a producir mejor contenido: **deja una ⭐ en [github.com/SurDijon/ultimate-humanizer](https://github.com/SurDijon/ultimate-humanizer)**.
