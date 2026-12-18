# Documentação Técnica e de Pesquisa

Orienta a escrita e a revisão de documentos que acompanham uma pesquisa e servem para **usar** algo: código, dados, protocolos e materiais práticos. Usado no Modo 6. Cada regra tem um identificador para ser citada em revisões (ex.: "viola D-T.3").

---

## 0 · Escopo

**Aplica-se a**: README e documentação de código de pesquisa (scripts, pacotes, pipelines de análise); README de repositórios de dados (Zenodo, Figshare, Dataverse, repositórios institucionais); dicionários de dados e livros de códigos; procedimentos operacionais padrão (POP) de laboratório e de campo; materiais didáticos práticos (roteiros de aula prática, oficinas); documentação prometida em um Plano de Gestão de Dados.

**Não se aplica a**: artigos, propostas de financiamento, pareceres, respostas a revisores e cartas de apresentação. Esses gêneros são argumentativos e seguem IMRaD, as normas ABNT e os modelos das agências (Modos 1 a 5). O próprio Plano de Gestão de Dados segue o modelo da agência (Modo 4); este guia vale para a documentação que o plano promete entregar.

**Para relatórios técnicos**, use apenas a classificação da seção 1 para separar procedimentos de justificativas; a estrutura do relatório segue a instituição ou a norma aplicável.

---

## 1 · Classificação: quatro tipos de conteúdo

Todo trecho de documentação responde a uma necessidade diferente do leitor. Duas perguntas classificam qualquer trecho:

1. **O leitor quer fazer algo ou entender algo?**
2. **O leitor está aprendendo ou está trabalhando** (já sabe o básico e quer resolver uma tarefa)?

| | Aprendendo | Trabalhando |
|---|---|---|
| **Fazer** | Tutorial | Guia de procedimento |
| **Entender** | Explicação | Referência |

A regra central é **não misturar tipos no mesmo trecho**: cada tipo tem tom, extensão e estrutura próprios, e a mistura prejudica todos os leitores.

### D-T.1 · Tutorial (fazer, aprendendo)
- **Objetivo**: levar um iniciante a concluir com sucesso uma primeira tarefa completa e ganhar confiança.
- **Como escrever**: sequência fixa de passos concretos, com o resultado esperado de cada passo ("você deve ver uma tabela com 412 linhas"); ambiente e dados de exemplo fornecidos; o mínimo de explicação, com link para a explicação completa.
- **Evite**: oferecer alternativas, discutir teoria, depender de dados que o leitor não tem.
- **Exemplo**: "Primeira análise com o pacote: do arquivo de exemplo ao gráfico de adesão por região".

### D-T.2 · Guia de procedimento (fazer, trabalhando)
- **Objetivo**: ajudar quem já conhece o básico a cumprir uma tarefa específica do mundo real.
- **Como escrever**: título que nomeia a tarefa ("Como reproduzir a Figura 3", "Como calibrar o espectrofotômetro"); pré-requisitos no início; passos numerados e diretos; variações e problemas comuns ao final.
- **Evite**: ensinar conceitos básicos, justificar cada escolha no meio dos passos, cobrir todas as opções possíveis.
- **Exemplo**: POP de laboratório, "Como reexecutar a análise com outro ponto de corte".

### D-T.3 · Referência (entender, trabalhando)
- **Objetivo**: oferecer descrição precisa e completa para consulta rápida.
- **Como escrever**: estrutura que espelha o objeto descrito (uma entrada por função, parâmetro, variável ou arquivo); linguagem neutra e uniforme; tudo o que existe está listado; exemplos curtos de uso, sem instruções longas.
- **Evite**: opiniões, narrativas, tutoriais embutidos.
- **Exemplo**: dicionário de dados, lista de parâmetros do script, estrutura de pastas do repositório.

### D-T.4 · Explicação (entender, aprendendo)
- **Objetivo**: dar contexto e responder "por quê": decisões de desenho, alternativas consideradas, limitações e relação com a literatura.
- **Como escrever**: texto discursivo, que pode discutir alternativas, vantagens e custos e remeter ao artigo; pode ser lido longe do computador ou da bancada.
- **Evite**: instruções passo a passo e listas exaustivas de parâmetros.
- **Exemplo**: "Por que usamos modelos multinível", "Decisões de limpeza dos dados", "Limitações conhecidas".

---

## 2 · Aplicação por artefato

