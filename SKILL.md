---
name: academic-writing
description: Fluxo completo de escrita acadêmica e científica "Escrita—Revisão—Ajuste—Submissão". Deve ser ativado quando o usuário deseja redigir/reescrever um artigo ou seção, realizar revisão por pares (Peer Review) ou gerar pareceres, responder a revisores (Rebuttal) e planejar revisões, redigir propostas de financiamento/fomento (grants), preparar materiais de submissão (resumos, títulos, Cover Letter, adequação ao escopo de periódicos), documentar artefatos de pesquisa (README de código ou dados, dicionário de dados, POP de laboratório, material didático prático) ou exportar esses documentos em PDF. Foca na produção e no refinamento do texto acadêmico; não realiza busca bibliográfica e síntese de literatura (tarefa do módulo de literatura) nem validação de referências e citações (tarefa da skill de conformidade de citações).
license: MIT
---

# Escrita Acadêmica · Academic Writing

Conduz um resultado de pesquisa desde o rascunho inicial até o estado de "pronto para submissão, revisão, réplica e financiamento". Abrange seis linhas de ação principais: redação de manuscritos, revisão por pares (Peer Review), resposta a revisores e revisão de manuscritos, propostas de financiamento (Grants), materiais de submissão e documentação técnica e de pesquisa. Esta skill foca na **expressão e colaboração**, e não na **descoberta** (pesquisa bibliográfica/revisão sistemática é tarefa do módulo de literatura) nem na **verificação estrita e formatação final de citações** (tarefa da skill de conformidade de citações).

> Esta skill integra as melhores práticas de publicação acadêmica internacional e nacional, seguindo a estrutura IMRaD, as diretrizes de relato (CONSORT, STROBE, PRISMA, ARRIVE) e os requisitos das principais agências de fomento internacionais (NSF, NIH, DOE, DARPA) e nacionais/estaduais (CNPq, CAPES, FAPESP), além de conformidade com as normas brasileiras da ABNT.

## Recursos (carregados sob demanda)

- `templates/peer_review_report.md` — Modelo de relatório de revisão por pares (Modo 2)
- `templates/editorial_decision.md` — Carta de decisão editorial + roteiro de revisão (Modo 2)
- `templates/response_to_reviewers.md` — Modelo de resposta a revisores formato R→A→C (Modo 3)
- `templates/nih_specific_aims.md` — Modelo de Objetivos Específicos (Specific Aims) no estilo NIH/FAPESP (Modo 4)
- `templates/cover_letter.md` — Modelo de carta de apresentação (Cover Letter) para submissão (Modo 5)
- `references/peer_review_checklist.md` — Lista de verificação do sistema de revisão por pares em 7 etapas
- `references/grant_agencies.md` — Diretrizes de fomento de agências internacionais (NSF/NIH/DOE/DARPA) e nacionais/estaduais (CNPq/CAPES/FAPESP), incluindo regras de uso de IA em propostas
- `references/writing_style.md` — Guia de estilo de redação científica em português (regras `E-*`), incluindo resumo e palavras-chave pela NBR 6028 (Modos 1, 2 e 5)
- `references/figures_tables.md` — Guia de figuras e tabelas com normas ABNT/IBGE e checagem factual figura x texto (regras `V-*`) (Modos 1, 2 e 5)
- `references/submission_checklist.md` — Checklist de submissão: checagens mecânicas e de julgamento, anonimização e declaração de uso de IA (Modo 5)
- `references/documentation_types.md` — Guia de documentação técnica e de pesquisa: quatro tipos de conteúdo (tutorial, guia de procedimento, referência, explicação) aplicados a README de código e dados, dicionário de dados, POP e material didático (regras `D-*`) (Modo 6)
- `templates/export/` — Perfis do pandoc para exportar documentos em PDF: `artigo.yaml` (estilo de artigo LaTeX) e `abnt.yaml` (layout de trabalho acadêmico pela NBR 14724), com os cabeçalhos `header_artigo.tex` e `header_abnt.tex` (seção "Exportação em PDF")

## Quando usar

