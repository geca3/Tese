# Artigos em destaque: pesquisa na Scopus, agrupamento por keywords e proposta dos 20

Estado a 18 de novembro de 2026. **Proposta, a confirmar com o orientador.** A tabela completa, com keywords e resumo de cada artigo, está na folha `Results` de `all_articles.xlsx`, que segue o template do orientador (folhas `All_articles`, `Count_duplicates`, `Without_duplicates` e `Results`).

## 1. Pesquisa na Scopus (expressão V5)

Executada a 14 de novembro de 2026: **3270 documentos** (2010-2026). A versão anterior (2 de novembro) tinha dado 4913. As 10 âncoras de verificação de `pesquisa-scopus.md` (Secção 8) foram todas encontradas, testadas sem os limites de ano, tipo e língua, porque Ke (2008) está fora da janela.

O que mudou em relação à expressão de 2 de novembro:

- Os blocos de matemática e de jogo passam a pesquisar só no título, no resumo e nas keywords dos autores (`TITLE-ABS` e `AUTHKEY`), e não nas keywords indexadas pela Scopus, que traziam ruído (por exemplo, "Mathematical programming" em artigos sobre chatbots).
- Novo bloco de contexto educativo (student*, school*, teach*, ...).
- Exclusão de teoria de jogos com `AND NOT`, no fim da expressão.

```
( TITLE-ABS ( math* OR arithmetic* OR algebra* OR geometry OR fraction* OR numeracy OR "number sense" OR "number line*" OR "equation solving" ) OR AUTHKEY ( math* OR arithmetic* OR algebra* OR geometry OR fraction* OR numeracy OR "number sense" OR "number line*" OR "equation solving" ) )
AND ( TITLE-ABS ( "educational gam*" OR "serious gam*" OR "learning gam*" OR "digital gam*" OR "video gam*" OR "computer gam*" OR "mobile gam*" OR "math* gam*" OR "game-based" OR "game element*" OR gamif* ) OR AUTHKEY ( "educational gam*" OR "serious gam*" OR "learning gam*" OR "digital gam*" OR "video gam*" OR "computer gam*" OR "mobile gam*" OR "math* gam*" OR "game-based" OR "game element*" OR gamif* ) )
AND TITLE-ABS-KEY ( engag* OR motivat* OR interest* OR enjoy* OR fun OR flow OR immers* OR "player experience*" OR "user experience*" OR "gam* experience*" OR attitude* OR affective OR emotion* OR anxiety OR "self-efficacy" OR learn* OR achievement* OR effective* )
AND TITLE-ABS-KEY ( student* OR pupil* OR learner* OR child* OR school* OR classroom* OR teach* OR educat* OR instruct* OR "K-12" OR curricul* )
AND PUBYEAR > 2009 AND PUBYEAR < 2027
AND ( LIMIT-TO ( DOCTYPE , "ar" ) OR LIMIT-TO ( DOCTYPE , "re" ) OR LIMIT-TO ( DOCTYPE , "cp" ) OR LIMIT-TO ( DOCTYPE , "ch" ) )
AND ( LIMIT-TO ( LANGUAGE , "English" ) OR LIMIT-TO ( LANGUAGE , "Portuguese" ) )
AND NOT TITLE-ABS-KEY ( "game theor*" OR "nash equilibri*" OR bimatrix OR "payoff matri*" OR "evolutionary game*" OR "non-cooperative game*" OR "zero-sum game*" )
```

Duplicados dentro da Scopus: 42 títulos repetidos (85 registos); sem duplicados ficam 3227 registos.

Distribuição por tipo: 1523 artigos de conferência, 1469 artigos, 200 capítulos e 76 revisões (2 registos sem autores não foram analisados).

Por verificar: Kebritchi, Hirumi e Bai (2010), do corpus-semente (DOI 10.1016/j.compedu.2010.02.007), não aparece nos 3270. Procurar pelo DOI na Scopus para saber se está indexado.

## 1b. Pesquisa na ERIC

Executada a 18 de novembro de 2026, pela interface de dados pública da ERIC (api.ies.ed.gov): **1616 documentos** (2010-2026). É a mesma lógica da expressão da Scopus, com estas adaptações:

