# 02 — Arquitetura do kit

> Retrato de novembro de 2026. Como o kit é organizado em camadas e como cada ferramenta de IA o consome.

## 1. Camadas

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph fonte["Fonte de autoridade   "]
        guia["Guia oficial da marca (PDF de direção de arte, fora do texto público)"]
    end

    subgraph semantica["Camada semântica (para o modelo ler)   "]
        ds["Especificação de design system em Markdown (13 seções)"]
        brand["Guia de marca para conteúdo por IA"]
        ctx["Contexto: narrativa institucional em 3 tons, posicionamento, manual de redes"]
    end

    subgraph tecnica["Camada técnica (para o código importar)   "]
        tok["Tokens: cerca de 80 CSS custom properties"]
        tw["Configuração Tailwind (cores, fontes, raios, sombras)"]
        ff["Declaração de fontes (5 faces) com fallback público"]
        jsx["Componentes React de referência (13 + 8 ícones + página de showcase)"]
    end

    subgraph aplicacoes["Aplicações (padrões prontos)   "]
        docs["Sistema de documentos A4: template, scripts, checklist"]
        prompts["Prompts de imagem e de logo"]
        proto["Protótipos e especificações de telas de login"]
    end

    guia --> ds & brand
    ds --> tok & tw & jsx
    tok --> docs & proto
    brand --> prompts
    ds --> prompts

    class guia ext
    class ds destaque
    class brand,ctx dados
    class tok,tw,ff,jsx,docs,prompts,proto app
    style fonte fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style semantica fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style tecnica fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style aplicacoes fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Camada | Pergunta que responde | Quem consome |
|---|---|---|
| Semântica | "o que é esta cor, quando uso este componente, como a marca fala?" | o LLM, como contexto |
| Técnica | "qual é o valor exato e como importo no projeto?" | o código gerado |
| Aplicações | "como fica um documento, uma imagem ou uma tela completa?" | quem precisa de um ponto de partida já aprovado |

## 2. Por que três camadas

1. **O Markdown dá significado.** Um token solto ("um verde") não diz que ele é para CTA e nunca para fundo de texto
   longo. A especificação em Markdown nomeia cada valor, diz o uso e traz regras e contraexemplos. É o arquivo mais
   importante para a IA.
2. **Os tokens dão precisão.** Com eles, o código gerado já importa as fontes certas e usa variáveis e classes da marca
   em vez de valores aproximados.
3. **Os componentes dão um padrão vivo.** A IA lê componentes existentes e gera novos no mesmo estilo (estados,
   transições, variantes), em vez de inventar.

## 3. Consumo por ferramenta

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    kit["Kit na raiz do projeto"] --> cc["Claude Code: o CLAUDE.md do projeto aponta para a especificação e os tokens"]
    kit --> cur["Cursor: arquivo de regras com globs por extensão referencia especificação, tokens, Tailwind e componentes"]
    kit --> lov["Lovable: especificação colada no prompt inicial, fontes enviadas como assets, CSS de tokens no projeto"]
    kit --> v0["v0: seções essenciais condensadas no prompt"]
    kit --> gen["Outras (Bolt, Replit): arquivo de contexto se aceito, senão seções 1 a 7 no prompt"]
    cc & cur & lov & v0 & gen --> ui["Interface gerada já na identidade"]

    class kit destaque
    class cc,cur,lov,v0,gen ia
    class ui canal
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Ferramenta | Mecanismo de contexto | Estratégia do kit |
|---|---|---|
| Claude Code | lê arquivos de contexto na raiz do projeto | uma instrução no `CLAUDE.md` apontando para a especificação, os tokens e as fontes |
| Cursor | arquivos de regras com escopo por glob | regra aplicada a `.tsx`, `.jsx`, `.css` e `.html`, com as regras principais resumidas e referências aos arquivos |
| Lovable | prompt inicial e arquivos do projeto | especificação completa no primeiro prompt + upload das fontes + CSS de tokens |
| v0 | só prompt | versão condensada (cores, tipografia, raios, botão, tom) |
| Genérico | varia | árvore de decisão: arquivo de contexto, prompt, Tailwind ou CSS puro |

