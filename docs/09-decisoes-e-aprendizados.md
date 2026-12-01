# 09 — Decisões, governança e aprendizados

> Retrato de novembro de 2026.

## 1. Decisões

| Decisão | Alternativa descartada | Por quê |
|---|---|---|
| **Markdown como formato principal** | PDF ou Figma como fonte | é o formato que todo LLM lê bem e que cabe em arquivo de contexto, regra de editor ou prompt |
| **Três camadas** (semântica, técnica, aplicações) | só tokens | token sem significado leva a IA a usar a cor certa no lugar errado; significado sem token leva a valores aproximados |
| **Mesmos valores em quatro formatos** (Markdown, CSS, Tailwind, objeto de tokens do JSX) | um formato só | cada ferramenta e cada stack consome um formato diferente |
| **Instruções por ferramenta** | um prompt genérico | Claude Code, Cursor, Lovable e v0 aceitam contexto de formas diferentes; o kit entrega a granularidade que cada uma aceita |
| **Fallback público para as fontes** | exigir as fontes proprietárias | o código gerado precisa funcionar em qualquer máquina e em ferramentas que não aceitam upload |
| **Exemplos certos e errados** de tom de voz e de CTA | só a regra | o contraste reduz a interpretação livre do modelo |
| **Componentes de domínio** (card de curso, card de preço) na referência | só primitivos | a IA passa a gerar telas do negócio no padrão, não só botões |
| **Texto sobreposto em HTML**, nunca dentro da imagem gerada | pedir o texto ao gerador de imagem | geradores de imagem erram tipografia e não respeitam a fonte da marca |
| **Especificação fechada antes de implementar tela** | entregar só o protótipo | quem implementa (pessoa ou IA) recebe assets, tokens, textos exatos, estados e checklist sem precisar perguntar |
| **Errata no topo** quando a implementação diverge | reescrever a especificação | preserva o que foi aprovado e deixa claro o que a realidade corrigiu |
| **Documento A4 em HTML self-contained** | ferramenta de diagramação | versionável, gerável por IA e exportável por script, sem dependência de caminho ou CDN |

## 2. Governança

- **A marca mestre não é redesenhada pelo kit.** O prompt de logo de submarca traz uma ressalva explícita: conceitos que
  mexem no símbolo da marca vão ao time de design para escolha; o conceito de "assinatura de submarca" resolve sem
  depender de aprovação. O kit aplica o guia oficial; não o substitui.
- **Uma fonte por valor.** O mesmo valor aparece em vários formatos, mas a origem é a especificação, derivada do guia
  oficial. Nos produtos que consomem o kit, a regra se repete: no DescoFlow, por exemplo, as cores da marca vivem em
  exatamente dois lugares do frontend (tokens CSS e um módulo TypeScript).
- **Fontes proprietárias com uso restrito** a projetos da empresa, declarado no próprio kit.
- **Checklists de aceite** nos artefatos de entrega (documento A4 e telas), incluindo acessibilidade.
- **Mudança por pull request**: o guia de marca para conteúdo foi gerado com IA num branch próprio e entrou por pull
  request.

## 3. Uso comprovado

- A tela de login do DescoFlow foi desenhada a partir dos prompts e protótipos do kit e entrou em produção em setembro
  de 2026. A implementação confrontou a especificação com o sistema real (por exemplo, o campo de acesso era e-mail, não
  usuário) e as correções voltaram ao kit como errata.
- A tela de login do Desco Business foi especificada com entrada única pelo Google, pronta para implementação em React.
- O sistema de documentos nasceu de um e-book real e virou template para os próximos.

## 4. Aprendizados

1. **A IA precisa de significado, não só de valores.** "Use este verde" é ambíguo; "este verde é para CTA, badge e
   destaque, nunca para fundo de texto longo" é aplicável.
2. **Cada ferramenta tem seu canal de contexto.** O mesmo conteúdo precisa ser empacotado em arquivo inteiro, regra
   resumida ou trecho de prompt.
3. **Gerador de imagem não desenha logo nem texto.** Logo se desenha em ferramenta vetorial a partir da anatomia medida;
   texto vai em HTML.
4. **Especificação sem errata envelhece mal.** A implementação sempre descobre algo; registrar no topo mantém o documento
   útil para a próxima tela.
5. **Antipadrão com motivo ensina mais que regra.** "Não inverta o logo por filtro, porque destrói o símbolo" evita o erro
   em vez de só proibi-lo.
