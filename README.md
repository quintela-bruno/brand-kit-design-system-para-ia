<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%204-Applied%20AI%20and%20agents-9333EA?style=flat-square" alt="Track 4: Applied AI and agents">
<img src="https://img.shields.io/badge/project-18%20of%2018-64748B?style=flat-square" alt="Project 18 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 🎨 Brand kit para IA

### The company's visual identity as a design system that AI tools can follow

🇧🇷 A identidade visual da empresa num formato que ferramentas de IA conseguem seguir

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/markdown/white"><img src="https://cdn.simpleicons.org/markdown" height="40" alt="Markdown" title="Markdown"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/css3/css3-original.svg" height="40" alt="CSS" title="CSS">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/html5/html5-original.svg" height="40" alt="HTML" title="HTML">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/tailwindcss/tailwindcss-original.svg" height="40" alt="Tailwind CSS" title="Tailwind CSS">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/react/react-original.svg" height="40" alt="React" title="React">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/claude-color.png" height="40" alt="Claude Code" title="Claude Code">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/cursor/white"><img src="https://cdn.simpleicons.org/cursor" height="40" alt="Cursor" title="Cursor"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/powershell/powershell-original.svg" height="40" alt="PowerShell" title="PowerShell">
</p>

<img src="https://img.shields.io/badge/status-in%20use-16A34A?style=for-the-badge" alt="status: in use">
<img src="https://img.shields.io/badge/my%20role-author-4F46E5?style=for-the-badge" alt="my role: author">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

An AI-ready design system: the company's visual identity translated into structured context that AI coding and content
tools read and apply on their own, so generated interfaces, documents and copy come out on-brand. Built at Descomplica,
the Brazilian edtech where I work as Lead AI Engineer.

🇧🇷 Um design system pronto para IA: a identidade visual da empresa traduzida em contexto estruturado que ferramentas
de IA para código e conteúdo leem e aplicam sozinhas, de modo que interfaces, documentos e textos gerados já saiam na
marca. Construído na Descomplica, edtech onde atuo como Lead AI Engineer.

### The problem · Que problema resolve

AI tools that generate sites and screens don't know what a brand looks like: without guidance they fall back to the
same generic look, and someone has to fix it by hand. The official brand guide existed, but as a PDF written for
people, not for machines. The kit turns the brand into a semantic specification, design tokens and reference
components that an LLM understands and applies consistently.

🇧🇷 Ferramentas de IA que geram sites e telas não sabem como uma marca se parece: sem orientação, caem no mesmo visual
genérico, e alguém precisa corrigir à mão. O manual oficial existia, mas em PDF, escrito para pessoas e não para
máquinas. O kit transforma a marca em especificação semântica, design tokens e componentes de referência que um LLM
entende e aplica com consistência.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    n1["📕 Official brand<br/>guidelines"] --> n2["🧰 Spec, design<br/>tokens, components"]
    n2 --> n3["🤖 AI tool loads<br/>the kit as context"]
    n3 --> n4["🎨 On-brand UI,<br/>docs and copy"]
    n4 --> n5["✅ Less rework,<br/>consistent look"]

    class n1 ext
    class n2 destaque
    class n3 ia
    class n4 app
    class n5 canal
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

The kit has three layers: a semantic specification that explains each rule (when to use each color, how components
behave in each state, how the brand writes), design tokens with the exact values ready for code, and applications (an
A4 document system, image-generation prompts and screen prototypes with closed build specs). Each AI tool gets its own
instruction for loading this context.

🇧🇷 O kit tem três camadas: uma especificação semântica que explica cada regra (quando usar cada cor, como os
componentes se comportam em cada estado, como a marca escreve), design tokens com os valores exatos prontos para o
código, e aplicações (sistema de documentos A4, prompts de geração de imagem e protótipos de tela com especificação de
construção fechada). Cada ferramenta de IA tem uma instrução própria de como carregar esse contexto.

### Results · Resultados