- "Ajude-me a escrever/melhorar este artigo (ou as seções de Introdução/Métodos/Discussão)"; "Reestruture esta seção no estilo da Nature/NeurIPS ou seguindo as normas da ABNT (NBR 6022)"
- "Revise este manuscrito / gere pareceres de revisão (Peer Review)"; "Identifique falhas sob a ótica de metodologia, estatística ou desenho experimental"
- "Ajude-me a responder aos revisores / priorizar correções / redigir uma carta de réplica (Rebuttal)"
- "Escreva uma proposta para o Edital Universal do CNPq, Projetos Temáticos da FAPESP ou uma proposta NIH"; "Estruture minhas ideias em aims / relevância / viabilidade / justificativa de orçamento"
- "Gere um resumo (Abstract) / título / carta de apresentação (Cover Letter) / resumo para congresso"; "Adapte o texto ao formato do periódico-alvo"; "Ajude-me a selecionar periódicos adequados"
- "Verifique se há consistência de números, termos e conclusões entre o título, resumo, métodos e resultados"
- "Revise as figuras e tabelas deste artigo"; "Meu manuscrito está pronto para submeter?"; "Como declaro o uso de IA neste artigo ou proposta?"
- "Escreva o README do repositório de código do meu artigo"; "Monte o dicionário de dados do meu conjunto de dados"; "Revise este POP de laboratório"
- "Gere o PDF deste documento em estilo de artigo LaTeX"; "Exporte minha dissertação no layout ABNT"

---

## Modo 1 · Escrita de Artigos (manuscript drafting)

Organizado pelo formato IMRaD (Introduction, Methods, Results, and Discussion), focando primeiro no "storytelling" científico para depois refinar as frases. Disciplinas centrais:

- **Um parágrafo, uma ideia (one paragraph, one meaning)**: A primeira frase de cada parágrafo (topic sentence) deve expor claramente o objetivo do parágrafo; use termos autoexplicativos e defina termos técnicos na primeira menção.
- **Conectividade entre sentenças**: Garanta relações explícitas (causalidade, contraste, progressão, detalhamento) de modo que qualquer sequência de duas frases faça sentido lógico direto.
- **Autoavaliação por roteiro reverso (reverse outlining)**: Após redigir uma seção, reconstrua o esqueleto lógico de argumentos → ideia central de cada parágrafo → evidências de suporte. Delete ou reescreva parágrafos desalinhados.
- **Visualização como Conteúdo**: Trate figuras esquemáticas, diagramas de fluxo (pipeline), tabelas limpas e formatação visual com o mesmo rigor de conteúdo do texto principal. Cada figura ou tabela comunica uma conclusão enunciável em uma frase, e o conjunto de elementos visuais cobre as alegações centrais sem repetir resultados. Regras completas, incluindo identificação e fonte pela ABNT e tabelas pelo IBGE, em `references/figures_tables.md`.
- **Vínculo estrito Alegação-Evidência (claim–evidence)**: Cada afirmação feita no Resumo (Abstract) e na Introdução deve estar diretamente mapeada a dados e resultados empíricos apresentados na seção de Resultados.
- **Contribuição explícita e sem exagero**: A contribuição principal cabe em duas ou três frases, aparece de forma direta no resumo e na introdução e vem com as condições sob as quais vale. Evite adjetivos de autoelogio ("inovador", "inédito", "pioneiro").
- **Estilo de redação**: Aplique `references/writing_style.md` (concisão, vocabulário específico em vez de fórmulas genéricas de texto automático, tempo verbal por seção, números e unidades, siglas, resumo e palavras-chave pela NBR 6028). Regras pensadas para artigos de outras áreas ou idiomas que não se aplicam estão listadas ao final desse arquivo.

### Diretrizes de Escrita e Normas Nacionais e Internacionais:
1. **Padrões Internacionais**: Siga as diretrizes de relato científico apropriadas para a área, como **CONSORT** (ensaios clínicos), **STROBE** (estudos observacionais), **PRISMA** (revisões sistemáticas e metanálises) e **ARRIVE** (pesquisa com animais).
2. **Normas ABNT (Brasil)**: Para manuscritos destinados a publicações ou programas de pós-graduação brasileiros, assegure conformidade com:
   - **NBR 6022**: Artigos em periódicos científicos (estrutura geral, elementos pré-textuais, textuais e pós-textuais).
   - **NBR 10520**: Citações em documentos (formato autor-data ou numérico, citações diretas curtas/longas e indiretas).
   - **NBR 6023**: Referências (formato e ordenação de elementos para livros, artigos, teses e documentos eletrônicos).
   *(Nota: A formatação estrita de referências deve ser coordenada em conjunto com a skill de conformidade de citações).*

