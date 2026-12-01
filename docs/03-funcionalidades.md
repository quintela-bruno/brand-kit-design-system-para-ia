# 03 — Catálogo do kit

> Retrato de novembro de 2026. O que cada artefato contém e para que serve. Nenhum artefato é reproduzido aqui.

## 1. Visão geral

| Artefato | Formato | Para quê |
|---|---|---|
| README do kit | Markdown | por que o kit existe, árvore de arquivos, instruções por ferramenta de IA, setup técnico de fontes e Tailwind, referência rápida |
| Especificação de design system | Markdown, 13 seções | contexto principal para a IA gerar interfaces |
| Guia de marca para conteúdo | Markdown, 7 seções | contexto para a IA gerar copy, posts, e-mails, landing pages e roteiros |
| Tokens | CSS custom properties (cerca de 80) | valores importáveis em qualquer projeto |
| Fontes | CSS com 5 `@font-face` + arquivos de fonte (não publicados) | carregar as fontes da marca com fallback |
| Configuração Tailwind | JavaScript | estender o tema com cores, famílias, raios e sombras da marca |
| Componentes de referência | React (JSX) | padrão vivo para a IA ler e imitar |
| Sistema de documentos | HTML/CSS + scripts PowerShell + guia | e-books, guias e relatórios A4 prontos para PDF |
| Prompts | Markdown | imagens de login e logo de submarca para produtos internos |
| Protótipos e especificações de tela | HTML/CSS + Markdown | telas de login de dois produtos internos, prontas para implementar |
| Material de contexto | Markdown | narrativa institucional, perfil de posicionamento, manual de redes sociais |

## 2. Especificação de design system (Markdown)

O arquivo mais importante do kit. Cada seção foi escrita para que um LLM consiga aplicar a regra sem ver o manual
original.

| Seção | Conteúdo |
|---|---|
| 1. Sobre a marca | personalidade, slogan, pilares, linhas de produto |
| 2. Cores | primárias (uso em cerca de 90% dos casos), secundárias com uso semântico (alerta, preço, IA, erro), tons do verde, escala de neutros, regras de uso em fundo claro, escuro e dark mode |
| 3. Tipografia | papel de cada família, pesos, fallback público, escala de 9 níveis com tamanho, peso e letter-spacing, regras (corpo nunca em negrito, CTA sempre em negrito) |
| 4. Espaçamento | escala fixa e paddings por contexto (card, grid, página, seção) |
| 5. Raios | 6 tokens e a regra derivada do ícone da marca |
| 6. Sombras | 6 tokens, dois deles com a cor da marca |
| 7. Componentes | botões (7 variantes × 4 tamanhos, com hover, pressed e disabled), inputs, cards, badges, barra de progresso, alertas (4 tipos), navbar, avatar |
| 8. Ícone da marca | anatomia descrita em texto (forma, rotação, cantos, cores por fundo) |
| 9. Fotografia | direção de imagem e o que nunca usar |
| 10. Tom de voz | princípios (direto, informal, empoderador, pop), contrações, verbos de ação, exemplos de CTA certos e errados |
| 11. Tailwind | configuração recomendada |
| 12. Cheatsheet | classes utilitárias compostas para botão, card, badge, input e alerta |
| 13. Padrões de layout | landing page de aquisição, home do aluno, sala de aula |

## 3. Guia de marca para conteúdo por IA

Abre com uma instrução explícita para a IA ler o arquivo antes de gerar qualquer conteúdo da marca e segue em sete
partes: quem é a marca, tom de voz (princípios, CTAs que a marca usa e que nunca usa, tom por produto, emojis e
referências culturais), público-alvo por segmento, identidade visual resumida, diretrizes para redes sociais
(princípios, estrutura de conteúdo, formatos por plataforma), produtos e ofertas, e referências técnicas para os outros
arquivos do kit. Foi gerado com Claude a partir do material do kit, num branch próprio, e entrou por pull request.

## 4. Camada técnica