- Ready-to-use context packaging for the main AI building tools (Claude Code, Cursor, Lovable, v0 and generic tools), each in the format the tool accepts.<br>🇧🇷 Contexto empacotado e pronto para as principais ferramentas de criação com IA (Claude Code, Cursor, Lovable, v0 e genéricas), cada uma no formato que a ferramenta aceita.
- The login screen of an internal customer-service platform (DescoFlow) was designed from the kit and has been in production since September 2026.<br>🇧🇷 A tela de login de uma plataforma interna de atendimento (o DescoFlow) foi desenhada a partir do kit e está em produção desde setembro de 2026.
- An A4 document template, derived from a real e-book, became the standard for new e-books and guides, with scripted export to PDF and cover image.<br>🇧🇷 Um template de documento A4, derivado de um e-book real, virou padrão para novos e-books e guias, com exportação por script para PDF e imagem de capa.
- A React component library as a living reference, so AI tools build new screens in the same style.<br>🇧🇷 Uma biblioteca de componentes React como referência viva, para as ferramentas de IA criarem novas telas no mesmo estilo.

### My role · Meu papel

I built the entire kit, using generative AI throughout the process. I structured the brand into layers, wrote the
specification and the per-tool instructions, implemented the design tokens and the React reference components, and
built the A4 document system with its export scripts, the image-generation prompts, the screen prototypes and the
build specs for the login screens. The content brand guide was generated with Claude under my direction and integrated
into the kit by me.

🇧🇷 Construí o kit inteiro, usando IA generativa em todo o processo. Estruturei a marca em camadas, escrevi a
especificação e as instruções por ferramenta, implementei os design tokens e os componentes React de referência, e
construí o sistema de documentos A4 com seus scripts de exportação, os prompts de geração de imagem, os protótipos de
tela e as especificações de construção das telas de login. O guia de marca para conteúdo foi gerado com o Claude sob a
minha direção e incorporado por mim ao kit.

### Skills · Habilidades demonstradas

- Design systems and design tokens.<br>🇧🇷 Design systems e design tokens.
- Applied generative AI for design and development.<br>🇧🇷 IA generativa aplicada a design e desenvolvimento.
- Context engineering for AI coding tools (Claude Code, Cursor, Lovable, v0).<br>🇧🇷 Engenharia de contexto para ferramentas de AI coding (Claude Code, Cursor, Lovable, v0).
- Front-end development with React and Tailwind CSS.<br>🇧🇷 Desenvolvimento front-end com React e Tailwind CSS.
- Technical writing and product specification.<br>🇧🇷 Documentação técnica e especificação de produto.
- Automation with headless browsers (PDF and image generation).<br>🇧🇷 Automação com navegador headless (geração de PDF e imagens).
- Accessibility and delivery quality (acceptance checklists).<br>🇧🇷 Acessibilidade e qualidade de entrega (checklists de aceite).

### Status · Status

**In use** since March 2026, expanded through September 2026. Snapshot: November 2026.

🇧🇷 **Em uso** desde março de 2026, ampliado até setembro de 2026. Retrato de novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

Three-layer visual identity kit, designed for **context engineering** in AI coding tools. The semantic layer is a
13-section Markdown specification (named colors with usage, 9-level type scale, spacing, radii, shadows, component
specs with variants and states, voice and tone with right and wrong examples, layout patterns) plus a brand guide for
content generation. The technical layer delivers the same values as about 80 CSS custom properties, a Tailwind config
with a brand namespace, font declarations with a public fallback and a React reference library (13 components, 8
icons, showcase page). The applications layer brings an HTML/CSS A4 document system with PDF and PNG export through a
headless browser, image and logo prompts with brand rules, and prototypes with closed build specs for the login screens
of two internal products. Dedicated instructions cover Claude Code (`CLAUDE.md`), Cursor (rules with globs), Lovable
(initial prompt + assets), v0 (condensed prompt) and generic tools.