- A ERIC não aceita o asterisco dentro de expressões entre aspas, mas reduz as palavras à raiz, por isso "educational game" também apanha "educational games".
- Os termos são pesquisados no título, no resumo e nos descritores.
- Não tem o bloco de contexto educativo, porque a ERIC só indexa literatura de educação.
- Não foi aplicado filtro de tipo de documento nem de língua: 1593 registos estão em inglês e 23 não indicam a língua; 100 são teses de doutoramento, a tratar na triagem.

```
(title:(math* OR arithmetic* OR algebra* OR geometry OR fraction* OR numeracy OR "number sense" OR "number line" OR "equation solving") OR description:(math* OR arithmetic* OR algebra* OR geometry OR fraction* OR numeracy OR "number sense" OR "number line" OR "equation solving") OR subject:(math* OR arithmetic* OR algebra* OR geometry OR fraction* OR numeracy OR "number sense" OR "number line" OR "equation solving")) AND (title:("educational game" OR "serious game" OR "learning game" OR "digital game" OR "video game" OR "computer game" OR "mobile game" OR "math game" OR "mathematics game" OR "mathematical game" OR "game-based" OR "game based" OR "game element" OR gamif*) OR description:("educational game" OR "serious game" OR "learning game" OR "digital game" OR "video game" OR "computer game" OR "mobile game" OR "math game" OR "mathematics game" OR "mathematical game" OR "game-based" OR "game based" OR "game element" OR gamif*) OR subject:("educational game" OR "serious game" OR "learning game" OR "digital game" OR "video game" OR "computer game" OR "mobile game" OR "math game" OR "mathematics game" OR "mathematical game" OR "game-based" OR "game based" OR "game element" OR gamif*)) AND (title:(engag* OR motivat* OR interest* OR enjoy* OR fun OR flow OR immers* OR "player experience" OR "user experience" OR "game experience" OR "gaming experience" OR attitude* OR affective OR emotion* OR anxiety OR "self-efficacy" OR learn* OR achievement* OR effective*) OR description:(engag* OR motivat* OR interest* OR enjoy* OR fun OR flow OR immers* OR "player experience" OR "user experience" OR "game experience" OR "gaming experience" OR attitude* OR affective OR emotion* OR anxiety OR "self-efficacy" OR learn* OR achievement* OR effective*) OR subject:(engag* OR motivat* OR interest* OR enjoy* OR fun OR flow OR immers* OR "player experience" OR "user experience" OR "game experience" OR "gaming experience" OR attitude* OR affective OR emotion* OR anxiety OR "self-efficacy" OR learn* OR achievement* OR effective*)) AND publicationdateyear:[2010 TO 2026] NOT (title:"game theory" OR description:"game theory" OR subject:"game theory")
```

## 1c. Pesquisa na IEEE Xplore

Executada a 18 de novembro de 2026, com a pesquisa por comando da IEEE Xplore, limitada a 2010-2026: **707 documentos** (644 artigos de conferência, 45 artigos de revista, 9 de magazine, 7 livros ou capítulos e 2 artigos em pré-publicação). Os blocos de matemática e de jogo pesquisam no título, no resumo e nas keywords dos autores; os blocos de resultados, de contexto educativo e de exclusão da teoria de jogos pesquisam em todos os metadados.

