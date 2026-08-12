---
name: academic-writing
description: Fluxo completo de escrita acadêmica e científica "Escrita—Revisão—Ajuste—Submissão". Deve ser ativado quando o usuário deseja redigir/reescrever um artigo ou seção, realizar revisão por pares (Peer Review) ou gerar pareceres, responder a revisores (Rebuttal) e planejar revisões, redigir propostas de financiamento/fomento (grants) ou preparar materiais de submissão (resumos, títulos, Cover Letter, adequação ao escopo de periódicos). Foca na produção e no refinamento do texto acadêmico; não realiza busca bibliográfica e síntese de literatura (tarefa do módulo de literatura) nem validação de referências e citações (tarefa da skill de conformidade de citações).
license: MIT
---

# Escrita Acadêmica · Academic Writing

Conduz um resultado de pesquisa desde o rascunho inicial até o estado de "pronto para submissão, revisão, réplica e financiamento". Abrange cinco linhas de ação principais: redação de manuscritos, revisão por pares (Peer Review), resposta a revisores e revisão de manuscritos, propostas de financiamento (Grants) e materiais de submissão. Esta skill foca na **expressão e colaboração**, e não na **descoberta** (pesquisa bibliográfica/revisão sistemática é tarefa do módulo de literatura) nem na **verificação estrita e formatação final de citações** (tarefa da skill de conformidade de citações).

> Esta skill integra as melhores práticas de publicação acadêmica internacional e nacional, seguindo a estrutura IMRaD, as diretrizes de relato (CONSORT, STROBE, PRISMA, ARRIVE) e os requisitos das principais agências de fomento internacionais (NSF, NIH, DOE, DARPA) e nacionais/estaduais (CNPq, CAPES, FAPESP), além de conformidade com as normas brasileiras da ABNT.

## Recursos (carregados sob demanda)

- `templates/peer_review_report.md` — Modelo de relatório de revisão por pares (Modo 2)
- `templates/editorial_decision.md` — Carta de decisão editorial + roteiro de revisão (Modo 2)
- `templates/response_to_reviewers.md` — Modelo de resposta a revisores formato R→A→C (Modo 3)
- `templates/nih_specific_aims.md` — Modelo de Objetivos Específicos (Specific Aims) no estilo NIH/FAPESP (Modo 4)
- `templates/cover_letter.md` — Modelo de carta de apresentação (Cover Letter) para submissão (Modo 5)
- `references/peer_review_checklist.md` — Lista de verificação do sistema de revisão por pares em 7 etapas
- `references/grant_agencies.md` — Diretrizes de fomento de agências internacionais (NSF/NIH/DOE/DARPA) e nacionais/estaduais (CNPq/CAPES/FAPESP)

## Quando usar

- "Ajude-me a escrever/melhorar este artigo (ou as seções de Introdução/Métodos/Discussão)""Reestruture esta seção no estilo da Nature/NeurIPS ou seguindo as normas da ABNT (NBR 6022)"
- "Revise este manuscrito / gere pareceres de revisão (Peer Review)""Identifique falhas sob a ótica de metodologia, estatística ou desenho experimental"
- "Ajude-me a responder aos revisores / priorizar correções / redigir uma carta de réplica (Rebuttal)"
- "Escreva uma proposta para o Edital Universal do CNPq, Projetos Temáticos da FAPESP ou uma proposta NIH" "Estruture minhas ideias em aims / relevância / viabilidade / justificativa de orçamento"
- "Gere um resumo (Abstract) / título / carta de apresentação (Cover Letter) / resumo para congresso""Adapte o texto ao formato do periódico-alvo""Ajude-me a selecionar periódicos adequados"
- "Verifique se há consistência de números, termos e conclusões entre o título, resumo, métodos e resultados"

---

## Modo 1 · Escrita de Artigos (manuscript drafting)

Organizado pelo formato IMRaD (Introduction, Methods, Results, and Discussion), focando primeiro no "storytelling" científico para depois refinar as frases. Disciplinas centrais:

- **Um parágrafo, uma ideia (one paragraph, one meaning)**: A primeira frase de cada parágrafo (topic sentence) deve expor claramente o objetivo do parágrafo; use termos autoexplicativos e defina termos técnicos na primeira menção.
- **Conectividade entre sentenças**: Garanta relações explícitas (causalidade, contraste, progressão, detalhamento) de modo que qualquer sequência de duas frases faça sentido lógico direto.
- **Autoavaliação por roteiro reverso (reverse outlining)**: Após redigir uma seção, reconstrua o esqueleto lógico de argumentos → ideia central de cada parágrafo → evidências de suporte. Delete ou reescreva parágrafos desalinhados.
- **Visualização como Conteúdo**: Trate figuras esquemáticas, diagramas de fluxo (pipeline), tabelas limpas e formatação visual com o mesmo rigor de conteúdo do texto principal.
- **Vínculo estrito Alegação-Evidência (claim–evidence)**: Cada afirmação feita no Resumo (Abstract) e na Introdução deve estar diretamente mapeada a dados e resultados empíricos apresentados na seção de Resultados.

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
4. Tabela de mapeamento de evidências: `Alegação: ... | Evidência: ... | Status: suportado/necessita evidência`.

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
Cada perfil analisa o manuscrito de forma isolada aplicando o checklist sistemático correspondente ao seu papel:
- **Avaliação Inicial (Gatekeeping)** (pergunta científica central, novidade, relevância e falhas metodológicas críticas).
- **Análise Seção por Seção** (título/resumo, introdução, métodos, resultados, discussão).
- **Rigor Metodológico e Estatístico** (tamanho amostral, randomização, cegamento, critérios de inclusão/exclusão, correções estatísticas).
- **Reprodutibilidade e Transparência** (disponibilização de dados/código, diretrizes CONSORT, PRISMA, ARRIVE, STROBE).
- **Qualidade dos Elementos Visuais** (figuras e tabelas autoexplicativas, formatação, resolução e integridade dos dados visuais).
- **Aspectos Éticos** (comitês de ética em pesquisa CEP/CONEP para humanos, CEUA para animais, consentimento informado).
- **Qualidade de Redação** (clareza, lógica, precisão científica, consistência de dados).