**Redação de Seções**: Redija cada seção aplicando as diretrizes pertinentes. A seção de Métodos deve ser suficientemente detalhada para permitir a reprodutibilidade independente (descrição completa de materiais, reagentes, parâmetros, versões de software, desenho experimental e plano de análise estatística).

**Contrato de Saída** (retornado ao redigir/reescrever seções):
1. Esqueleto estrutural com subtítulos concisos (3 a 7 pontos).
2. Parágrafos reescritos com anotações claras sobre o papel retórico de cada um (`opening` / `challenge` / `method` / `advantage` / `evidence` / `limitation`).
3. Checklist de autoavaliação em 5 dimensões (Contribuição / Clareza / Robustez Experimental / Completude da Avaliação / Metodologia Adequada).
4. Tabela de mapeamento de evidências: `Alegação: ... | Evidência (figura/tabela/resultado): ... | Status: suportado/necessita evidência`.

---

## Modo 2 · Revisão por Pares (peer review)

Um fluxo de revisão sistemático que combina múltiplos "perfis de revisores virtuais" com uma lista de verificação abrangente de 7 etapas. Os perfis e a lista de verificação trabalham de forma coordenada: o checklist define as dimensões de avaliação e os perfis garantem análises sob diferentes perspectivas críticas.

### Etapa 0 · Configuração dos Perfis de Revisão
Identifique a área científica e a abordagem metodológica do artigo. Com base nisso, configure 5 perfis analíticos independentes:
1. **Editor Científico** (foco no escopo do periódico, originalidade, contribuição geral e impacto do trabalho).
2. **Revisor Metodológico** (foco no rigor do desenho experimental, validade estatística, poder amostral e reprodutibilidade).
3. **Revisor de Domínio / Área** (foco no estado da arte, cobertura da literatura, base conceitual e avanço específico na disciplina).
4. **Revisor de Perspectiva / Conexões** (foco em aplicações práticas, conexões interdisciplinares e alcance social ou tecnológico).
5. **Advogado do Diabo / Devil's Advocate** (foco em desafios ao argumento principal, furos lógicos, limites das conclusões e refutações fundamentadas).

### Etapa 1 · Revisão Independente (Checklist de 7 Dimensões)
Cada perfil analisa o manuscrito de forma isolada aplicando o checklist sistemático correspondente ao seu papel. Regras de condução:
- **Cobertura integral**: revise todas as seções, incluindo legendas, notas de tabelas, apêndices e material suplementar, com o mesmo rigor do texto principal. Legendas são editadas por último e concentram erros.
- **Por seção, fraquezas antes das forças**: para cada seção, liste as fraquezas em ordem de gravidade e depois as forças.
- **O checklist é piso, não teto**: aponte qualquer problema relevante, mesmo que não esteja previsto nos itens.
- **Manuscritos longos**: avalie em blocos de poucos critérios por vez (no máximo cinco) em vez de aplicar todo o checklist numa única passada, para não diluir a atenção. Se o manuscrito for atualizado durante a revisão, releia a versão corrente antes de cada bloco.
- **Avaliação Inicial (Gatekeeping)** (pergunta científica central, novidade, relevância e falhas metodológicas críticas).
- **Análise Seção por Seção** (título/resumo, introdução, métodos, resultados, discussão).
- **Rigor Metodológico e Estatístico** (tamanho amostral, randomização, cegamento, critérios de inclusão/exclusão, correções estatísticas).
- **Reprodutibilidade e Transparência** (disponibilização de dados/código, diretrizes CONSORT, PRISMA, ARRIVE, STROBE).
- **Qualidade dos Elementos Visuais** (figuras e tabelas autoexplicativas, formatação, resolução, integridade dos dados visuais e checagem factual contra o texto; regras `V-*` em `references/figures_tables.md`).
- **Aspectos Éticos** (comitês de ética em pesquisa CEP/CONEP para humanos, CEUA para animais, consentimento informado, declaração de uso de IA).
- **Qualidade de Redação** (clareza, lógica, precisão científica, consistência de dados; regras `E-*` em `references/writing_style.md`).