🇧🇷 Kit de identidade visual em três camadas, desenhado para **engenharia de contexto** em ferramentas de AI coding. A
camada semântica é uma especificação em Markdown de 13 seções (cores com nome e uso, escala tipográfica de 9 níveis,
espaçamento, raios, sombras, especificação de componentes com variantes e estados, tom de voz com exemplos certos e
errados, padrões de layout) e um guia de marca para geração de conteúdo. A camada técnica entrega os mesmos valores
como cerca de 80 CSS custom properties, configuração Tailwind com namespace da marca, declaração de fontes com fallback
público e uma biblioteca React de referência (13 componentes, 8 ícones, página de showcase). A camada de aplicações traz
um sistema de documentos A4 em HTML/CSS com exportação para PDF e PNG por navegador headless, prompts de imagem e de
logo com regras de marca e protótipos com especificações de construção fechadas para telas de login de dois produtos
internos. Instruções específicas cobrem Claude Code (`CLAUDE.md`), Cursor (regras com globs), Lovable (prompt inicial +
assets), v0 (prompt condensado) e ferramentas genéricas.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph SRC["📕 Source of truth   "]
        guia["Official brand<br/>guide (PDF)"]
        manual["Social media<br/>handbook"]
    end

    subgraph SEM["📝 Semantic layer   "]
        ds["Design system spec<br/>(13 sections)"]
        brand["Brand guide for<br/>AI content"]
        ctx["Narrative in 3 tones,<br/>positioning, handbook in Markdown"]
    end

    subgraph TEC["🎛️ Technical layer   "]
        tok["CSS tokens<br/>(~80)"]
        tw["Tailwind theme<br/>colors, fonts, radii, shadows"]
        ff["@font-face with<br/>public fallback"]
        jsx["React: 13 components,<br/>8 icons, showcase"]
    end

    subgraph APL["🧩 Applications   "]
        a4["A4 document system<br/>template, checklist"]
        scr["Scripts: headless PDF,<br/>2x PNG cover, logo"]
        pr["Image and<br/>logo prompts"]
        proto["HTML prototypes,<br/>build specs, errata"]
    end

    subgraph CON["🤖 Consumption per AI tool   "]
        cc["Claude Code<br/>CLAUDE.md"]
        cur["Cursor<br/>.mdc rules with globs"]
        lov["Lovable · v0<br/>initial or condensed prompt"]
        agc["Content agents<br/>brand guide"]
    end

    subgraph OUT["🎨 Outputs   "]
        ui["AI-generated<br/>interfaces"]
        pdf["E-books and<br/>reports (PDF)"]
        login["Login screen in<br/>production (DescoFlow)"]
    end

    SRC -->|"translated into"| SEM
    SEM -->|"same values"| TEC
    TEC -->|"tokens"| APL
    TEC -->|"packaged context"| CON
    SEM -.->|"rules, voice"| CON
    APL -->|"PDF, screens"| OUT
    CON -->|"generated code, copy"| OUT

    class guia,manual ext
    class ds destaque
    class brand,ctx dados
    class tok,tw,ff,jsx,a4,scr,pr,proto app
    class cc,cur,lov,agc ia
    class ui,pdf,login canal
    style SRC fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style SEM fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style TEC fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style APL fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style CON fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style OUT fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

> [!TIP]
> Detailed diagram: on GitHub, hover over it to use the zoom and pan controls.
> 🇧🇷 Diagrama detalhado: no GitHub, passe o mouse sobre ele para usar os controles de zoom e de movimento.

### Main pipeline · Pipeline principal

The same content reaches each tool at the granularity it accepts (whole file, summarized rules or a condensed excerpt
in the prompt). The path below shows a tool that reads project files, such as Claude Code or Cursor.

🇧🇷 O mesmo conteúdo chega a cada ferramenta na granularidade que ela aceita (arquivo inteiro, regras resumidas ou
trecho condensado no prompt). O caminho abaixo mostra uma ferramenta que lê arquivos do projeto, como o Claude Code ou
o Cursor.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    p1["👤 Developer asks for<br/>a screen or component"]

    f1["🤖 ① AI coding tool reads its<br/>instruction (CLAUDE.md, glob rule)"]

    subgraph KIT["🧰 Brand kit   "]
        c1["Context file points to<br/>spec, tokens, components"]
        s1["Markdown spec:<br/>meaning, voice"]
        t1["Tokens, Tailwind,<br/>fonts"]
        r1["React reference<br/>components"]
    end

    f2["🤖 ③ AI tool generates code<br/>with tokens and components"]
    u1["🎨 Interface already<br/>on-brand"]

    p1 --> f1 --> c1
    c1 -->|"② meaning"| s1
    c1 -->|"② values"| t1
    c1 -->|"② patterns"| r1
    s1 --> f2
    t1 --> f2
    r1 --> f2
    f2 --> u1

    class p1 canal
    class f1,f2 ia
    class c1 destaque
    class s1 dados
    class t1,r1 app
    class u1 canal
    style KIT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| AI context<br>🇧🇷 Contexto para IA | Markdown structured in numbered sections | The LLM reads and applies rules with meaning<br>🇧🇷 o LLM lê e aplica regras com significado |