```
("Document Title":math* OR "Document Title":arithmetic* OR "Document Title":algebra* OR "Document Title":geometry OR "Document Title":fraction* OR "Document Title":numeracy OR "Document Title":"number sense" OR "Document Title":"number line*" OR "Document Title":"equation solving" OR "Abstract":math* OR "Abstract":arithmetic* OR "Abstract":algebra* OR "Abstract":geometry OR "Abstract":fraction* OR "Abstract":numeracy OR "Abstract":"number sense" OR "Abstract":"number line*" OR "Abstract":"equation solving" OR "Author Keywords":math* OR "Author Keywords":arithmetic* OR "Author Keywords":algebra* OR "Author Keywords":geometry OR "Author Keywords":fraction* OR "Author Keywords":numeracy OR "Author Keywords":"number sense" OR "Author Keywords":"number line*" OR "Author Keywords":"equation solving") AND ("Document Title":"educational gam*" OR "Document Title":"serious gam*" OR "Document Title":"learning gam*" OR "Document Title":"digital gam*" OR "Document Title":"video gam*" OR "Document Title":"computer gam*" OR "Document Title":"mobile gam*" OR "Document Title":"math* gam*" OR "Document Title":"game-based" OR "Document Title":"game element*" OR "Document Title":gamif* OR "Abstract":"educational gam*" OR "Abstract":"serious gam*" OR "Abstract":"learning gam*" OR "Abstract":"digital gam*" OR "Abstract":"video gam*" OR "Abstract":"computer gam*" OR "Abstract":"mobile gam*" OR "Abstract":"math* gam*" OR "Abstract":"game-based" OR "Abstract":"game element*" OR "Abstract":gamif* OR "Author Keywords":"educational gam*" OR "Author Keywords":"serious gam*" OR "Author Keywords":"learning gam*" OR "Author Keywords":"digital gam*" OR "Author Keywords":"video gam*" OR "Author Keywords":"computer gam*" OR "Author Keywords":"mobile gam*" OR "Author Keywords":"math* gam*" OR "Author Keywords":"game-based" OR "Author Keywords":"game element*" OR "Author Keywords":gamif*) AND ("All Metadata":engag* OR "All Metadata":motivat* OR "All Metadata":interest* OR "All Metadata":enjoy* OR "All Metadata":fun OR "All Metadata":flow OR "All Metadata":immers* OR "All Metadata":"player experience*" OR "All Metadata":"user experience*" OR "All Metadata":"gam* experience*" OR "All Metadata":attitude* OR "All Metadata":affective OR "All Metadata":emotion* OR "All Metadata":anxiety OR "All Metadata":"self-efficacy" OR "All Metadata":learn* OR "All Metadata":achievement* OR "All Metadata":effective*) AND ("All Metadata":student* OR "All Metadata":pupil* OR "All Metadata":learner* OR "All Metadata":child* OR "All Metadata":school* OR "All Metadata":classroom* OR "All Metadata":teach* OR "All Metadata":educat* OR "All Metadata":instruct* OR "All Metadata":"K-12" OR "All Metadata":curricul*) NOT ("All Metadata":"game theor*" OR "All Metadata":"nash equilibri*" OR "All Metadata":bimatrix OR "All Metadata":"payoff matri*" OR "All Metadata":"evolutionary game*" OR "All Metadata":"non-cooperative game*" OR "All Metadata":"zero-sum game*")
```

## 1d. Conjunto das bases pesquisadas

| Base | Data | Registos | Repetidos | Novos (sem duplicados) |
|---|---|---|---|---|
| Scopus | 14-11-2026 | 3270 | 1125 | 3225 |
| ERIC | 18-11-2026 | 1616 | 579 | 1041 |
| IEEE Xplore | 18-11-2026 | 707 | 505 | 204 |
| Total | | 5593 | 2209 | 4470 |

Dois registos contam como o mesmo se tiverem o mesmo DOI ou o mesmo título (comparado sem acentos, pontuação nem espaços). Há 1086 grupos de registos repetidos, 1047 deles entre bases. Quando um documento está em mais de uma base, fica o registo da primeira pela ordem Scopus, ERIC, IEEE Xplore.

Por pesquisar: ACM Digital Library (a 18-11-2026 o site pediu uma verificação de segurança que tem de ser feita pelo utilizador), ScienceDirect e Web of Science (falta o acesso institucional; a conta usada só deu a versão gratuita, sem pesquisa de documentos).

## 2. Agrupamento por keywords

Keywords dos autores normalizadas (singular e plural, sinónimos) e agrupadas por coocorrência, com o algoritmo de Louvain sobre a força de associação. Entraram as keywords com 8 ou mais ocorrências, excluindo os termos da própria pesquisa (mathematics, game-based learning, gamification, ...). Modularidade: 0,375.

| Grupo | Keywords principais | Registos |
|---|---|---|
| STEM, secundário e superior | stem, higher education, secondary education, computational thinking, escape room | 381 |
| Primário e sentido de número | primary education, fractions, math anxiety, number line, competition | 280 |
| Motivação e envolvimento | motivation, engagement, achievement, self-efficacy, flow | 278 |
| Infância, adaptação, IA e necessidades especiais | mobile learning, early childhood, adaptivity, dyscalculia | 275 |
| Colaboração e analítica | collaboration, learning analytics, problem solving | 196 |
| Design de jogo | game design, algebra, usability | 127 |
| Realidade aumentada e virtual | augmented reality, virtual reality | 127 |
| Geometria e raciocínio espacial | geometry, spatial ability, scaffolding | 96 |
| Sem grupo | só keywords genéricas, ou sem keywords | 1508 |