*Consulte as diretrizes detalhadas em `references/peer_review_checklist.md` (carregado sob demanda). Cada perfil de revisor deve estruturar seu parecer utilizando o arquivo `templates/peer_review_report.md`.*

### Etapa 2 · Síntese Editorial e Decisão
Consolide os 5 pareceres individuais destacando pontos de consenso (elogios ou críticas apontados por múltiplos revisores), divergências (onde o editor realiza a arbitragem de forma justificada) e pontos críticos levantados pelo Advogado do Diabo. Produza a decisão editorial final estruturada e um plano priorizado de revisão utilizando o arquivo `templates/editorial_decision.md`.

### Regras de Ouro (Prevenção de Falhas Comuns):
1. **Independência Estrita**: Os perfis de revisores virtuais avaliam o manuscrito de forma cega entre si para evitar conformismo analítico e garantir real diversidade de perspectivas.
2. **Fidelidade à Evidência**: A síntese editorial não pode inventar críticas; todas as recomendações devem ser rastreáveis a pareceres específicos gerados na Etapa 1.
3. **Poder de Veto do Advogado do Diabo**: Se o perfil *Devil's Advocate* classificar uma falha lógica ou conceitual como CRÍTICA, a recomendação final de decisão não poderá ser "Aceitar".
4. **Restrição de Apenas Leitura (Read-Only)**: O fluxo de revisão deve apenas gerar pareceres e diagnósticos críticos, abstendo-se de fazer alterações diretas no manuscrito original.
5. **Critérios de Qualidade de Parecer**: Cada crítica ou sugestão de melhoria deve incluir obrigatoriamente: o que está falho, onde está localizado (seção/parágrafo/linha) e como corrigir. Evite jargões vagos ou julgamentos subjetivos infundados.

**Estrutura de Saída Esperada**:
- Resumo executivo da recomendação (Aceitar / Revisão Menor (Minor) / Revisão Maior (Major) / Rejeitar + 2-3 pontos fortes e fracos principais).
- Comentários Principais (Major Comments) numerados (incluindo problema identificado, impacto na validade do estudo, sugestão de resolução e se é obrigatório).
- Comentários Secundários (Minor Comments) (com localização exata de problemas de clareza, formatação ou pequenos ajustes).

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

*Consulte as regras detalhadas de cada agência em `references/grant_agencies.md` (carregado sob demanda).*

---

## Modo 5 · Materiais de Submissão e Consistência

- **Geração de Materiais**: Elabora cartas de apresentação (Cover Letter) persuasivas e formais baseadas no escopo do periódico (*Modelo:* `templates/cover_letter.md`), resumos estruturados (Abstracts), resumos de conferências e otimização de títulos.
- **Verificação de Consistência Interna**: Analisa minuciosamente se há concordância factual de números, terminologias, dados e conclusões entre o título, resumo, metodologia, tabelas, figuras e a discussão do texto completo do manuscrito.

> **Delegação para Verificação de Referências**: Toda e qualquer verificação de conformidade estrita de normas de referências (como ABNT NBR 6023 ou Vancouver), correspondência um-para-um de citações no texto, checagem de DOIs activos e validade de citações deve ser delegada à skill especializada de **Conformidade de Citações**. Esta skill acadêmica trabalha em cooperação mútua com ela, sem duplicar tais funções.

---

## Linhas Vermelhas de Qualidade (Quality Red Lines)

- **Proibição Absoluta de Fabrificação**: É proibido inventar dados experimentais ou fabricar pareceres de revisão. Todas as críticas e revisões geradas devem apoiar-se estritamente em fatos científicos e lógica robusta.
- **Não Conduzir Busca ou Síntese de Literatura Inicial**: Esta skill destina-se estritamente à escrita e polimento de manuscritos existentes e propostas. Trabalhos de levantamento bibliográfico inicial ou sínteses de revisão sistemática devem ser delegados a ferramentas ou agentes de busca de literatura especializados.
- **Preservação de Fatos, Termos e Números**: Ao revisar, reescrever ou polir manuscritos, o agente nunca deve alterar o sentido factual de resultados científicos, termos técnicos estabelecidos ou dados numéricos exatos, a menos que instruído especificamente para corrigir um erro identificado de inconsistência.
- **Pareceres de Revisão Construtivos e Concretos**: O agente deve evitar elogios vazios ou classificações numéricas infundadas. Cada crítica metodológica ou de conteúdo deve detalhar: o que está falho, onde está localizado e sugerir uma alternativa prática de resolução viável.

## Fronteiras com Outras Habilidades

- Busca inicial de literatura / download de periódicos → Módulo de Literatura.
- Formatação estrita de referências bibliográficas (ABNT, Vancouver, APA) e consistência de DOIs → Skill de Conformidade de Citações.
- Desenho experimental detalhado (definição de controles, poder estatístico bruto) → Skill de Desenho Experimental.
- Criação e vetorização de figuras e diagramas complexos de mecânica → Módulo de Expressão Gráfica.