| Tokens | CSS custom properties | Exact values importable into any stack<br>🇧🇷 valores exatos importáveis em qualquer stack |
| Framework | Tailwind CSS (theme extend) | Brand classes in Tailwind projects<br>🇧🇷 classes da marca em projetos Tailwind |
| Components<br>🇧🇷 Componentes | React (JSX) with a token object | Living pattern for AI to imitate<br>🇧🇷 padrão vivo para a IA imitar |
| Fonts<br>🇧🇷 Fontes | `@font-face` + Google Fonts fallback | Working output without the proprietary fonts<br>🇧🇷 resultado funcional sem as fontes proprietárias |
| Documents<br>🇧🇷 Documentos | HTML + CSS with A4 `@page` | Single source for preview and print<br>🇧🇷 fonte única para preview e impressão |
| Automation<br>🇧🇷 Automação | PowerShell + headless browser + .NET | PDF, 2x PNG cover and logo variant by script<br>🇧🇷 PDF, capa em PNG 2x e variação de logo por script |
| AI imagery<br>🇧🇷 Imagem por IA | Prompts structured by concept | Screen artwork and sub-brand study<br>🇧🇷 arte de telas e estudo de submarca |

### Engineering highlights · Destaques de engenharia

- **Meaning before value** → a bare token leads the AI to use the right color in the wrong place → every value has a name, usage and rule, and the Markdown spec is the primary entry file.<br>🇧🇷 **Significado antes de valor** → token solto leva a IA a usar a cor certa no lugar errado → cada valor tem nome, uso e regra, e o Markdown é o arquivo de entrada principal.
- **Same value in four formats** (Markdown, CSS, Tailwind, token object) → each tool and stack consumes a different format → no project needs to "translate" the brand.<br>🇧🇷 **Mesmo valor em quatro formatos** (Markdown, CSS, Tailwind, objeto de tokens) → cada ferramenta e stack consome um formato diferente → nenhum projeto precisa "traduzir" a marca.
- **Context packaged per tool** → Claude Code, Cursor, Lovable and v0 accept context differently → whole file, glob rule or condensed prompt, depending on the channel.<br>🇧🇷 **Contexto empacotado por ferramenta** → Claude Code, Cursor, Lovable e v0 aceitam contexto de formas diferentes → arquivo inteiro, regra com glob ou prompt condensado, conforme o canal.
- **Explicit counterexamples** → models interpret abstract rules loosely → lists of right and wrong CTAs and anti-patterns with the reason.<br>🇧🇷 **Contraexemplos explícitos** → o modelo interpreta regra abstrata com liberdade → listas de CTAs certos e errados e de antipadrões com o motivo.
- **Domain components in the reference library** → primitives alone produce screens with no business identity → course card with progress and pricing card with a recommended plan.<br>🇧🇷 **Componentes de domínio na referência** → só primitivos geram telas sem cara de negócio → card de curso com progresso e card de preço com plano recomendado.
- **Documents as code** → manual layout neither versions nor scales → self-contained HTML A4 template (base64 images) and scripted export.<br>🇧🇷 **Documento como código** → diagramação manual não versiona nem escala → template HTML A4 self-contained (imagens em base64) e exportação por script.
- **Text kept out of generated images** → image generators get typography wrong → headlines overlaid in HTML.<br>🇧🇷 **Texto fora da imagem gerada** → geradores de imagem erram tipografia → headlines sobrepostas em HTML.
- **Closed spec with errata** → a prototype alone raises questions and drift → assets, tokens, exact copy, states, reference HTML and checklist; whatever implementation corrected goes back as errata at the top.<br>🇧🇷 **Especificação fechada com errata** → protótipo sozinho gera perguntas e divergência → assets, tokens, textos exatos, estados, HTML de referência e checklist; o que a implementação corrigiu volta como errata no topo.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor |
|---|---|
| Design system spec sections<br>🇧🇷 Seções da especificação de design system | 13 |
| CSS tokens<br>🇧🇷 Tokens CSS | ~80 |
| React reference components<br>🇧🇷 Componentes React de referência | 13 + 8 icons · ícones |
| Button variants × sizes specified<br>🇧🇷 Variantes × tamanhos de botão especificados | 7 × 4 |
| Type scale levels<br>🇧🇷 Níveis da escala tipográfica | 9 (interfaces) and 9 (A4 documents)<br>🇧🇷 9 (interfaces) e 9 (documentos A4) |
| AI tools with dedicated instructions<br>🇧🇷 Ferramentas de IA com instrução própria | 5 (Claude Code, Cursor, Lovable, v0, generic · genérica) |
| Login screen prototypes<br>🇧🇷 Protótipos de tela de login | 8 variations across 2 products, 2 closed specs<br>🇧🇷 8 variações em 2 produtos, 2 especificações fechadas |
| Image and logo prompts<br>🇧🇷 Prompts de imagem e logo | 3, with 3 to 4 concepts each<br>🇧🇷 3, com 3 a 4 conceitos cada |
| A4 document checklist items<br>🇧🇷 Itens do checklist do documento A4 | ~18 in 5 groups (identity, layout, content, accessibility, outputs)<br>🇧🇷 cerca de 18, em 5 grupos (identidade, layout, conteúdo, acessibilidade, saídas) |