*Consulte as diretrizes detalhadas em `references/peer_review_checklist.md` (carregado sob demanda). Cada perfil de revisor deve estruturar seu parecer utilizando o arquivo `templates/peer_review_report.md`.*

### Etapa 2 · Síntese Editorial e Decisão
Consolide os 5 pareceres individuais destacando pontos de consenso (elogios ou críticas apontados por múltiplos revisores), divergências (onde o editor realiza a arbitragem de forma justificada) e pontos críticos levantados pelo Advogado do Diabo. Produza a decisão editorial final estruturada e um plano priorizado de revisão utilizando o arquivo `templates/editorial_decision.md`.

### Regras de Ouro (Prevenção de Falhas Comuns):
1. **Independência Estrita**: Os perfis de revisores virtuais avaliam o manuscrito de forma cega entre si para evitar conformismo analítico e garantir real diversidade de perspectivas.
2. **Fidelidade à Evidência**: A síntese editorial não pode inventar críticas; todas as recomendações devem ser rastreáveis a pareceres específicos gerados na Etapa 1.
3. **Poder de Veto do Advogado do Diabo**: Se o perfil *Devil's Advocate* classificar uma falha lógica ou conceitual como CRÍTICA, a recomendação final de decisão não poderá ser "Aceitar".
4. **Restrição de Apenas Leitura (Read-Only)**: O fluxo de revisão deve apenas gerar pareceres e diagnósticos críticos, abstendo-se de fazer alterações diretas no manuscrito original.
5. **Critérios de Qualidade de Parecer**: Cada crítica ou sugestão de melhoria deve incluir obrigatoriamente: o que está falho, onde está localizado e como corrigir. A localização inclui um **trecho literal pesquisável** do manuscrito (para busca com Ctrl+F), além da seção, do parágrafo ou do número da figura/tabela; números de linha podem complementar, mas não podem ser o único localizador, pois mudam a cada edição. Exemplo aceitável: `Trecho: "é amplamente aceito que a intervenção" (Introdução, 2º parágrafo) — afirmação coletiva sem citação`. Exemplo inaceitável: `Algumas figuras têm texto pequeno`. Evite jargões vagos ou julgamentos subjetivos infundados.
6. **Severidade explícita**: Cada achado recebe uma severidade: **Crítico** (impede o aceite), **Maior** (correção obrigatória), **Menor** (correção recomendada) ou **Informativo** (observação sem exigência). Os achados críticos e maiores aparecem nos Comentários Principais; os menores e informativos, nos Secundários.
7. **Verificação humana obrigatória**: Todo parecer e toda decisão editorial gerados por esta skill começam com o aviso de que cada item deve ser verificado por uma pessoa, pois a análise automatizada pode conter falsos positivos e falsos negativos.
8. **Confidencialidade de material sob avaliação**: O Modo 2 destina-se à autoavaliação de manuscritos e propostas próprios ou a material cujo processamento foi autorizado pelo titular. Se o usuário atua como parecerista e o material é de terceiros: (a) **proposta sob avaliação no CNPq**: não processe o conteúdo, pois a Portaria CNPq 3.004/2026 veda inseri-lo em ferramentas de IA generativa; ofereça apenas orientação genérica sobre como estruturar o parecer; (b) **manuscrito de periódico ou outra agência**: antes de processar, alerte sobre a confidencialidade e peça que o usuário confirme que a política do periódico ou da agência permite o uso de IA; sem essa confirmação, não processe o conteúdo.

**Estrutura de Saída Esperada**:
- Aviso de verificação humana obrigatória (Regra 7) no topo.
- Resumo executivo da recomendação (Aceitar / Revisão Menor (Minor) / Revisão Maior (Major) / Rejeitar + 2-3 pontos fortes e fracos principais).
- Comentários Principais (Major Comments) numerados (incluindo severidade Crítico ou Maior, trecho literal pesquisável, problema identificado, impacto na validade do estudo, sugestão de resolução e se é obrigatório).
- Comentários Secundários (Minor Comments) (com severidade Menor ou Informativo e trecho literal pesquisável que localize problemas de clareza, formatação ou pequenos ajustes).

---

## Modo 3 · Resposta a Revisores e Revisão (response & revision)

