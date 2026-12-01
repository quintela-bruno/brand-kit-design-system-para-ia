# 01 — Visão geral e escopo

> Retrato de novembro de 2026. Este documento descreve o sistema; a paleta, as fontes proprietárias, o manual da marca
> e os prompts não são reproduzidos.

## Contexto

Em 2026, boa parte das interfaces internas e das peças de conteúdo da edtech passou a nascer em ferramentas de
desenvolvimento com IA: Claude Code, Lovable, Cursor, v0, Bolt e similares. Essas ferramentas geram código funcional em
minutos, mas **não sabem como a marca se parece**. Sem contexto, produzem o visual genérico de sempre: fonte padrão,
cantos retos, azul corporativo, textos formais. Cada pessoa corrigia à mão, cada projeto saía de um jeito.

O manual oficial da marca existia, mas em formatos feitos para pessoas (PDF de direção de arte, documento de redes
sociais), não para um modelo de linguagem ler e aplicar.

## O problema

| Sintoma | Efeito |
|---|---|
| IA gera interface sem identidade | retrabalho visual em todo projeto novo |
| Manual em PDF e .docx | a IA não consegue usar como contexto; humanos copiam valores errados |
| Cada ferramenta aceita contexto de um jeito | sem um padrão, cada pessoa improvisava o prompt |
| Valores de marca espalhados | cores e raios "parecidos" mas diferentes em cada produto |
| Tom de voz não documentado para interface | botões e mensagens em linguagem formal, fora da personalidade da marca |

## Objetivo

Um kit de identidade visual **legível por máquina e por gente**, que qualquer ferramenta de IA consiga consumir para
gerar interfaces, documentos e conteúdo já dentro da marca, com:

1. contexto semântico (o que cada cor, fonte e componente significa e quando usar);
2. ativos técnicos prontos para importar (tokens, configuração de framework, componentes de referência);
3. instruções de uso por ferramenta;
4. padrões para além de telas: documentos impressos, imagens geradas por IA e telas de login de produtos internos.

## Público

| Público | Uso |
|---|---|
| Desenvolvedores e analistas que usam AI coding | apontam a ferramenta para o kit e geram telas no padrão |
| Times de conteúdo e pedagógico | geram e-books, guias e relatórios A4 com o sistema de documentos |
| Quem cria produto interno | parte de protótipos e especificações fechadas de tela |
| Agentes de IA de conteúdo | leem o guia de marca antes de escrever copy, post, e-mail ou roteiro |

## Escopo

### Dentro

- Especificação de design system em Markdown, escrita para servir de contexto a um LLM.
- Guia de marca para geração de conteúdo por IA (tom de voz, público, regras por formato).
- Tokens em CSS custom properties, configuração Tailwind e declaração de fontes.
- Biblioteca de componentes React de referência visual.
- Sistema de documentos A4 com template HTML/CSS, scripts de exportação e checklist.
- Prompts de imagem e de logo para produtos internos, com regras de marca embutidas.
- Protótipos e especificações de construção de telas de login de dois produtos internos.
- Material de contexto: narrativa institucional, perfil de posicionamento e um manual de redes sociais.

### Fora

| Fora | Por quê |
|---|---|
| Pacote publicado (npm) ou biblioteca de componentes de produção | o kit é referência e contexto; cada projeto importa os tokens e adapta |
| Ferramenta de design (Figma) como fonte da verdade | a fonte da verdade para a IA é o texto e o token |
| Redesenhar a marca mestre | o kit aplica o guia oficial; propostas de submarca vão ao time de design |
| Infraestrutura, deploy ou dados | não se aplica: o kit é um conjunto de arquivos |

## Requisitos

- **Um arquivo de entrada principal** que, sozinho, dê à IA contexto suficiente (cores com nome e uso, tipografia,
  componentes, tom de voz, layouts).
- **Mesmos valores em todos os formatos**: o que está no Markdown é o que está no CSS, no Tailwind e no componente.
- **Fallback público** para fontes proprietárias, para que o resultado funcione mesmo sem os arquivos de fonte.
- **Regras com exemplo do certo e do errado**, porque a IA aprende melhor por contraste.
- **Checklists de aceite** nos artefatos que viram entrega (documento A4, tela de login).
- **Acessibilidade** declarada: contraste WCAG AA nos documentos, estados e foco nas telas.
