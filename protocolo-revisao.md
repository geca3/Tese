# Protocolo da revisão (versão de 2 de dezembro de 2026)

Estado: proposta de trabalho, a confirmar pelo autor e pelo orientador. Substitui o rascunho de critérios de 2 de novembro de 2026 (`pesquisa-scopus.md`, Secção 12), escrito antes da primeira pesquisa.

## Designação do método

Literature review conducted with a protocol, following the stages of Arksey and O'Malley and reported according to PRISMA-ScR (designação exigida pelo template MIAVJ).

## Questão da revisão (PCC)

- População: alunos de qualquer nível de ensino.
- Conceito: fatores de design de jogos digitais de matemática e a sua relação com a experiência do jogador, o interesse ou motivação e a aprendizagem.
- Contexto: ensino e aprendizagem da matemática, dentro ou fora da sala de aula.

Questão principal: What is known about the design factors that influence player experience, interest and learning in digital games for mathematics education?

- RQ1: Which design factors have been studied, and in which games?
- RQ2: Which outcomes were measured (experience, interest, learning), and with which instruments?
- RQ3: In which populations and with which study designs?
- RQ4: What relations between design factors and outcomes were reported?

## Critérios de inclusão

1. Estudo empírico, com dados (qualquer desenho).
2. Usa um jogo digital ou gamificação com conteúdo matemático.
3. Estuda pelo menos um fator de design: compara versões ou condições, ou relaciona uma característica do jogo com um resultado.
4. Mede pelo menos um resultado de experiência do jogador, de interesse ou motivação, ou de aprendizagem.
5. Artigo de revista, de 2010 a 2026. A pesquisa foi limitada a inglês e português.

## O que mudou em relação ao rascunho de 2 de novembro, e porquê

- As revisões e meta-análises deixam de ser incluídas como fontes de evidência: passam a enquadrar a introdução. Motivo: a questão pede fatores testados em estudos primários.
- Só entram artigos de revista (saem artigos de conferência, capítulos e teses). Motivo: tornar a triagem exequível por uma só pessoa no prazo de entrega.
- Antes da triagem manual aplica-se um filtro automático de termos (abaixo). Motivo: o mesmo.

## Filtro automático antes da triagem (2 de dezembro de 2026)

Aplicado aos 4470 registos sem duplicados das três bases (Scopus, ERIC, IEEE Xplore; 5593 registos identificados).

1. Tipo de documento: artigo de revista. Excluídos: 2287. Ficam 2183.
2. Presença dos cinco grupos de termos. Excluídos: 1932. Ficam **251** para triagem por título e resumo.

Os cinco grupos, como expressões regulares sem distinção de maiúsculas:

| Grupo | Onde se procura | Termos |
|---|---|---|
| Jogo | título e keywords | `\b(gam(e|es|ing|ified|ification|ify)\b|game-based)` |
| Matemática | título, keywords e resumo | `\b(math\w*|arithmetic\w*|algebra\w*|geometr\w*|fraction\w*|numeracy|number (sense|line)\w*|equation\w*|multiplication|division|decimal\w*|calculus|proportional reasoning)` |
| Estudo empírico | resumo | `experiment\w*|randomi[sz]\w*|control group|quasi-experiment\w*|\bconditions?\b|\bversions?\b|between-subjects?|pre-?test|post-?test` |
| Fator de design | título e resumo | `feedback|adaptiv\w*|difficulty|reward\w*|badge\w*|leaderboard\w*|narrativ\w*|story|fantasy|competit\w*|collaborat\w*|cooperat\w*|scaffold\w*|worked example\w*|self-explanation|hint\w*|intrinsic\w* integrat\w*|game element\w*|design (feature|element|principle|factor)\w*|game design|game mechanic\w*|choice|autonomy|flow|situational interest` |
| Resultado | título e resumo | `engag\w+|motivat\w+|interest|enjoy\w+|flow|experience|anxiety|attitude\w*|learning (gain|outcome)\w*|achievement|performance` |

Verificação do filtro: dos 15 estudos empíricos do corpus inicial, 11 passam. Os quatro que não passam (McLaren et al., 2017; McLaren et al., 2022; Kiili et al., 2021; Christy e Fox, 2014) são avaliados à parte, como registos de outras fontes, com os mesmos critérios. A perda de 4 em 15 é uma limitação a declarar.

## Triagem

Feita por uma só pessoa, em `triagem.xlsx`: calibração dos critérios em 20 registos escolhidos ao acaso (semente 20261202), triagem por título e resumo, e depois leitura do texto integral dos registos marcados "Incluir" ou "Dúvida". Motivos de exclusão: E1 não é estudo empírico; E2 sem jogo digital de matemática; E3 não estuda fator de design; E4 não mede experiência, interesse ou aprendizagem; E5 outro.

### Clarificação do critério I3 depois da calibração (2 de dezembro de 2026)

A calibração deu 10 "Incluir", 9 "Dúvida" e 1 "Excluir", com uso pouco consistente do critério I3. O critério passou a ser aplicado de forma estrita: um estudo cumpre I3 só se comparar versões ou condições de um jogo (com e sem um elemento, ou variantes desse elemento) ou se relacionar características de design com um resultado. Estudos que só comparam um jogo com a aula tradicional, ou que avaliam um jogo num só grupo, são excluídos com o motivo E3. "Dúvida" fica reservado para os resumos que não deixam perceber o tipo de estudo.

### Etiquetas de apoio à triagem

Para apoiar a decisão, cada registo de `triagem.xlsx` recebeu cinco colunas descritivas, preenchidas a partir do resumo com a ajuda de uma ferramenta de IA (Claude): tipo de estudo, regra da opção A, elemento comparado, o que mede e resultados. As etiquetas descrevem o resumo; a decisão de incluir ou excluir é do autor e fica na coluna "Decisão". Distribuição dos 251 registos por tipo: experiência com versões 65; relaciona design com resultados sem versões 6; não é claro pelo resumo 27; relaciona o jogador ou o comportamento com resultados 5; jogo contra aula ou controlo 39; desenvolvimento ou um só grupo 30; qualitativo ou inquérito 8; revisão 9; fora do tema 62.

Registos repetidos que a deduplicação automática não apanhou (títulos com pontuação diferente): n.º 153 (igual ao 149), n.º 170 (igual ao 16), n.º 195 (igual ao 19) e n.º 229 (o mesmo estudo do 226, noutra revista). Devem ser excluídos com o motivo E5 e contados à parte no diagrama de fluxo.

### Clarificações de 3 de dezembro de 2026 (versão submetida, provisória)

- I4 passa a exigir uma medida de aprendizagem **e** pelo menos uma de experiência, interesse ou motivação (o tema pede jogos envolventes e eficazes).
- População restringida a alunos do 5.º ao 12.º ano.
- Gamificação de cursos sem jogo e estudos fora da matemática escolar: excluídos por I2.
- Estudos incluídos, a partir dos resumos (n.º na folha de triagem): 248, 236, 210, 200, 204, 194, 202, 209, 127, 129, 96, 151, 71, 92. À espera do texto integral, por o resumo não indicar a idade: 1, 85, 115, 113, 240, 228, 61.
- A fase de texto integral não está concluída; as contagens do diagrama de fluxo são provisórias e assentam nas etiquetas dos resumos. As decisões ainda não estão registadas linha a linha em `triagem.xlsx`.