### Challenges solved · Desafios resolvidos

- **Getting AI to respect the brand without supervision.** Problem: generated interfaces came out generic. Solution: a Markdown spec with meaning and counterexamples, plus tokens and reference components. Result: generated code already imports the fonts and uses the brand's variables and classes.<br>🇧🇷 **Fazer a IA respeitar a marca sem supervisão.** Problema: interfaces geradas saíam genéricas. Solução: especificação em Markdown com significado e contraexemplos, mais tokens e componentes de referência. Resultado: o código gerado já importa fontes e usa as variáveis e classes da marca.
- **From a prompt to a production screen.** Problem: going from "a nice image" to an implementable screen. Solution: concept-based prompts, an HTML prototype per concept, a closed spec and errata after implementation. Result: the DescoFlow login screen, in production since September 2026.<br>🇧🇷 **Uma tela de produção a partir de um prompt.** Problema: ir de "uma imagem bonita" a uma tela implementável. Solução: prompts com conceitos, protótipos HTML por conceito, especificação fechada e errata depois da implementação. Resultado: a tela de login do DescoFlow em produção desde setembro de 2026.
- **Agency-grade printed documents.** Problem: every e-book was laid out from scratch. Solution: an HTML A4 template extracted from a real e-book, PDF and cover scripts, a checklist and anti-patterns. Result: new documents start from an approved template.<br>🇧🇷 **Documentos impressos com padrão de agência.** Problema: cada e-book era diagramado do zero. Solução: template A4 em HTML extraído de um e-book real, scripts de PDF e capa, checklist e antipadrões. Resultado: novos documentos partem de um modelo aprovado.

## Full documentation · Documentação completa

| Document · Documento | What the specialist will find · O que o especialista encontra |
|---|---|
| [01 · Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Context, problem, goal, audience, in and out of scope, requirements<br>🇧🇷 contexto, problema, objetivo, público, escopo dentro e fora, requisitos |
| [02 · Kit architecture · Arquitetura do kit](docs/02-arquitetura.md) | The three layers, consumption per AI tool, token organization, document system, screen spec flow<br>🇧🇷 as três camadas, consumo por ferramenta de IA, organização dos tokens, sistema de documentos, fluxo das especificações de tela |
| [03 · Kit catalog · Catálogo do kit](docs/03-funcionalidades.md) | What each artifact contains: spec, content guide, tokens, components, A4 documents, prompts, prototypes<br>🇧🇷 o que cada artefato contém: especificação, guia de conteúdo, tokens, componentes, documentos A4, prompts, protótipos |
| [09 · Decisions, governance and lessons · Decisões, governança e aprendizados](docs/09-decisoes-e-aprendizados.md) | Decisions with alternatives, brand governance, proven usage, lessons<br>🇧🇷 decisões com alternativas, governança da marca, uso comprovado, lições |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/andreia-analyst-extensao-chrome">⬅️ 🧠 <b>AndreIA Analyst</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia"><b>DescoFlow</b> 💬 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | 📍 **🎨 Brand kit para IA** |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