As keywords descrevem sobretudo o contexto (nível de ensino, tecnologia, tópico matemático) e raramente os fatores de design. Por isso, os grupos serviram para garantir cobertura, e o fator que cada estudo testa foi identificado a partir do resumo.

## 3. Artigos base

Regra de escolha: os artigos têm de ser encontrados pela pesquisa. Para cada uma das 61 revisões da amostra sobre jogos de matemática, contou-se quantos dos cinco conceitos do tema (matemática, jogo, design ou fatores, experiência e interesse, aprendizagem) aparecem no título e nas keywords dos autores, com desempate pelas citações por ano. Só duas revisões têm os cinco conceitos, ambas com poucas citações (8 e 4). Entre as que têm quatro, as duas primeiras são:

| Artigo | Cobre | Falta-lhe | Citações (Scopus, 14-11-2026) |
|---|---|---|---|
| Hui e Mahmud (2023), *Frontiers in Psychology*, DOI 10.3389/fpsyg.2023.1105806 | matemática, jogo, experiência e interesse, aprendizagem | design | 94 |
| Pan, Ke e Xu (2022), *Educational Research Review*, DOI 10.1016/j.edurev.2022.100448 | matemática, jogo, design, aprendizagem | experiência e interesse | 91 |

Os dois completam-se: Pan, Ke e Xu tratam o design e a integração do conteúdo; Hui e Mahmud tratam os resultados cognitivos e afetivos. Nenhum liga os fatores de design a esses resultados, que é a lacuna da tese.

## 4. Os 20 artigos propostos

Os 20 foram todos encontrados pela pesquisa na Scopus: 7 já estavam no corpus-semente e 13 foram escolhidos na amostra dos 3270, por isolarem um fator (ou serem sínteses) e por cobrirem fatores e níveis de ensino que faltavam. Os dois primeiros são os artigos base. Os resumos foram escritos a partir dos resumos da Scopus, não dos textos completos.

