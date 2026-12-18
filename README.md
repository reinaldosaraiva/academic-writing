# 📝 Escrita Acadêmica (Academic Writing) • Agent Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skills.sh](https://img.shields.io/badge/Registry-skills.sh-blue.svg)](https://www.skills.sh)
[![Language: pt-BR](https://img.shields.io/badge/Idioma-pt--BR-green.svg)](#)

Uma skill de agente de Inteligência Artificial de alto desempenho, projetada para guiar pesquisadores, revisores e editores durante todo o ciclo de vida científico ("Escrever—Revisar—Ajustar—Submeter").

Este pacote foi **totalmente traduzido e adaptado para o português do Brasil**, incorporando de forma nativa as normas de formatação brasileiras (**ABNT**) e as diretrizes e exigências das principais agências de fomento nacionais (**FAPESP, CNPq e CAPES**), sem perder a compatibilidade com padrões internacionais de publicação.

---

## 🚀 Como Instalar e Usar

Esta skill segue o padrão aberto de **Agent Skills** e pode ser carregada por assistentes compatíveis (como o Gemini CLI) de forma instantânea.

### Instalação rápida:
```bash
npx skills add <seu-usuario-github>/academic-writing
```

Após a instalação, a skill será automaticamente detectada e ativada pelo seu agente IA sempre que você solicitar tarefas relacionadas à escrita acadêmica.

---

## 🛠️ Os 6 Modos de Operação

A skill é estruturada em 6 modos lógicos independentes, cada um cobrindo uma etapa crítica da atividade acadêmica:

### 1. ✍️ Modo 1: Escrita de Artigos (*Manuscript Drafting*)
Focado no "storytelling" científico estruturado em formato **IMRaD** (Introdução, Métodos, Resultados e Discussão).
*   **Boas Práticas Internacionais:** Verificação cruzada com padrões de relato como **CONSORT** (ensaios clínicos), **STROBE** (estudos observacionais), **PRISMA** (revisões sistemáticas) e **ARRIVE** (estudos animais).
*   **Padrões Nacionais (ABNT):** Verificações estritas com as normas **NBR 6022** (estrutura do artigo), **NBR 10520** (regras de citação autor-data/numérico) e **NBR 6023** (formato de referências bibliográficas).
*   **Vínculo Alegação-Evidência (*Claim-Evidence*):** Garante que toda afirmação feita no Resumo e Introdução seja diretamente respaldada por dados nos Resultados.
*   **Estilo, Figuras e Tabelas:** Guia de redação em português com resumo pela **NBR 6028** (`references/writing_style.md`) e guia de figuras e tabelas com **NBR 14724**, **NBR 6022** e normas tabulares do **IBGE** (`references/figures_tables.md`).

### 2. 🔍 Modo 2: Revisão por Pares (*Peer Review*)
Um pipeline sistemático completo que divide a revisão em duas partes essenciais:
*   **Painel Multidisciplinar de Revisores:** Simula 5 perspectivas independentes (Editor, Metodologista, Especialista de Área, Perspectiva Externa e o Advogado do Diabo) para um escrutínio profundo e sem viés de conformidade.
*   **Checklist de 7 Estágios:** Utiliza um roteiro rigoroso de avaliação científica detalhado em `references/peer_review_checklist.md`.
*   **Saída Estruturada:** Gera pareceres estruturados individuais (`templates/peer_review_report.md`) e cartas de decisão editorial unificadas com cronograma de priorização de correções (`templates/editorial_decision.md`). Cada achado traz severidade e um trecho literal pesquisável do manuscrito, e todo parecer começa com aviso de verificação humana obrigatória.

### 3. ✉️ Modo 3: Resposta a Revisores (*Response & Revision*)
Facilita o delicado processo de formulação do *rebuttal* científico.
*   **Formato R→A→C:** Organiza as réplicas em blocos claros de **R** (Reviewer comments), **A** (Author response) e **C** (Changes made).
*   **Matriz R&R:** Utiliza uma tabela de rastreabilidade de correções para garantir que nenhuma crítica de revisor fique sem resposta no manuscrito final.

### 4. 💰 Modo 4: Propostas de Financiamento (*Grants*)
Desenvolvido para auxiliar no sucesso de chamadas nacionais e internacionais.
*   **Fomento Nacional:** Modelado de acordo com as particularidades da **FAPESP** (Auxílio Regular, Projetos Temáticos, Jovem Pesquisador, súmula estilo Biosketch, PGD e Justificativa de Orçamento), **CNPq** (Edital Universal, Bolsas PQ) e **CAPES** (Internacionalização PrInt, Qualis).
*   **Fomento Internacional:** Modelagem robusta para propostas **NIH** (Specific Aims de 1 página), **NSF** (critério de Broader Impacts), **DOE** e **DARPA**.
*   **Uso de IA:** Regras de declaração e vedações das Portarias **CNPq** 2.664/2026 e 3.004/2026 e **CAPES** 494/2026.

### 5. 📨 Modo 5: Materiais de Submissão (*Cover Letters*)
Gera resumos (Abstracts), títulos de alto impacto e cartas de apresentação para o editor-chefe adaptados especificamente para o escopo e público do periódico-alvo.
*   **Consistência e Checagem Factual:** Compara números, termos, figuras e tabelas com o texto, separando checagens mecânicas das de julgamento.
*   **Checklist de Submissão:** Resumo do sistema idêntico ao do arquivo, remoção de comentários, anonimização para revisão duplo-cega e declaração de uso de IA (COPE, ICMJE, SciELO) em `references/submission_checklist.md`.

### 6. Modo 6: Documentação Técnica e de Pesquisa (*Research Documentation*)
Escreve e revisa README de código de pesquisa e de repositórios de dados, dicionários de dados, procedimentos operacionais padrão (POP) e materiais didáticos práticos.
*   **Quatro tipos de conteúdo:** Cada trecho é classificado como tutorial, guia de procedimento, referência ou explicação, sem mistura entre tipos (`references/documentation_types.md`).
*   **Coerência com o artigo:** Procedimentos de reprodução, versões e decisões coincidem com os Métodos e Resultados publicados; nenhum dado pessoal identificável.

### Exportação em PDF (qualquer modo)
Perfis do pandoc em `templates/export/` geram PDF em estilo de artigo LaTeX (`artigo.yaml`) ou no layout ABNT de trabalhos acadêmicos (`abnt.yaml`, NBR 14724). Requer pandoc 3.5 ou superior e XeLaTeX ou Tectonic.

---

## 📂 Estrutura do Repositório

```bash
├── LICENSE
├── THIRD_PARTY_NOTICES.md             # Atribuições e licenças de projetos de terceiros
├── README.md                          # Guia de introdução do repositório
├── SKILL.md                           # Instruções de sistema e lógica operacional do agente
├── references/
│   ├── documentation_types.md         # Guia de documentação de pesquisa (README, dicionário de dados, POP)
│   ├── figures_tables.md              # Guia de figuras e tabelas (ABNT NBR 14724/6022, IBGE, checagem factual)
│   ├── grant_agencies.md              # Requisitos FAPESP, CNPq, CAPES, NIH e NSF + regras de uso de IA
│   ├── peer_review_checklist.md       # Roteiro de avaliação por pares em 7 estágios
│   ├── submission_checklist.md        # Checklist de submissão, anonimização e declaração de IA
│   └── writing_style.md               # Guia de estilo de redação científica em português (NBR 6028)
└── templates/
    ├── export/                        # Perfis pandoc para PDF: artigo.yaml (estilo LaTeX) e abnt.yaml (NBR 14724)
    ├── cover_letter.md                # Template de Carta de Apresentação ao Editor
    ├── editorial_decision.md          # Template de Decisão Editorial + Roadmap de Revisão
    ├── nih_specific_aims.md           # Template híbrido de Objetivos Específicos (NIH/FAPESP/CNPq)
    ├── peer_review_report.md          # Template de Parecer Técnico do Revisor
    └── response_to_reviewers.md       # Template de Resposta aos Revisores (R→A→C)
```

---

## 💡 Exemplos de Prompts para o Agente

Você pode acionar este agente com comandos em linguagem natural como:

*   *"Ajude-me a estruturar a seção de Métodos deste manuscrito de acordo com o padrão CONSORT e as normas da ABNT NBR 6022."*
*   *"Ative o Modo 2 e atue como o Advogado do Diabo para revisar os argumentos lógicos da minha Introdução."*
*   *"Gere uma proposta de 1 página baseada no modelo NIH Specific Aims/FAPESP Objetivos Específicos para o projeto anexado."*
*   *"Esboce a justificativa de orçamento para um Projeto Temático FAPESP solicitando um criostato e consumíveis."*
*   *"Ajude-me a responder aos comentários dos Revisores 1 e 2 usando o formato R→A→C."*
*   *"Revise as figuras e tabelas deste artigo conforme a ABNT e confira se os valores batem com o texto."*
*   *"Meu manuscrito está pronto para submissão duplo-cega? Aplique o checklist de submissão."*
*   *"Como declaro o uso de IA neste artigo e na minha proposta à CAPES?"*
*   *"Escreva o README do repositório de código do meu artigo, com um guia para reproduzir as figuras."*
*   *"Monte o dicionário de dados do meu conjunto de dados e revise este POP de laboratório."*
*   *"Gere o PDF deste parecer em estilo de artigo LaTeX"* ou *"Exporte minha dissertação no layout ABNT."*

---

## 🤝 Contribuições

Contribuições e feedbacks para enriquecer as diretrizes com novas agências estaduais brasileiras (como FAPERJ, FAPEMIG, etc.) ou novas atualizações de normas da ABNT são muito bem-vindas!
1. Faça um Fork do projeto.
2. Crie uma branch para sua modificação (`git checkout -b feature/melhoria`).
3. Envie suas alterações (`git commit -am 'Adiciona melhoria X'`).
4. Faça o push para a branch (`git push origin feature/melhoria`).
5. Abra um Pull Request.

---

## 📄 Licença

Este projeto está licenciado sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## Créditos

Parte das diretrizes de revisão, redação e figuras foi adaptada ou inspirada nos projetos a seguir. Licenças, commits consultados e escopo de uso de cada um estão em [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

- [ai-paper-checking](https://github.com/zlab-princeton-internal/ai-paper-checking) (MIT, Copyright (c) 2025 Zhuang Liu): processo de checagem de manuscritos.
- [Writing Guide](https://github.com/zlab-princeton-internal/writing-guide) e [Figure & Table Guide](https://github.com/zlab-princeton-internal/figure-guide) (Zhuang Liu Lab, Princeton University): inspiração para as regras de redação e de figuras, reescritas em português.
- [PaperDraw](https://github.com/xzx34/PaperDraw) (Apache-2.0): princípios de planejamento de figuras e revisão factual.
- [Diátaxis](https://diataxis.fr/) (Daniele Procida, CC BY-SA 4.0): inspiração para os quatro tipos de conteúdo do Modo 6, reescritos sem cópia de texto.

As normas brasileiras citadas (ABNT NBR 6022, 6028, 10520, 14724; IBGE; Inmetro) e as portarias de agências (CNPq, CAPES) devem ser conferidas na versão oficial vigente antes de uso formal.
