<div align="center">

# Ultimate Humanizer

**O skill anti-AI-slop mais abrangente para Claude Code, Open Code e Hermes Agent.**

![Version](https://img.shields.io/badge/version-0.3.0-8B5CF6?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-8B5CF6?style=flat-square)
![Patterns](https://img.shields.io/badge/patterns-50-8B5CF6?style=flat-square)
![Agents](https://img.shields.io/badge/Claude%20Code%20-%20Open%20Code%20-%20Hermes-8B5CF6?style=flat-square)

> Une o melhor de 5 projetos open-source: **blader/humanizer**, **stop-slop**, **Lynote.ai humanize-text**, **Humanizer-zh** e **hallmark**.
> 57+ padrões brutos consolidados em **50 padrões únicos** com priorização, auto-auditoria de 2 passagens e pontuação quantificada em 5 dimensões.
> Otimizado para o francês. Aprendizado opt-in via `--learn`.

</div>

**Idioma**: **Português** | [English](README.md) | [Français](README.fr.md) | [简体中文](README.zh.md) | [Español](README.es.md) | [日本語](README.ja.md) | [Deutsch](README.de.md) | [한국어](README.ko.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

---

## O que faz

Um único comando **detecta e remove padrões de escrita de IA** de qualquer texto, substituindo-os por escrita humana autêntica. Não se trata apenas de "limpar" — ele adiciona voz, ritmo e imperfeição intencional.

O skill funciona em **qualquer idioma**. O Francês tem a biblioteca de padrões mais rica (catálogos dedicados de frases). O Inglês é bem coberto (P41-P50 plus adaptação de padrões). Outros idiomas funcionam por meio de conceitos universais.

## Principais funcionalidades

| Funcionalidade | O que significa |
|---------|---------------|
| **50 padrões** | 40 conteúdo/estilo + 4 abertura & conexão + 6 proteção spam Google. Nenhum redundante. Cada um priorizado. |
| **Processo de 2 passagens** | Passagem 1: detectar e reescrever. Passagem 2: auto-auditar e pontuar. Nunca entra em loop. |
| **Pontuação em 5 dimensões** | Clareza, Ritmo, Credibilidade, Autenticidade, Densidade — pontuados de 1 a 10 cada, com contadores de verificação objetiva. Limiar: >35/50. |
| **Aprendizado opt-in** | Desativado por padrão (zero efeitos colaterais). Com `--learn`, o skill registra expressões recorrentes fora dos padrões em `evolution/log.md` e propõe candidatos para `evolution/proposals.md`. |
| **Calibragem de voz** | Forneça 2-3 parágrafos da sua escrita com `--voice`. O skill analisa tamanho das frases, nível de vocabulário, cacoetes verbais e reproduz sua voz. |
| **Regras de proteção** | Código, números, nomes, citações, estrutura markdown NUNCA são modificados. Anti-contorno evita injeção de prompt. |
| **Modo simulação** | `--dry-run` lista os padrões detectados sem modificar o texto. |
| **Tratamento de erros** | Texto vazio, código puro ou <10 palavras são detectados e deixados intactos. |
| **Proteção contra falsos positivos** | Padrões fracos isolados (aspas curvas, tom bajulador isolado, título em maiúsculas) não acionam reescrita. P20/P27/P18 são marcados como fracos. |
| **Idioma universal** | Funciona em FR, EN, DE, ES, ZH, JA, qualquer. Responde no idioma da entrada, não em Francês. |

## Por que o Ultimate Humanizer é diferente

| Outros skills | Ultimate Humanizer |
|-------------|-------------------|
| Listam padrões sem prioridade | **Ordem de ataque** definida: P1-P5, P7, P13, P14 primeiro |
| Sem processo de verificação | **Auto-auditoria de 2 passagens** com pontuação quantificada |
| Reescrevem até texto humano | **Detecção de zero padrões**: se já é humano, avisa e para |
| Sem limite (loop infinito) | **Parada rigorosa**: máximo 2 iterações, sempre entrega |
| Pontuação subjetiva | **Contadores objetivos**: "conta meta-comentários (P31): 0 = 8-10, 3+ = 1-3" |
| Se contradizem | **Autoconsistente**: o skill pratica o que prega, zero travessões nos arquivos |
| Padrões demais | **Resumo rápido**: "o que um humano NÃO escreve" em 10+ pontos |
| Ignoram código e citações | **Regras de proteção explícitas**: nunca modifica código, números, nomes, citações |
| Travados em um idioma | **Universal**: detecta em qualquer idioma, mais rico em FR, bem coberto em EN |
| Estáticos | **Auto-evolução**: logs sugerem novos padrões com o tempo |

## Resumo dos padrões

### Padrões principais (P1-P6) - Prioridade alta
P1: Inflação de importância ("desempenha um papel crucial")  
P2: Citação vaga de nomes ("destaque na Forbes")  
P3: Análise em -ando/-endo ("simbolizando...", "refletindo...")  
P4: Linguagem promocional ("excepcional", "único")  
P5: Atribuição vaga ("especialistas acreditam", "estudos mostram")  
P6: Estrutura formatada ("Desafios & Perspectivas")

### Padrões de linguagem (P7-P14) - Prioridade alta para P7, P13, P14
P7: Vocabulário na lista negra (lista completa em `references/phrases.md`)  
P8: Evitação de verbo-ser ("serve como" → "é")  
P9: Paralelismo negativo ("não é só X, é Y")  
P10: Regra de três (listas forçadas de 3 itens)  
P11: Ciclagem de sinônimos (palavra diferente para o mesmo conceito a cada frase)  
P12: Falsa abrangência ("de X a Y" sem escala)  
P13: Contrastes binários ("não é X, é Y" - 18 variantes)  
P14: Falsa agência ("os dados nos dizem", "o mercado exige")

### Padrões de estilo (P15-P24)
P15: Abuso de travessão (máx 1 por texto)  
P16: Negrito excessivo  
P17: Títulos inline com marcadores  
P18: Título em maiúsculas (específico do Inglês)  
P19: Emojis em cabeçalhos  
P20: Aspas curvas (padrão fraco isolado)  
P21: Pares hifenizados ("data-driven")  
P22: 3 frases consecutivas de mesmo tamanho  
P23: Abuso de advérbios (ver `references/phrases.md`)  
P24: Ênfase performática ("Ponto final.", "Não se engane.")

### Padrões de enchimento (P25-P31)
P25: Artefatos de chatbot ("Espero ter ajudado!")  
P26: Aviso de limite de conhecimento  
P27: Tom bajulador ("Excelente pergunta!")  
P28: Frases de enchimento ("a fim de", "vale ressaltar")  
P29: Acúmulo de hesitação ("pode potencialmente talvez")  
P30: Conclusão positiva genérica ("o futuro parece promissor")  
P31: Metacomentário ("vamos explorar", "como veremos")

### Padrões avançados (P32-P40)
P32: Figura de autoridade persuasiva  
P33: Abertura retórica ("Sinceramente?", "A questão é...")  
P34: Fragmentação dramática  
P35: Fórmula aforística ("X é a linguagem de Y")  
P36: Punchline artificial  
P37: Narrador distante ("ninguém projetou isso")  
P38: Negação gradual  
P39: Preparação retórica ("E se...?")  
P40: Escrita ancorada em diff

### Padrões universais (P41-P44)
P41: Abertura genérica ("No cenário atual em rápida evolução")  
P42: Não-só-mas-também  
P43: Sequência de advérbios ("Além disso, Ademais, Adicionalmente")  
P44: Anúncio de enchimento ("É importante notar que")

## Proteção contra spam do Google (P45-P50)

P45-P50 visam sinais da Google June 2026 Spam Update: empilhamento de palavras-chave, empilhamento de cidade/geo, FAQ artificial, conteúdo intercambiável, dump SEO no rodapé e conteúdo afiliado raso. Eles protegem sites Rank & Rent e SEO local de penalidades do Google.

| # | Padrão | Alvo |
|---|--------|------|
| P45 | Empilhamento de palavras-chave | 3x+ mesma palavra-chave por parágrafo |
| P46 | Empilhamento de cidade/geo | 5+ cidades listadas sem contexto local |
| P47 | FAQ artificial | Perguntas contendo palavra-chave exata, 8+ por página |
| P48 | Conteúdo intercambiável | Páginas onde apenas a localização difere |
| P49 | Dump SEO no rodapé/bloco | 10+ links de cidades no rodapé |
| P50 | Afiliado raso | Descrição do comerciante copiada, sem teste real |

## Exemplo rápido

**Antes** (IA): *No cenário atual em rápida evolução, nossa plataforma desempenha um papel crucial em ajudar empresas a navegar pela transformação digital. Além disso, promove a colaboração entre equipes. Não só economiza tempo, mas também reduz erros.*

**Depois** (humano): *Nossa plataforma ajuda empresas com transformação digital. Equipes colaboram melhor. Economiza tempo e reduz erros.*

**Padrões removidos**: P41 (abertura genérica), P1 (inflação de importância), P7 (vocabulário na lista negra), P43 (sequência de advérbios), P42 (não-só-mas-também)

## Instalação

### Claude Code
```bash
mkdir -p ~/.claude/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.claude/skills/ultimate-humanizer/
```
Ativar: `/ultimate-humanizer`

### Open Code
```bash
mkdir -p ~/.config/opencode/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.config/opencode/skills/ultimate-humanizer/
```

### Hermes Agent
Adicione o conteúdo de `SKILL.md` ao seu prompt de sistema ou configuração de skill.

### Verificar instalação
```bash
ls ultimate-humanizer/
# Deve mostrar: SKILL.md, README.md, references/, evolution/
```

## Uso

```bash
/ultimate-humanizer [texto para humanizar]
```
ou:
```
Humanize este texto: [texto]
```

**Calibrar voz** (opcional):
```bash
/ultimate-humanizer --voice [2-3 parágrafos da sua escrita] -- [texto para humanizar]
```

**Simulação** (ver padrões sem reescrever):
```bash
/ultimate-humanizer --dry-run [texto]
```

**Apenas o resultado** (sem análise):
```
Apenas o texto: [texto]
```

## Aprendizado opt-in (`--learn`)

Desativado por padrão: sem efeitos colaterais, sem custos ocultos. Ative adicionando `--learn`:

1. Os padrões encontrados e as expressões suspeitas são registrados em `evolution/log.md`
2. Quando uma mesma expressão fora dos padrões recorre 5+ vezes, o skill a propõe: *"[expressão] recorre com frequência e não está entre os 50 padrões. Novo padrão?"*
3. Se você disser sim, ele escreve o candidato em `evolution/proposals.md`
4. Posteriormente, você revisa as propostas e integra no SKILL.md manualmente

Os arquivos de referência NUNCA são modificados automaticamente. O usuário decide.

## Conteúdo

```
ultimate-humanizer/
├── SKILL.md                     Instrução principal para o agente de IA
├── README.md                    Este arquivo
├── references/
│   ├── phrases.md               Catálogos de frases: lista negra, agência, contrastes, enchimento, advérbios, aberturas
│   ├── patterns.md              50 padrões com antes/depois detalhados (francês)
│   ├── examples.md              3 transformações completas com modificações
│   └── seo-spam.md              Sinais de spam do Google visados por P45-P50
├── tests/
│   └── fixtures.md              Conjunto de avaliação: 15 casos IA + 5 armadilhas de falsos positivos (precisão/recall)
├── evolution/
│   ├── log.md                   Registro opt-in (--learn), vazio por padrão
│   ├── stats.md                 Estatísticas opt-in (--learn)
│   └── proposals.md             Padrões candidatos aprovados pelo usuário
└── LICENSE                      MIT
```

## Créditos

Montado por [SurDijon](https://github.com/SurDijon) a partir de 5 excelentes projetos open-source:

| Projeto | Autor | O que foi usado |
|---------|--------|---------------|
| [humanizer](https://github.com/blader/humanizer) | blader | 33 padrões, processo de 2 passagens, calibragem de voz |
| [stop-slop](https://github.com/hvpandya/stop-slop) | Hardik Pandya | Falsa agência, contrastes binários, catálogo de frases |
| [humanize-text](https://github.com/LynoteAI/humanize-text) | Lynote.ai | Pipeline de múltiplas etapas, vocabulário na lista negra |
| [Humanizer-zh](https://github.com/Alwayssssssss/Humanizer-zh) | Alwayssssssss | Pontuação em 5 dimensões, checklist rápido |
| [hallmark](https://github.com/togethercomputer/hallmark) | Together AI | Abordagem anti-padrão, portões de teste slop |

---

Se este skill ajuda você a produzir conteúdo melhor: **deixe uma ⭐ no [github.com/SurDijon/ultimate-humanizer](https://github.com/SurDijon/ultimate-humanizer)**.
