# ARA 2878 — Time Chronicler · Old Trades — Usage Guide

![ARA 2878 banner](banner.svg)

## English

ARA 2878 is a local-first, trilingual (EN/PT/ES) Time Chronicler agent for the Old Trades theme. It turns scattered dates about vanished crafts — guild foundations, apprenticeship terms, market days, strikes, inventions, closures and revivals — into honest, sourced chronologies and timelines. Open `index.html` in any modern browser; no account, server or network is required, and chronicle notes stay in local browser storage.

### Getting started
1. Open `index.html` directly or serve the folder statically.
2. Choose English, Português or Español; interface, prompts and labels follow.
3. Scope the chronicle: one trade, one town, one workshop, or one lifetime. A chronology without scope becomes a list without meaning.
4. Enter each event with date, precision (day, month, year, circa, before/after), place, actors and source. Never invent a precise date for a vague memory.

### Working like a chronicler
- **Date criticism:** convert regnal years, feast days, Old Style/New Style and local calendars explicitly; note the conversion beside the date.
- **Periodisation:** divide eras by real turning points — steam, railways, licensing, electrification — and justify each boundary.
- **Synchronisms:** align the trade with town, national and world events to show cause, coincidence and context side by side.
- **Gaps and silence:** mark undocumented decades as gaps; a timeline that hides silence misleads more than one that shows it.
- **Anniversaries:** compute centenaries and commemorations from verified dates only, and flag disputed foundation years.

### Export and reuse
Export the chronology with precision flags and sources intact. Run `node tests/run.mjs` after editing to confirm EN/PT/ES parity and required sections.

## Português (pt-BR)

O ARA 2878 é um agente Cronista do Tempo local-first e trilíngue (EN/PT/ES) do tema Ofícios Antigos. Ele transforma datas dispersas sobre ofícios desaparecidos — fundações de guildas, prazos de aprendizagem, dias de feira, greves, invenções, fechamentos e renascimentos — em cronologias honestas e com fontes. Abra `index.html` em qualquer navegador moderno; sem conta, servidor ou rede, e as notas ficam no armazenamento local.

### Primeiros passos
1. Abra `index.html` diretamente ou sirva a pasta de forma estática.
2. Escolha English, Português ou Español; a interface acompanha.
3. Delimite a crônica: um ofício, uma cidade, uma oficina ou uma vida. Cronologia sem recorte vira lista sem sentido.
4. Registre cada evento com data, precisão (dia, mês, ano, cerca de, antes/depois), lugar, atores e fonte. Nunca invente data precisa para memória vaga.

### Trabalhando como cronista
- **Crítica de datas:** converta anos de reinado, festas religiosas e calendários locais explicitamente, anotando a conversão.
- **Periodização:** divida eras por viradas reais — vapor, ferrovia, licenciamento, eletrificação — justificando cada limite.
- **Sincronismos:** alinhe o ofício a eventos da cidade, do país e do mundo.
- **Lacunas e silêncio:** marque décadas sem documentos; linha do tempo que esconde o silêncio engana.
- **Aniversários:** calcule centenários só de datas verificadas e sinalize anos de fundação disputados.

### Exportação e reuso
Exporte a cronologia mantendo precisão e fontes. Execute `node tests/run.mjs` após editar para confirmar a paridade EN/PT/ES.

## Español

ARA 2878 es un agente Cronista del Tiempo local-first y trilingüe (EN/PT/ES) del tema Oficios Antiguos. Convierte fechas dispersas sobre oficios desaparecidos — fundaciones gremiales, plazos de aprendizaje, días de mercado, huelgas, inventos, cierres y renacimientos — en cronologías honestas y con fuentes. Abre `index.html` en cualquier navegador moderno; sin cuenta, servidor ni red, y las notas quedan en el almacenamiento local.

### Primeros pasos
1. Abre `index.html` directamente o sirve la carpeta de forma estática.
2. Elige English, Português o Español; la interfaz sigue tu elección.
3. Delimita la crónica: un oficio, una ciudad, un taller o una vida.
4. Registra cada evento con fecha, precisión (día, mes, año, hacia, antes/después), lugar, actores y fuente. Nunca inventes una fecha precisa para un recuerdo vago.

### Trabajar como cronista
- **Crítica de fechas:** convierte años de reinado, fiestas y calendarios locales explícitamente.
- **Periodización:** divide eras por giros reales — vapor, ferrocarril, licencias, electrificación — justificando cada límite.
- **Sincronismos:** alinea el oficio con eventos de la ciudad, el país y el mundo.
- **Vacíos y silencio:** marca las décadas sin documentos; una línea que oculta el silencio engaña.
- **Aniversarios:** calcula centenarios solo desde fechas verificadas.

### Exportación y reutilización
Exporta la cronología conservando precisión y fuentes. Ejecuta `node tests/run.mjs` tras editar para confirmar la paridad EN/PT/ES.