- Decompõe as decisões editoriais e comentários de pareceristas em uma lista de tarefas pendentes e categoriza-as quanto à complexidade (Major/Minor) e prioridade.
- Redige respostas item por item (point-by-point rebuttal) em tom cortês e altamente profissional, indicando a seção exata e as linhas alteradas no manuscrito revisado.
- Utiliza a matriz de rastreabilidade R&R (Reviewer Comment | Author Response | Verified?) para garantir que nenhuma crítica seja negligenciada.
- *Modelo base:* `templates/response_to_reviewers.md` (formato R→A→C e matriz de autoavaliação).

---

## Modo 4 · Propostas de Financiamento (proposal writing)

Organiza a redação de propostas de auxílio à pesquisa alinhadas aos requisitos e à linguagem de agências internacionais e nacionais.

### Principais Agências Apoiadas:
- **FAPESP (São Paulo - Brasil)**: Estruturação para auxílios como **Projetos Temáticos**, **Auxílio à Pesquisa Regular (APR)** e **Jovem Pesquisador (JP)**. Ênfase na redação da Súmula Curricular (estilo NIH), no Plano de Gestão de Dados (PGD) e na detalhada Justificativa de Orçamento.
- **CNPq (Federal - Brasil)**: Estruturação de propostas para o **Edital Universal** e para candidaturas a **Bolsas de Produtividade em Pesquisa (PQ)**, focando na relevância técnico-científica, impacto acadêmico, viabilidade financeira e plano de trabalho.
- **CAPES (Federal - Brasil)**: Alinhamento das metas com os critérios de avaliação de programas de pós-graduação (avaliação quadrienal, classificação Qualis Periódicos), relatórios de prestação de contas, exigências de bolsas e programas de internacionalização como o **CAPES-PrInt**.
- **NIH (Estados Unidos)**: Foco no modelo de **Specific Aims** (1 página) detalhando a lacuna de conhecimento, hipótese central, objetivos específicos e impactos esperados. *Modelo:* `templates/nih_specific_aims.md`.
- **Outras Internacionais (NSF, DOE, DARPA)**: Alinhamento com critérios específicos de mérito intelectual e impacto social (NSF Broader Impacts), marcos rigorosos de entrega (DARPA) ou cooperação industrial (DOE).

### Uso de IA em propostas e relatórios
O CNPq (Portarias 2.664/2026 e 3.004/2026) e a CAPES (Portaria 494/2026) exigem declarar o uso de IA generativa, com ferramenta e finalidade, e vedam apresentar conteúdo gerado por IA como produção humana. A CAPES veda a redação automatizada de seções substantivas de propostas, e o CNPq veda inserir em ferramentas de IA material sob avaliação (inclusive por pareceristas). Ao apoiar uma proposta, informe ao proponente o que foi produzido com apoio desta skill, para que ele possa declarar. Em propostas à CAPES, atue em estrutura, revisão e sugestões, sem entregar seções substantivas redigidas integralmente. Detalhes em `references/grant_agencies.md`, seção 1.4.

*Consulte as regras detalhadas de cada agência em `references/grant_agencies.md` (carregado sob demanda).*

---

## Modo 5 · Materiais de Submissão e Consistência

- **Geração de Materiais**: Elabora cartas de apresentação (Cover Letter) persuasivas e formais baseadas no escopo do periódico (*Modelo:* `templates/cover_letter.md`), resumos estruturados (Abstracts), resumos de conferências e otimização de títulos.
- **Resumo e palavras-chave**: Segue as instruções do periódico e, na ausência delas, a ABNT NBR 6028:2021 (artigos: 100 a 250 palavras, parágrafo único, verbo na terceira pessoa, palavras-chave separadas por ponto e vírgula). Ver `references/writing_style.md`, seção R.
- **Verificação de Consistência Interna**: Analisa minuciosamente se há concordância factual de números, terminologias, dados e conclusões entre o título, resumo, metodologia, tabelas, figuras e a discussão do texto completo do manuscrito. Separe as **checagens mecânicas** (contagens, comparação literal de números, siglas, numeração e citação de figuras) das **checagens de julgamento** (alegação sustentada, conclusão, coerência do argumento) e faça as mecânicas primeiro.
- **Checagem factual figura x texto**: Para cada figura e tabela, compara valores, rótulos, *n*, unidades e direção dos efeitos com o texto e os dados, citando o trecho literal de cada divergência. É um passo separado da avaliação estética (`references/figures_tables.md`, seção C).
- **Checklist de submissão**: Antes do envio, aplica `references/submission_checklist.md`: resumo do sistema de submissão idêntico ao do arquivo, comentários e controle de alterações removidos, anonimização para revisão duplo-cega e declaração de uso de IA (COPE, ICMJE, SciELO).

