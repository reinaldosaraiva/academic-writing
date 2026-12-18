# Checklist de Submissão e Consistência

Usado no Modo 5 antes de enviar um manuscrito, uma versão revisada ou uma proposta de financiamento. Os itens estão divididos em **checagens mecânicas** (verificáveis por contagem, busca ou comparação literal) e **checagens de julgamento** (exigem leitura e interpretação). Faça primeiro as mecânicas e registre cada falha com o trecho literal pesquisável (Ctrl+F) e a localização.

**Precedência**: instruções aos autores do periódico ou regras do edital > normas ABNT aplicáveis > este checklist.

---

## 1 · Checagens mecânicas

- [ ] **Resumo dentro do limite** do periódico; na ausência dele, 100 a 250 palavras para artigo (ABNT NBR 6028:2021, 4.1.8).
- [ ] **Palavras-chave** na quantidade exigida pelo periódico, separadas por ponto e vírgula e finalizadas por ponto (NBR 6028:2021, 4.1.7), ou no formato do periódico (ex.: descritores DeCS/MeSH).
- [ ] **Resumo idêntico em todos os lugares**: o resumo cadastrado no sistema de submissão (ScholarOne, OJS, Editorial Manager, plataformas de agências) é o mesmo da versão final do arquivo. É comum que o resumo do cadastro inicial fique desatualizado.
- [ ] **Resumo do sistema sem marcação**: sem comandos LaTeX, códigos de campo do Word, referências cruzadas ou símbolos que o sistema não renderiza.
- [ ] **Números iguais** no título, resumo, texto, tabelas, figuras e legendas (*n*, percentuais, estimativas, valores de *p*).
- [ ] **Siglas** definidas na primeira ocorrência do resumo e do texto.
- [ ] **Toda figura e tabela citada no texto**, numerada em sequência e próxima do trecho que a discute.
- [ ] **Todo elemento visual com identificação e fonte** no padrão do destino (ver `references/figures_tables.md`, seção I).
- [ ] **Nenhuma seção ou subseção composta só de tabela ou figura**, inclusive nos apêndices.
- [ ] **Comentários, controle de alterações e marcações internas removidos** (balões do Word, `\todo`, texto colorido de coautores, notas "[verificar]").
- [ ] **Arquivos suplementares** citados no texto existem, estão numerados e correspondem ao que o texto descreve.
- [ ] **Separador decimal e formato numérico** consistentes com o idioma do manuscrito (ver `references/writing_style.md`, E-N.2 e E-N.3).

## 2 · Checagens de julgamento

- [ ] **Alegações sustentadas**: toda afirmação do resumo e da conclusão tem evidência correspondente nos resultados (tabela de mapeamento do Modo 1).
- [ ] **Conclusão além do resumo** (E-S.3) e **limitações declaradas** (E-S.4).
- [ ] **Checagem factual figura x texto** concluída para cada elemento visual (ver `references/figures_tables.md`, seção C).
- [ ] **Versão revisada coerente**: quando figuras, tabelas ou análises mudaram na revisão, as frases do texto que as descrevem foram atualizadas, e a resposta aos revisores aponta cada mudança (Modo 3).
- [ ] **Adequação ao escopo** do periódico refletida na carta de apresentação.

## 3 · Anonimização para revisão duplo-cega

Aplicável quando o periódico adota avaliação duplo-cega.

- [ ] **Folha de rosto separada** com título, autores, afiliações, autor correspondente, agradecimentos, financiamento e declaração de conflito de interesses; o manuscrito anonimizado não contém esses dados.
- [ ] **Autocitação em terceira pessoa** ("Silva e Souza (2023) demonstraram"), não "em nosso trabalho anterior". Quando o periódico pede, substitua as autocitações por "Autor, ano" nas referências e notas.
- [ ] **Figuras, tabelas e material suplementar** sem logotipos, nomes de instituição, cabeçalhos de laboratório ou caminhos de arquivo identificáveis.
- [ ] **Nomes de arquivo neutros** (ex.: `manuscrito.docx`, não `Silva_UFXX_v3.docx`).
- [ ] **Metadados do arquivo removidos**: no Word para Windows, Arquivo > Informações > Verificar Problemas > Inspecionar Documento > Remover Tudo; no Word para macOS, ativar a remoção de informações pessoais ao salvar; em PDF, limpar o campo de autor nas propriedades do documento. Sistemas como o OJS não removem esses metadados automaticamente.
- [ ] **Números de parecer de comitê de ética e registros de ensaio** que identificam a instituição: verifique nas instruções do periódico se devem ser omitidos na versão cega e informados à parte.

Fontes: diretrizes de revisão da Elsevier (manuscrito anonimizado e folha de rosto separada) e documentação do PKP/OJS (*Learning OJS 3.3*, remoção de informações identificadoras).

## 4 · Declaração de uso de inteligência artificial

Convergência entre COPE (posição de 13/02/2023), ICMJE (seção II.A.4) e SciELO (*Guia de uso de ferramentas e recursos de IA*, 14/09/2023):

- [ ] **IA não é autora** nem pode ser listada ou citada como autora; a responsabilidade pelo conteúdo é integral dos autores humanos.
- [ ] **Uso declarado**, com a ferramenta (nome e versão) e a finalidade. Onde declarar:
  - em **Métodos** (ou seção equivalente), quando a IA participou da coleta, análise, geração de figuras ou redação de conteúdo (COPE, ICMJE, SciELO);
  - nos **Agradecimentos**, quando foi apenas auxílio de redação ou revisão de linguagem (ICMJE);
  - no **resumo**, quando o periódico segue a orientação da SciELO;
  - na **carta de apresentação**, quando o periódico pede (ICMJE).
- [ ] **Conteúdo verificado**: todo texto, dado, referência ou figura produzido com apoio de IA foi conferido pelos autores. Referências sugeridas por IA passam pela skill de conformidade de citações.
- [ ] **Regras do periódico consultadas**: muitos periódicos têm política própria mais restritiva (ex.: proibição de imagens geradas por IA).

Para propostas e relatórios de agências (CNPq, CAPES), ver `references/grant_agencies.md`, seção 1.4.

## 5 · Materiais que acompanham a submissão

- [ ] Carta de apresentação (`templates/cover_letter.md`) com título exato, tipo de artigo e justificativa de escopo.
- [ ] Declarações exigidas: conflito de interesses, financiamento, contribuição dos autores (ex.: taxonomia CRediT), disponibilidade de dados, aprovação ética e consentimento.
- [ ] Checklist da diretriz de relato preenchido, quando exigido (CONSORT, STROBE, PRISMA, ARRIVE), com as páginas correspondentes.
- [ ] Sugestão ou exclusão de revisores, quando o sistema pede.