| Arquivo | Conteúdo |
|---|---|
| Tokens CSS | cerca de 80 variáveis em grupos: cores da marca, tons do verde, 10 neutros (com aliases), famílias e pesos, escala de texto, 10 passos de espaçamento, 9 raios (escala, pílula, marca e por componente), 6 sombras, 3 transições, alturas de botão, input e card |
| Fontes CSS | 5 faces declaradas (texto em três pesos e display), com caminhos ajustáveis conforme a pasta do projeto |
| Tailwind | namespace de cores da marca com tons, famílias `sans` e `display` com fallback público, raios e sombras nomeados |
| Componentes React | objeto de tokens, 8 ícones em SVG, logo em tamanhos e variantes, Button, Input, Badge, Card, Avatar (com status), Progress, Alert, Toggle, Chip, Navbar, CourseCard e PricingCard, e uma página de showcase com todos |

Os componentes de domínio (card de curso com progresso, card de preço com plano recomendado) existem para a IA
entender padrões do negócio, não só primitivos de UI.

## 5. Sistema de documentos A4

Extraído de um e-book real (um "Top 10" de temas de redação), para que todo documento novo mantenha a mesma linguagem
visual.

| Parte | Conteúdo |
|---|---|
| Princípios | tipografia dominante em caixa alta, verde como acento com parcimônia, layout assimétrico, pronto para impressão, self-contained |
| Identidade | quando usar o logo preto ou branco, tamanhos padrão, paleta com uma cor por eixo temático, hierarquia tipográfica de 9 níveis, raios e sombras |
| Layout | página A4 full-bleed com `@page` sem margem, wrapper de preview que some na impressão, paddings por tipo de página |
| Componentes | capa (título em três linhas: sólido, contorno e acento), página de tema (faixa, número gigante em contorno, corpo em duas colunas com marcadores A/B/C, card de dado-chave com gradiente, callout de modelo, faixa escura de repertório), contracapa (CTA, oferta, redes), tags por eixo |
| Padrões de conteúdo | estrutura narrativa de cada tema e densidade por bloco (palavras por seção) |
| Workflows | criar documento a partir do template, gerar PDF por navegador headless, gerar capa em PNG 2x, gerar versão branca do logo, embutir imagem em base64 |
| Checklist | identidade, layout, conteúdo, acessibilidade (contraste WCAG AA, `alt`, links seguros) e saídas |
| Antipadrões | dez erros comuns com o motivo (inverter logo por filtro, misturar fontes display, cores fora da paleta, margem no `@page`, imagem crítica por CDN sem fallback, títulos com mais de três linhas, clichês de texto) |

## 6. Prompts

| Prompt | Estrutura |
|---|---|
| Imagem da tela de login do DescoFlow | o que a imagem precisa comunicar, diferença de paleta em relação ao outro produto, 4 conceitos (um recomendado), headlines para sobrepor em HTML (nunca dentro da imagem), o que fazer depois de gerar |
| Imagem da tela de login do Desco Business | o que comunicar, regras de marca comuns aos conceitos, 3 conceitos, headlines em HTML, pós-geração |
| Logo de submarca do Desco Business | aviso de que gerador de imagem não desenha logo, anatomia do logo mestre medida no arquivo oficial, 4 conceitos (do mais ao menos invasivo), especificação técnica e uma ressalva de governança |

Padrões comuns: o texto vai em HTML por cima da imagem (gerador de imagem erra tipografia), e cada prompt declara as
regras de marca antes dos conceitos.

## 7. Protótipos e especificações de tela

| Produto | Protótipos | Especificação |
|---|---|---|
| DescoFlow | 4 variações (fluxo, canais, passagem de bastão, tempo real); a terceira foi aprovada | especificação de construção com assets, tokens, layout (inclusive o véu de três gradientes sobre a imagem), textos exatos, comportamento a preservar, HTML de referência, integração no frontend e checklist; **implementada em produção em setembro de 2026**, com errata registrada no topo |
| Desco Business | 4 variações + tela aprovada | especificação com entrada única pelo Google (sem campo de senha), grid, painéis, estados, acessibilidade, HTML de referência, nota para implementação em React e checklist |

## 8. Material de contexto

| Documento | Para quê |
|---|---|
| Narrativa institucional | a mesma história da marca em três tons (reflexivo, jornalístico, lúdico), com os mesmos fatos e fontes listadas, para a IA escolher o registro conforme o canal |
| Perfil de posicionamento | modelo, posicionamento e personas por segmento, para dar contexto de público a quem gera conteúdo (não reproduzido aqui por ser estratégico) |
| Manual de redes sociais | guia de formatos e algoritmos por plataforma, com dados públicos de 2025–2026 e fontes declaradas |