### D-A.1 · README de código de pesquisa
Seções sugeridas, cada uma de um só tipo:
1. **O que é** (duas a três frases) e **como citar** (artigo associado e DOI do software, se houver).
2. **Instalação e primeiro uso** (tutorial curto com dados de exemplo).
3. **Tarefas comuns** (guias de procedimento): reproduzir as figuras e tabelas do artigo, rodar com dados próprios, alterar parâmetros principais.
4. **Referência**: parâmetros, formatos de entrada e saída, estrutura de pastas. Em projetos maiores, em arquivo separado.
5. **Decisões e limitações** (explicação), com link para os Métodos do artigo.
6. **Licença, financiamento e contato.**

Inclua versões de linguagem e dependências (ou arquivo de ambiente) e indique qual versão do código gerou os resultados publicados. A conformidade da citação do artigo e do DOI é tarefa da skill de conformidade de citações.

### D-A.2 · README de repositório de dados
Título do conjunto de dados; autores e instituição; descrição e contexto de coleta (explicação curta); lista e descrição de arquivos (referência); dicionário de dados (D-A.3); licença de uso; forma de citação; vínculo com o artigo e com o Plano de Gestão de Dados; restrições éticas e de anonimização (sem dados pessoais identificáveis, conforme a aprovação ética e a LGPD).

### D-A.3 · Dicionário de dados (referência)
Uma entrada por variável, sempre com os mesmos campos: nome no arquivo; rótulo descritivo; tipo (numérica, categórica, data, texto); unidade de medida (símbolos do SI; no texto do dicionário em português, vírgula decimal); domínio ou categorias com seus códigos; codificação de valores ausentes e motivos; origem (instrumento, item do questionário, variável derivada e fórmula). Não inclua interpretações de resultados. Informe também o formato dos arquivos de dados: tipo (CSV, XLSX, Parquet), codificação de caracteres (UTF-8), delimitador e separador decimal efetivamente usados. Em arquivos para leitura por máquina, prefira ponto decimal com vírgula como delimitador, ou declare explicitamente a convenção adotada.

### D-A.4 · Procedimento operacional padrão (guia de procedimento)
Objetivo e escopo; responsáveis; materiais, equipamentos e reagentes (com fabricante e modelo); cuidados de segurança e descarte antes dos passos; passos numerados, um verbo por passo, com valores e tolerâncias; critérios de aceitação e registro; versão, data de revisão e aprovação. A fundamentação do método vai em anexo ou documento separado (explicação), não entre os passos.

### D-A.5 · Material didático prático (tutorial)
Objetivo de aprendizagem em uma frase; pré-requisitos; atividade guiada com resultados esperados em cada etapa; ao final, links para guias de procedimento (próximas tarefas) e explicações (aprofundamento). Teste o roteiro do início ao fim antes de usar.

---

## 3 · Processo de melhoria

- **D-P.1 Comece pelo que existe.** Avalie um trecho pequeno da documentação atual, identifique o tipo que ele deveria ter, faça uma melhoria e repita. Não reorganize tudo de uma vez.
- **D-P.2 Não crie seções vazias.** Não gere a estrutura completa dos quatro tipos para depois preencher; um README pequeno pode ter só primeiro uso, uma tarefa comum e a referência mínima.
- **D-P.3 Separe ao revisar.** Ao encontrar explicação no meio de passos, ou instruções no meio de uma referência, mova o trecho para o tipo certo e deixe um link.
- **D-P.4 Teste os procedimentos.** Tutoriais e guias de procedimento só estão prontos depois de executados por alguém que não os escreveu, em ambiente limpo.

---

## 4 · Checklist de revisão (Modo 6)

- [ ] Cada seção tem um único tipo (tutorial, guia de procedimento, referência ou explicação)?
- [ ] O primeiro uso funciona com os dados de exemplo fornecidos, com resultados esperados indicados?
- [ ] As tarefas que o artigo promete (reproduzir figuras e tabelas) têm guia de procedimento?
- [ ] A referência está completa e uniforme (todos os parâmetros ou variáveis, mesmos campos em cada entrada)?
- [ ] Decisões e limitações estão em explicação separada e coerentes com os Métodos do artigo?
- [ ] Versões, licença, forma de citação, financiamento e contato estão presentes?
- [ ] Não há dados pessoais identificáveis nem informações que violem a aprovação ética ou a LGPD?

---

## Créditos

Redigido de forma independente, em português, com ideias inspiradas no framework **Diátaxis**, de Daniele Procida (https://diataxis.fr/; repositório https://github.com/evildmp/diataxis-documentation-framework, commit `957c09ca`). O conteúdo do Diátaxis é licenciado sob CC BY-SA 4.0; nenhum trecho foi copiado ou traduzido literalmente.