O mesmo conteúdo é entregue em **granularidades diferentes** conforme o que a ferramenta aceita: arquivo inteiro,
regras resumidas ou trecho condensado.

## 4. Organização dos tokens

Os tokens seguem uma nomenclatura com prefixo curto da marca e uma categoria por grupo:

| Grupo | Conteúdo | Notas |
|---|---|---|
| Cores da marca | 3 primárias, 5 secundárias com uso semântico, 3 tons do verde principal | a especificação diz que as primárias cobrem cerca de 90% dos casos |
| Neutros | escala de 10 passos, do fundo de página ao fundo escuro | cada passo com uso declarado (borda, placeholder, texto secundário) |
| Tipografia | famílias (texto e display), pesos e escala de 9 níveis com tamanho, peso e letter-spacing | letter-spacing negativo em títulos é regra de marca |
| Espaçamento | escala fixa de 10 valores | paddings e gaps derivados dela |
| Raios | 4 níveis, pílula e o raio "da marca", mais raios por componente (botão, card, input) | derivado do ícone da marca; nunca cantos 100% retos |
| Sombras | 4 neutras + 2 com a cor da marca (hover de CTA e glow) | |
| Transições | curvas e durações padronizadas | usadas por botões e cards |
| Componentes | alturas de botão por tamanho, input, card | |

Os mesmos valores aparecem na especificação em Markdown, no CSS, na configuração Tailwind (sob um namespace próprio de
cores, raios e sombras) e no objeto de tokens dos componentes React.

## 5. Sistema de documentos

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    t["Template HTML/CSS A4 (página 210 x 297 mm, full-bleed)"] --> c["Conteúdo trocado por seção, classes mantidas"]
    c --> b["Imagens e logos embutidos em base64"]
    b --> pdf["Script: PDF via navegador headless"]
    b --> png["Script: capa em PNG 2x por screenshot + recorte"]
    logo["Script: versão branca do logo preservando o verde"] --> b
    pdf & png --> ck["Checklist: identidade, layout, conteúdo, acessibilidade, saídas"]

    class t destaque
    class c,b,pdf,png,logo app
    class ck obs
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Decisões do sistema de documentos:

- **HTML + CSS como fonte**, PDF como saída: o mesmo arquivo serve para preview no navegador e impressão A4.
- **Self-contained**: imagens críticas embutidas em base64 para não depender de caminho relativo nem de CDN.
- **Fontes públicas de display e texto** (Anton e DM Sans), com a fonte proprietária como preferência quando instalada.
- **Página como componente**: cada página tem tamanho fixo, `overflow` escondido para cortar formas decorativas e quebra
  de página explícita.
- **Regras de logo com motivo**: inverter o logo por filtro CSS destrói o símbolo; por isso existe um script que gera a
  versão branca preservando a cor do símbolo.

## 6. Especificações de tela

As telas de login de dois produtos internos (o DescoFlow, documentado em `descoflow-atendimento-omnichannel-ia`, e o
Desco Business, documentado em `desco-business-plataforma-kpis`, neste portfólio) seguem o mesmo fluxo:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    p["Prompt de imagem com 3 a 4 conceitos"] --> v["Protótipos HTML por conceito"]
    v --> esc["Escolha do conceito"]
    esc --> spec["Especificação de construção fechada: assets, tokens, layout, textos exatos, estados, HTML de referência, checklist de aceite"]
    spec --> impl["Implementação no produto"]
    impl --> err["Errata: o que a implementação corrigiu na especificação"]

    class p,v ia
    class esc canal
    class spec destaque
    class impl app
    class err dados
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

A especificação é escrita para ser entregue a quem implementa (pessoa ou IA) sem conversa adicional. Quando a
implementação real diverge, a divergência volta para o documento como **errata** no topo, em vez de reescrever o texto
original.