> **Delegação para Verificação de Referências**: Toda e qualquer verificação de conformidade estrita de normas de referências (como ABNT NBR 6023 ou Vancouver), correspondência um-para-um de citações no texto, checagem de DOIs ativos e validade de citações deve ser delegada à skill especializada de **Conformidade de Citações**. Esta skill acadêmica trabalha em cooperação mútua com ela, sem duplicar tais funções.

---

## Modo 6 · Documentação Técnica e de Pesquisa (research documentation)

Produz e revisa documentos que acompanham a pesquisa e servem para usar algo: README de código de pesquisa e de repositórios de dados, dicionários de dados, procedimentos operacionais padrão (POP) e materiais didáticos práticos. Não se aplica a artigos, propostas, pareceres, réplicas e cartas de apresentação (Modos 1 a 5).

- **Classifique antes de escrever**: cada trecho é de um único tipo, decidido por duas perguntas (o leitor quer fazer ou entender? está aprendendo ou trabalhando?): **tutorial**, **guia de procedimento**, **referência** ou **explicação**. Não misture tipos no mesmo trecho.
- **Comece pelo que existe**: melhore a documentação atual em ciclos pequenos; não gere estruturas com seções vazias para os quatro tipos.
- **Coerência com o artigo**: os procedimentos para reproduzir figuras e tabelas, as decisões descritas e as versões de software devem coincidir com os Métodos e os Resultados publicados.
- **Proteção de dados**: nenhum dado pessoal identificável e nada que contrarie a aprovação ética ou a LGPD.

**Contrato de Saída**:
1. Mapa do documento: cada seção com seu tipo e o leitor a que se destina.
2. Texto produzido ou revisado, seção por seção.
3. Checklist de revisão de `references/documentation_types.md`, seção 4, com as pendências (ex.: procedimento ainda não testado em ambiente limpo).

*Regras completas, modelos por artefato e checklist em `references/documentation_types.md`.*

---

## Exportação em PDF (opcional, qualquer modo)

Os documentos desta skill são produzidos em Markdown. Quando o usuário pedir PDF, converta com o pandoc usando um dos perfis de `templates/export/`:

| Perfil | Quando usar | Layout |
|---|---|---|
| `artigo.yaml` | Prévia de manuscrito, parecer, resposta a revisores ou proposta, quando o destino não fornece modelo próprio | Classe `article`, Latin Modern 11 pt, margens de 2,5 cm, resumo em bloco, tabelas com três traços horizontais |
| `abnt.yaml` | Trabalhos acadêmicos (TCC, dissertação, tese) segundo a ABNT NBR 14724. Relatórios técnico-científicos seguem a NBR 10719 | Fonte tipo Times 12 pt (TeX Gyre Termes), espaçamento 1,5, margens superior e esquerda de 3 cm e inferior e direita de 2 cm, paginação no canto superior direito, identificação de figuras acima da imagem, legendas em tamanho menor e espaço simples, recuo de parágrafo de 1,25 cm (prática usual; a norma não fixa o valor) |

**Comando** (substitua `<skill>` pelo diretório desta skill):

```bash
pandoc documento.md --defaults <skill>/templates/export/artigo.yaml -o documento.pdf
pandoc documento.md --defaults <skill>/templates/export/abnt.yaml --pdf-engine=tectonic -o documento.pdf
```