| N.º | Artigo | Fator / papel | Nível | DOI |
|---|---|---|---|---|
| 1 | Pan et al. (2022). A systematic review of the role of learning games in fostering mathematics education in K-12 settings. | Síntese: design do jogo e integração do conteúdo | Ensino básico e secundário (K-12) | 10.1016/j.edurev.2022.100448 |
| 2 | Hui e Mahmud (2023). Influence of game-based learning in mathematics education on the students' cognitive and affective domain: A systematic review. | Síntese: resultados cognitivos e afetivos da aprendizagem baseada em jogos | Vários níveis | 10.3389/fpsyg.2023.1105806 |
| 3 | Habgood e Ainsworth (2011). Motivating children to learn effectively: Exploring the value of intrinsic integration in educational games. | F1 Integração mecânica-conteúdo | 7-11 anos (primário) | 10.1080/10508406.2010.508029 |
| 4 | Long e Aleven (2017). Educational game and intelligent tutoring system: A classroom study and comparative design analysis. | QI3 Prazer vs. aprendizagem; F8 Orientação | 7.º e 8.º anos | 10.1145/3057889 |
| 5 | McLaren et al. (2017). A computer-based game that promotes mathematics learning more than a conventional approach. | QI3 Prazer e aprendizagem; F9 Conhecimento prévio | Middle school (2.º/3.º ciclo) | 10.4018/ijgbl.2017010103 |
| 6 | Ninaus et al. (2023). The added value of game elements: better training performance but comparable learning gains. | F1 Integração; F4 Elementos de jogo | Adultos | 10.1007/s11423-023-10263-8 |
| 7 | Kacmaz e Dubé (2022). Examining pedagogical approaches and types of mathematics knowledge in educational games: A meta-analysis and critical review. | F8 Orientação e pedagogia do jogo; tipo de conhecimento | Vários níveis | 10.1016/j.edurev.2021.100428 |
| 8 | Ratinho et al. (2026). Gamification on Mathematics Engagement and Motivation in Secondary School and Higher Education: A Systematic Review and Meta-Analysis. | F4 Recompensas; F7 Interação social; QI4 Medição | Secundário e superior | 10.1007/s10648-025-10108-1 |
| 9 | Plass et al. (2013). The impact of individual, competitive, and collaborative mathematics game play on learning, performance, and motivation. | F7 Interação social | Middle school (3.º ciclo) | 10.1037/a0032688 |
| 10 | ter Vrugte et al. (2015). How competition and heterogeneous collaboration interact in prevocational game-based mathematics education. | F7 Interação social; F9 Conhecimento prévio | Secundário pré-profissional | 10.1016/j.compedu.2015.08.010 |
| 11 | ter Vrugte et al. (2017). Computer game-based mathematics education: Embedded faded worked examples facilitate knowledge acquisition. | F8 Orientação instrucional | 12-15 anos (pré-profissional) | 10.1016/j.learninstruc.2016.11.007 |
| 12 | Vandercruysse et al. (2016). The effectiveness of a math game: The impact of integrating conceptual clarification as support. | F1 Integração; F8 Orientação instrucional | Secundário profissional | 10.1016/j.chb.2016.06.004 |
| 13 | Demedts et al. (2024). The effectiveness of explanatory adaptive feedback within a digital educational game to enhance fraction understanding. | F2 Feedback | 4.º ano (10-11 anos) | 10.1016/j.learninstruc.2024.101976 |
| 14 | Vanbecelaere et al. (2021). The effectiveness of an adaptive digital educational game for the training of early numerical abilities in terms of cognitive, noncognitive and efficiency outcomes. | F3 Desafio e adaptação; F9 Conhecimento prévio | Primeiros anos de escolaridade | 10.1111/bjet.12957 |
| 15 | Christy e Fox (2014). Leaderboards in a virtual classroom: A test of stereotype threat and social comparison explanations for women's math performance. | F4 Recompensas (tabela de classificação); F7; F11 | Estudantes universitárias | 10.1016/j.compedu.2014.05.005 |
| 16 | Sýkora et al. (2021). Can narrative cutscenes improve home learning from a math game? An experimental study with children. | F5 Narrativa, fantasia e estética | 2.º e 3.º anos (média de 8,24 anos) | 10.1111/bjet.12939 |
| 17 | McLaren et al. (2022). How instructional context can impact learning with educational technology: Lessons from a study with a digital learning game. | F12-F14 Contexto de utilização; F2 e F8 (dicas e feedback) | Middle school (2.º/3.º ciclo) | 10.1016/j.compedu.2021.104366 |
| 18 | Moyer-Packenham et al. (2019). How design features in digital math games support learning and mathematics connections. | QI1 Características de design; F2; F3; F8 | 2.º ao 6.º ano (8-12 anos) | 10.1016/j.chb.2018.09.036 |
| 19 | Kiili et al. (2021). Flow experience and situational interest in game-based learning: Cousins or identical twins. | QI4 Medição; mediadores (fluxo e interesse situacional) | 5.º ano (Finlândia) | 10.17083/ijsg.v8i3.462 |
| 20 | Dondio et al. (2023). Do games reduce maths anxiety? A meta-analysis. | F10 Jogador (ansiedade matemática); F7; F13 | Vários níveis | 10.1016/j.compedu.2022.104650 |

## 5. Notas e limitações

- Gui et al. (2023), do corpus-semente, saiu da lista por não ser encontrado pela pesquisa (é sobre STEM, sem termo de matemática). Foi substituído por Hui e Mahmud (2023).
- Hui e Mahmud (2023) só incluíram artigos de acesso aberto.
- Evidência mais recente, fora dos 20 mas dentro dos 3270: Yao (2026), síntese de 20 meta-análises, DOI 10.1002/berj.70144; Mayrhofer et al. (2026), design da gamificação em matemática no secundário, DOI 10.1080/0020739X.2025.2555333.
- Os artigos de ter Vrugte et al. (2015, 2017) e de Vandercruysse et al. (2016) cobrem o ensino secundário, mas são da mesma equipa e usam o mesmo jogo.
- Autonomia e controlo (F6) fica sem artigo: na amostra quase não há estudos que isolem este fator.
- Christy e Fox (2014) é gamificação numa sala de aula virtual, não um jogo completo. Alternativa para recompensas e competição: Jagušt, Botički e So (2018), DOI 10.1016/j.compedu.2018.06.022.
- Reservas lidas pelo resumo: O'Neil et al. (2014), autoexplicação, DOI 10.1016/j.chb.2013.07.025; Wouters et al. (2017), surpresa, DOI 10.1111/bjet.12458.
- O tipo de revisão (*scoping review* ou revisão sistemática) continua em aberto e depende desta seleção, a decidir com o orientador.