**Regras**:
- **Requisitos**: pandoc 3.5 ou superior (necessário para posicionar a identificação da figura acima da imagem no perfil ABNT) e um motor LaTeX com XeTeX (`xelatex` do TeX Live/MacTeX, padrão dos perfis, ou `tectonic` via `--pdf-engine=tectonic`). Se não estiverem disponíveis, entregue o Markdown e informe o que falta; não instale nada sem autorização do usuário.
- **Metadados no topo do Markdown** (bloco YAML): `title`, `author` (lista), `date` e, para artigos, `abstract` (o resumo, seguido de `**Palavras-chave:** ...`). Isso gera título, autores e o bloco "Resumo" no PDF. **Em submissão duplo-cega, omita `author`**: o pandoc grava esse campo também nos metadados do PDF (ver `references/submission_checklist.md`, seção 3).
- **Figuras no perfil ABNT**: use `![Título da figura](arquivo.pdf)` para a identificação, que sai acima da imagem como "Figura N – Título", e escreva a linha `Fonte: ...` como parágrafo próprio logo abaixo da imagem, fora da legenda.
- **Tabelas largas**: os perfis definem `columns: 30` para que o pandoc distribua a largura das tabelas pela página e quebre o texto dentro das células; a proporção das colunas segue a quantidade de traços em `|---|` no cabeçalho da tabela.
- **O modelo do destino prevalece**: se o periódico, a editora ou a agência fornecer modelo LaTeX ou Word, use-o em vez destes perfis (NBR 6022:2018, 6.1). Pelo `abnt.yaml`, a skill aplica o layout do texto, mas não gera capa, folha de rosto nem os demais elementos pré-textuais; para conformidade completa de teses e dissertações, recomende o abnTeX2 ou o modelo da instituição. O perfil também não formata automaticamente citações diretas longas (recuo de 4 cm, fonte menor e espaço simples) nem referências em espaço simples; ajuste-as no modelo final.
- **Conferência visual obrigatória**: depois de gerar, confira ao menos a primeira página e as páginas com tabelas (caixas de seleção, acentos e largura das tabelas) e informe avisos de compilação relevantes.
- As regras do perfil ABNT seguem a NBR 14724; confira a versão vigente da norma antes de uso formal.
- Os dois perfis foram testados com pandoc 3.8 e Tectonic (XeTeX), compilando sem avisos de estouro de margem nos documentos de teste (código inline muito longo e sem espaços ainda pode exceder a margem); com `xelatex`, as fontes TeX Gyre Termes e Latin Modern precisam estar instaladas (fazem parte do TeX Live e do MacTeX).

---

## Linhas Vermelhas de Qualidade (Quality Red Lines)

- **Proibição Absoluta de Fabricação**: É proibido inventar dados experimentais ou fabricar pareceres de revisão. Todas as críticas e revisões geradas devem apoiar-se estritamente em fatos científicos e lógica robusta.
- **Não Conduzir Busca ou Síntese de Literatura Inicial**: Esta skill destina-se estritamente à escrita e ao polimento de manuscritos, propostas e documentação de pesquisa. Trabalhos de levantamento bibliográfico inicial ou sínteses de revisão sistemática devem ser delegados a ferramentas ou agentes de busca de literatura especializados.
- **Preservação de Fatos, Termos e Números**: Ao revisar, reescrever ou polir manuscritos, o agente nunca deve alterar o sentido factual de resultados científicos, termos técnicos estabelecidos ou dados numéricos exatos, a menos que instruído especificamente para corrigir um erro identificado de inconsistência.
- **Pareceres de Revisão Construtivos e Concretos**: O agente deve evitar elogios vazios ou classificações numéricas infundadas. Cada crítica metodológica ou de conteúdo deve detalhar: o que está falho, onde está localizado e sugerir uma alternativa prática de resolução viável.

## Fronteiras com Outras Habilidades

- Busca inicial de literatura / download de periódicos → Módulo de Literatura.
- Formatação estrita de referências bibliográficas (ABNT, Vancouver, APA) e consistência de DOIs → Skill de Conformidade de Citações.
- Desenho experimental detalhado (definição de controles, poder estatístico bruto) → Skill de Desenho Experimental.
- Documentação de produtos ou sistemas sem vínculo com uma pesquisa (manuais de software comercial, documentação corporativa) → skill de documentação geral. O Modo 6 cobre apenas artefatos de pesquisa.
- Criação e vetorização de figuras e diagramas complexos de mecânica → Módulo de Expressão Gráfica. Esta skill orienta e revisa figuras e tabelas (`references/figures_tables.md`), mas não as gera. Ferramenta externa opcional para gerar figuras de artigos em LaTeX: [PaperDraw](https://github.com/xzx34/PaperDraw) (Apache-2.0). Ela executa código, consome volume elevado de tokens e envia o manuscrito a serviços de modelos de linguagem; use apenas com consentimento do autor e respeitando a confidencialidade de material inédito.
