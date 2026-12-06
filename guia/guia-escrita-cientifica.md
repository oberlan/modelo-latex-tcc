# Guia de escrita dos capítulos de um trabalho de pesquisa

Resumo, Introdução, Referencial Teórico, Trabalhos Relacionados, Metodologia, Resultados e Conclusões.

Este guia explica o papel de cada capítulo em um trabalho de Iniciação Científica ou de TCC, o que cada um deve conter e o que evitar. Os exemplos usam trabalhos fictícios, de áreas diferentes, para mostrar a estrutura dos parágrafos sem servir de texto pronto.

Para trabalhos tecnológicos, em que o foco é o desenvolvimento de um software ou de um hardware, veja também o [guia de escrita de trabalhos tecnológicos](guia-escrita-tecnologica.md).

---

## Regras gerais para todos os capítulos

- **Todo capítulo começa com pelo menos um parágrafo** antes da primeira seção. Esse parágrafo diz o que o capítulo apresenta, em que ordem e como ele se liga ao restante do trabalho.
- **Toda seção começa dizendo o que apresenta** e por que isso importa para o trabalho.
- **Defina cada termo antes de usá-lo.** Siglas são escritas por extenso na primeira vez.
- **Toda tabela e toda figura são citadas e comentadas no texto** antes de aparecerem. O leitor não deve precisar interpretá-las sozinho.
- **Escreva para um colega de curso que não conhece o seu projeto.** Se ele não entender um trecho, o trecho precisa ser reescrito.
- **Capítulo ou seção.** A NBR 14724:2024 determina que o trabalho seja dividido em seções, e não em capítulos. Este guia usa "Capítulo" porque é o termo mais comum nos cursos e o padrão do modelo LaTeX. Siga o termo adotado no seu modelo e use-o do começo ao fim.
- **Mantenha a mesma voz e os mesmos nomes** do começo ao fim. Se um método se chama "estratégia A" no Capítulo 3, ele não pode virar "abordagem proposta" no Capítulo 5.

---

## Ordem de escrita

A ordem em que os capítulos aparecem no trabalho não é a melhor ordem para escrevê-los. Uma sequência que costuma funcionar:

1. **Estrutura primeiro.** Antes de escrever o texto corrido, monte o esqueleto do trabalho, com capítulos, seções e alguns tópicos em cada uma. Discuta esse esqueleto com o orientador.
2. **Uma primeira versão da Introdução.** Escreva uma versão curta com o problema, a pergunta de pesquisa e os objetivos. Ela serve de guia durante o trabalho e será reescrita no final.
3. **Referencial Teórico e Trabalhos Relacionados aos poucos.** Faça anotações e resumos à medida que lê os trabalhos. Registre cada referência no momento da leitura, já no formato do gerenciador de referências (no LaTeX, o arquivo `.bib`). Feche esses capítulos quando souber exatamente quais conceitos e trabalhos o texto usa.
4. **Metodologia durante o desenvolvimento.** Descreva os procedimentos enquanto executa os experimentos, quando os detalhes e as justificativas ainda estão frescos. Anote parâmetros, sementes, versões de software e decisões tomadas.
5. **Resultados a partir das tabelas e figuras.** Primeiro prepare as tabelas e os gráficos. Depois escreva o texto que os apresenta e interpreta.
6. **Conclusões depois dos Resultados.** Só é possível responder à pergunta de pesquisa quando os resultados estão fechados.
7. **Introdução final.** Reescreva a Introdução para que ela prometa exatamente o que o trabalho entrega.
8. **Resumo por último.** O Resumo sintetiza o trabalho inteiro e só pode ser escrito quando todo o resto está pronto. O Abstract vem depois, como tradução do Resumo final.

Algumas dicas para todo o processo:

- **Escreva cedo e em partes.** Deixar a escrita para o fim do trabalho costuma resultar em um texto apressado.
- **Revise depois de uma pausa.** Um texto relido no dia seguinte revela problemas que passam despercebidos logo após a escrita.
- **Leia em voz alta** os trechos mais importantes. Frases longas demais e repetições ficam evidentes.
- **Releia o trabalho inteiro antes de entregar,** e não só os capítulos alterados. Mudanças em um capítulo podem deixar outros desatualizados.

---

## Resumo

### O que é

O Resumo apresenta o trabalho inteiro em um único parágrafo. Muitos leitores leem apenas o Resumo para decidir se o trabalho interessa, por isso ele precisa ser compreensível sozinho, sem depender do restante do texto.

### O que ele deve conter

1. **Contexto:** em que situação o problema aparece e por que ele importa (uma ou duas frases);
2. **Objetivo:** o que o trabalho se propôs a fazer;
3. **Método:** como foi feito, em linhas gerais (dados, técnicas, forma de avaliação);
4. **Resultados principais:** os achados mais importantes, com números;
5. **Conclusão:** o que os resultados indicam e, se couber, a principal limitação.

### Regras de forma

A norma da ABNT para resumos (NBR 6028) e as normas do curso definem a forma. Em geral:

- parágrafo único, sem tabelas, figuras, fórmulas ou citações;
- para TCC e outros trabalhos acadêmicos, entre 150 e 500 palavras;
- verbo na terceira pessoa, como recomenda a NBR 6028:2021 (a voz ativa deixou de ser exigida, mas costuma deixar o texto mais direto);
- siglas escritas por extenso na primeira vez;
- palavras-chave logo abaixo do Resumo, precedidas da expressão "Palavras-chave:", separadas por ponto e vírgula e terminadas com ponto;
- Abstract e Keywords como tradução fiel do Resumo e das palavras-chave.

Confira sempre a versão vigente da norma e o modelo adotado pelo curso.

### O que evitar

- **Começar pelo objetivo,** sem contexto. O leitor precisa entender o problema antes.
- **Detalhes de método** (parâmetros, sementes, nomes de arquivos, número de repetições). Eles pertencem à Metodologia.
- **Resultados sem números,** como "os resultados foram satisfatórios". Diga quanto e em relação a quê.
- **Termos que só fazem sentido para quem leu o trabalho,** como nomes internos de versões ou códigos de experimentos.
- **Terminar em limitações ou ressalvas,** sem dizer o que os resultados indicam.
- **Informações que não aparecem no trabalho.** O Resumo não pode prometer mais do que o texto entrega.

### Exemplo

**Resumo completo** (trabalho fictício das filas, usado nas seções de Introdução e Conclusões):

> Restaurantes universitários atendem centenas de pessoas em intervalos curtos, o que gera filas longas nos horários de maior movimento. Este trabalho investigou se os registros de entrada de um restaurante universitário permitem estimar o tempo de espera na fila e planejar os horários de funcionamento. Foram coletados os registros de entrada de um semestre letivo, aos quais se ajustou um modelo de filas. As estimativas do modelo foram comparadas com medições feitas no local e o modelo foi usado para simular horários alternativos de funcionamento. O modelo estimou o tempo de espera com erro médio de 3 minutos em relação às medições. As simulações indicaram que abrir o restaurante 30 minutos mais cedo reduziria o tempo médio de espera em cerca de 40% nos dias de maior movimento. Os resultados mostram que dados já registrados pelo restaurante podem apoiar decisões de gestão, embora a análise se limite a um semestre e a um único restaurante.
>
> Palavras-chave: teoria das filas; simulação; restaurante universitário; tempo de espera.

O exemplo segue a estrutura completa. A primeira frase dá o contexto, a segunda traz o objetivo, a terceira e a quarta descrevem o método, as duas seguintes trazem os resultados com números e a última traz a conclusão e a principal limitação.

**Um contraste entre abertura fraca e abertura melhor:**

> *Fraca:* Este trabalho tem como objetivo aplicar teoria das filas aos registros de entrada do RU, utilizando os dados do semestre 2025/2 com intervalos de 5 minutos.
>
> *Melhor:* Restaurantes universitários atendem centenas de pessoas em intervalos curtos, o que gera filas longas nos horários de maior movimento. Este trabalho investigou se os registros de entrada de um restaurante universitário permitem estimar o tempo de espera na fila.

A versão fraca começa pelo objetivo, usa uma sigla sem definição e traz detalhes de método que não cabem no Resumo.

### Perguntas para revisar o seu Resumo

- Alguém que não leu o trabalho entende qual é o problema e o que foi feito?
- As cinco partes (contexto, objetivo, método, resultados e conclusão) estão presentes?
- Os resultados aparecem com números?
- Há algum detalhe que deveria estar só na Metodologia?
- Todas as informações do Resumo aparecem no trabalho?
- O Abstract corresponde à versão final do Resumo?

---

## 1. Introdução

### O que é

A Introdução apresenta o trabalho ao leitor. Ela situa o problema, mostra por que ele importa, diz o que o trabalho pretende fazer e como o texto está organizado. Depois de ler a Introdução, o leitor deve saber exatamente o que esperar do restante do trabalho.

### Perguntas que ela responde

1. **Qual é o contexto?** Em que área ou situação o problema aparece.
2. **Qual é o problema?** O que ainda não está resolvido ou não está bem resolvido.
3. **Por que ele importa?** Quem se beneficia de uma solução e o que se ganha com ela.
4. **O que este trabalho faz?** Objetivo geral, objetivos específicos e, em trabalhos de pesquisa, a pergunta de pesquisa ou a hipótese.
5. **Como o texto está organizado?** Um parágrafo final que apresenta os capítulos.

### Estrutura comum

1. Contexto (do geral para o específico, com referências);
2. Problema e motivação;
3. Pergunta de pesquisa ou hipótese (em trabalhos científicos);
4. Objetivo geral;
5. Objetivos específicos;
6. Justificativa e contribuições;
7. Organização do texto.

Algumas dessas partes podem virar seções (1.1, 1.2 etc.) ou ficar em parágrafos corridos, conforme o modelo adotado pelo curso.

### O que evitar

- **Começar pelo objetivo.** O leitor precisa entender o problema antes de saber o que você vai fazer.
- **Afirmações vagas e grandiosas** como "a tecnologia está cada vez mais presente em nossas vidas". Elas não dizem nada sobre o seu problema.
- **Contexto sem referências.** Toda afirmação sobre a área (dados, tendências, problemas conhecidos) precisa de fonte.
- **Antecipar resultados ou detalhes de método.** Isso pertence aos capítulos seguintes.
- **Objetivos específicos que são etapas de trabalho** ("instalar o Python", "estudar a literatura"). Eles devem ser resultados verificáveis que, juntos, levam ao objetivo geral.

### Dica

Escreva uma primeira versão da Introdução no início do trabalho, para guiar o desenvolvimento, e reescreva ao final, quando você já sabe exatamente o que foi feito.

### Exemplos

**Parágrafo de contexto e problema** (trabalho fictício sobre filas em restaurantes universitários):

> Restaurantes universitários atendem centenas de pessoas em intervalos curtos, concentrados no horário de almoço. Em muitas instituições, a espera na fila ultrapassa 30 minutos nos dias de maior movimento, o que reduz o tempo disponível para outras atividades e desestimula o uso do serviço (Autor, 2023). Embora existam modelos de filas que estimam o tempo de espera a partir da taxa de chegada e da capacidade de atendimento, esses modelos raramente são aplicados com dados reais desses restaurantes, que variam muito ao longo do semestre.

Repare que o parágrafo parte da situação geral, traz um dado com referência e termina apontando a lacuna que o trabalho vai explorar.

**Objetivos** (mesmo trabalho):

> **Objetivo geral:** estimar o tempo de espera na fila do restaurante universitário a partir dos registros de entrada e propor uma redistribuição dos horários de funcionamento.
>
> **Objetivos específicos:**
> 1. coletar e tratar os registros de entrada de um semestre letivo;
> 2. ajustar um modelo de filas aos dados coletados;
> 3. comparar o tempo de espera estimado com medições feitas no local;
> 4. simular cenários com horários alternativos e avaliar o efeito no tempo de espera.

Os objetivos começam com verbo no infinitivo e cada um produz algo que pode ser verificado no texto.

**Parágrafo de organização:**

> O restante do trabalho está organizado da seguinte forma. O Capítulo 2 apresenta os conceitos de teoria das filas usados no trabalho. O Capítulo 3 discute estudos que aplicaram esses modelos a serviços de alimentação. O Capítulo 4 descreve a coleta dos dados e o procedimento de ajuste e simulação. O Capítulo 5 apresenta e discute os resultados. Por fim, o Capítulo 6 traz as conclusões e sugestões de trabalhos futuros.

### Perguntas para revisar a sua Introdução

- Alguém de fora da área entenderia qual é o problema depois do primeiro ou segundo parágrafo?
- Cada afirmação sobre a área tem referência?
- Os objetivos específicos, juntos, levam ao objetivo geral?
- Cada objetivo específico é atendido em algum ponto do texto? Onde?
- A Introdução promete algo que o trabalho não entrega?

---

## 2. Referencial Teórico (Fundamentação Teórica)

### O que é

O Referencial Teórico apresenta os **conceitos** necessários para entender o trabalho. Ele responde à pergunta "o que o leitor precisa saber para acompanhar o resto do texto?". Não é um capítulo sobre tudo o que existe na área, mas sobre o que o seu trabalho usa.

### Diferença em relação a outros capítulos

- **Trabalhos Relacionados** discutem pesquisas concretas (quem fez o quê e como). O Referencial Teórico explica conceitos, definições, modelos e técnicas.
- **Metodologia** descreve como os conceitos foram aplicados no seu trabalho. O Referencial Teórico explica os conceitos de forma geral, sem descrever o seu experimento.

### O que incluir

- Definições dos conceitos centrais, com referência a fontes de qualidade (livros-texto, artigos de origem).
- Notação que será usada no restante do texto, apresentada uma única vez.
- Exemplos que ajudem o leitor a entender cada conceito.
- A ligação de cada conceito com o trabalho. Por exemplo, "este critério é usado na estratégia avaliada no Capítulo 5".

### O que evitar

- **Conceitos que não são usados depois.** Se um tema não aparece na Metodologia nem nos Resultados, provavelmente não precisa estar aqui.
- **Explicações básicas demais** para o público. Em um TCC de Computação, não é preciso explicar o que é um algoritmo ou uma variável.
- **Copiar ou parafrasear de perto uma única fonte.** Combine fontes e explique com suas palavras.
- **Fórmulas sem explicação.** Toda fórmula precisa ter seus símbolos definidos e seu significado explicado em palavras.
- **Fontes fracas**, como blogs, páginas sem autoria ou textos gerados por ferramentas, no lugar de livros e artigos.

### Como organizar

Do conceito mais geral para o mais específico, na ordem em que o leitor precisa deles. Cada seção trata de um conceito ou de um grupo de conceitos relacionados.

### Exemplo

**Definição de conceito com exemplo** (trabalho fictício sobre tabelas hash):

> Uma tabela hash armazena pares de chave e valor em um vetor, usando uma função de espalhamento para calcular a posição de cada chave (Cormen et al., 2012). Se a função de espalhamento for h(k) = k mod 10, por exemplo, a chave 47 é armazenada na posição 7 e a chave 132, na posição 2. Quando duas chaves diferentes produzem a mesma posição, como 47 e 17, ocorre uma colisão. A forma de tratar colisões influencia diretamente o tempo de busca e é o principal fator comparado neste trabalho.

O parágrafo define o conceito com referência, mostra um exemplo numérico, introduz um segundo conceito (colisão) a partir do exemplo e termina ligando tudo ao trabalho.

**Um contraste entre versão fraca e versão melhor:**

> *Fraca:* A entropia é dada por H = −Σ p log p e mede a incerteza.
>
> *Melhor:* A entropia de Shannon mede a incerteza de uma distribuição de probabilidade (Shannon, 1948). Para uma variável com valores possíveis x₁, ..., xₙ e probabilidades p₁, ..., pₙ, ela é definida por H = −Σ pᵢ log₂ pᵢ, medida em bits. Uma moeda honesta, com duas faces equiprováveis, tem entropia de 1 bit. Uma moeda que sempre dá cara tem entropia zero, porque não há incerteza sobre o resultado.

### Perguntas para revisar o seu Referencial Teórico

- Cada conceito apresentado é usado em algum capítulo posterior? Onde?
- Todos os símbolos das fórmulas estão definidos?
- Há pelo menos um exemplo para os conceitos mais difíceis?
- As referências são livros ou artigos, e não páginas da internet sem autoria?
- O texto está com as suas palavras ou segue de perto uma única fonte?

---

## 3. Trabalhos Relacionados

### O que é

O capítulo de Trabalhos Relacionados mostra o que outros pesquisadores já fizeram sobre o mesmo problema e onde o seu trabalho se encaixa nesse conjunto.

### Perguntas que ele responde

1. **O que já existe?** Quais trabalhos trataram de problemas iguais ou parecidos com o seu, e com quais abordagens.
2. **Em que o seu trabalho se parece com eles?** Qual problema, qual técnica ou qual base de dados vocês compartilham.
3. **Em que o seu trabalho é diferente?** O que você faz que eles não fizeram, ou faz de outro jeito. Por exemplo, outra pergunta de pesquisa, outro protocolo de avaliação ou uma comparação que eles não fizeram.

A terceira pergunta é a mais importante. Ao final do capítulo, o leitor deve entender por que o seu trabalho faz sentido, mesmo já existindo outros sobre o tema.

### Diferença em relação ao Referencial Teórico

O Referencial Teórico explica **conceitos** e responde "o que o leitor precisa saber?". Os Trabalhos Relacionados discutem **pesquisas** concretas e respondem "o que já foi feito e onde eu me situo?". Um mesmo artigo pode aparecer nos dois capítulos, mas com papéis diferentes. No Referencial Teórico, ele é fonte de um conceito. Nos Trabalhos Relacionados, é uma pesquisa comparada à sua.

Em alguns trabalhos, os dois temas ficam em um único capítulo, com seções separadas. Isso é aceitável, desde que a distinção entre conceitos e pesquisas continue clara.

### O que evitar

- **Uma sequência de resumos isolados**, um artigo por seção, sem ligação entre eles nem com o seu trabalho.
- **Uma lista de citações sem análise**, do tipo "Fulano (2020) estudou X. Beltrano (2021) estudou Y.".
- **Citar trabalhos que você não leu.** Leia pelo menos o resumo, a introdução e a seção de método de cada trabalho citado. Não cite a partir de resumos gerados por ferramentas.
- **Preferir versões preliminares** (preprints) quando existe versão publicada em anais ou periódicos.

### Como organizar

- Agrupe os trabalhos por **tema ou abordagem**, e não por artigo. Por exemplo, um grupo de trabalhos que usam aprendizado por reforço e outro de trabalhos que usam modelos probabilísticos.
- Em cada grupo, explique a ideia comum e depois destaque o que cada trabalho traz de específico.
- Ao discutir cada trabalho, diga em uma ou duas frases como ele se relaciona com o seu.
- Termine com uma síntese, que pode ser uma tabela comparativa e um parágrafo, deixando clara a lacuna ou a diferença que o seu trabalho explora.

### Como encontrar trabalhos relacionados

- Comece pelos trabalhos mais próximos do seu e consulte as referências que eles citam.
- Use a opção "Citado por" do Google Scholar para encontrar trabalhos mais recentes que citaram um artigo importante.
- Busque pelos termos em inglês, que é a língua da maior parte da literatura em Computação.
- Não precisa ser uma revisão exaustiva, mas o capítulo deve mostrar que você conhece as principais linhas de pesquisa sobre o problema.

### Exemplo

**Parágrafo sobre um grupo de trabalhos** (com trabalhos fictícios):

> Alguns trabalhos tratam a seleção de perguntas como um problema de aprendizado por reforço, em que um agente aprende, a partir de muitas entrevistas simuladas, qual pergunta fazer em cada estado. Silva et al. (2020) treinam um agente que maximiza a acurácia ao final da entrevista. Souza e Lima (2022) acrescentam uma penalidade por pergunta para encurtar a coleta. Essas abordagens aprendem uma política a partir dos dados, enquanto este trabalho usa um critério calculado diretamente do modelo probabilístico, sem etapa de treinamento da política. Por isso, a comparação aqui se concentra em estratégias que usam o mesmo modelo e diferem apenas na regra de escolha da pergunta.

O parágrafo apresenta a abordagem comum, diz o que cada trabalho faz e termina relacionando tudo com o trabalho do autor.

**Tabela de síntese** (mesmos trabalhos fictícios):

> | Trabalho | Abordagem | Base de dados | Critério de parada | Diferença em relação a este trabalho |
> |---|---|---|---|---|
> | Silva et al. (2020) | Aprendizado por reforço | Base X | Número fixo de perguntas | Exige treinar a política |
> | Souza e Lima (2022) | Aprendizado por reforço com custo | Base X | Penalidade por pergunta | Otimiza o número de perguntas, não a acurácia |
> | Este trabalho | Critério probabilístico | Base Y | Número fixo de perguntas | Compara estratégias com o mesmo modelo |

### Perguntas para revisar o seu capítulo de Trabalhos Relacionados

- O capítulo está organizado por temas ou por artigos?
- Para cada trabalho citado, está claro em que ele se parece e em que se diferencia do seu?
- Você leu cada trabalho citado?
- A síntese final deixa clara a lacuna ou a diferença que o seu trabalho explora?
- Há trabalhos recentes (dos últimos anos) sobre o tema?

---

## 4. Metodologia

### O que é

A Metodologia descreve **como** o trabalho foi feito. Ela deve permitir que outra pessoa entenda o que foi feito, avalie se o procedimento é adequado para responder à pergunta de pesquisa e consiga repetir o experimento.

### Perguntas que ela responde

1. **Com o quê?** Quais dados, ferramentas e modelos foram usados.
2. **Como?** Quais procedimentos foram seguidos, em que ordem e com quais parâmetros.
3. **Como foi medido?** Quais métricas e quais análises estatísticas foram usadas para avaliar os resultados.
4. **Por quê?** Por que cada escolha foi feita. Por exemplo, por que esta base, estes métodos de comparação, esta métrica principal e este teste estatístico.

A quarta pergunta costuma ser esquecida, mas é a que mostra que as decisões foram pensadas. Uma metodologia sem justificativas parece uma lista de passos que poderiam ter sido outros.

### Diferença em relação aos outros capítulos

- O **Referencial Teórico** explica os conceitos. A Metodologia não repete essas definições, mas diz **como** os conceitos foram aplicados no seu trabalho.
- Os **Resultados** apresentam **o que foi encontrado**. A Metodologia diz **o que foi planejado e executado**, sem antecipar resultados.
- Um teste para saber se um trecho está no lugar certo:
  - se explica um conceito geral, vai para o Referencial Teórico;
  - se descreve um procedimento ou uma decisão, vai para a Metodologia;
  - se apresenta um número obtido no experimento, vai para os Resultados.

### O que evitar

- **Um manual do código.** Nomes de arquivos, funções e estruturas internas interessam pouco ao leitor. Descreva o que o sistema faz e deixe os detalhes de implementação para um apêndice ou para o repositório.
- **Um registro cronológico de tudo o que aconteceu no projeto.** Tentativas que não entraram no resultado final podem ser mencionadas brevemente, se ajudarem a justificar uma decisão.
- **Uma lista de procedimentos sem explicação.** Cada etapa deve vir com o seu propósito.
- **Termos internos do projeto** (apelidos de versões, nomes de pastas, códigos de experimentos) sem apresentação ao leitor.

### Como organizar um trabalho experimental

Uma ordem que costuma funcionar é seguir o caminho do próprio experimento:

1. tipo de estudo e visão geral do que será feito;
2. dados utilizados (origem, tamanho, divisão em conjuntos, campos usados);
3. modelo ou sistema desenvolvido;
4. o que é comparado e em quais condições (variáveis, controles);
5. como os experimentos foram planejados (conjuntos de dados, amostras, repetições);
6. como os resultados foram medidos e analisados;
7. ambiente de execução (hardware, sistema operacional, versões de software), quando houver medição de tempo;
8. limitações do desenho experimental.

Quando houver vários experimentos, uma tabela com todos eles (código, finalidade, dados usados e número de casos) ajuda muito o leitor. Em cada seção, comece dizendo o que ela apresenta e por que isso importa. Depois descreva o procedimento e, quando possível, dê um exemplo.

### Exemplo

**Parágrafo de procedimento com justificativas** (estudo fictício sobre algoritmos de ordenação):

> Para comparar os dois algoritmos de ordenação nas mesmas condições, cada um foi executado sobre os mesmos 500 vetores, gerados aleatoriamente com tamanhos entre 1.000 e 100.000 elementos. Os vetores foram gerados uma única vez, com semente fixa, e salvos em arquivo, de modo que as diferenças de tempo não pudessem ser atribuídas a entradas diferentes. Cada execução foi repetida dez vezes e o tempo considerado foi a mediana, porque a mediana é menos sensível a interrupções eventuais do sistema operacional do que a média.

Repare que o parágrafo diz o que foi feito (mesmos vetores, semente fixa, dez repetições, mediana) e por que cada escolha foi feita. Também traz detalhes suficientes para que outra pessoa repita o procedimento.

**Tabela de experimentos** (mesmo estudo):

> | Código | Finalidade | Vetores | Repetições |
> |---|---|---|---|
> | E1 | Teste preliminar da implementação | 50 vetores pequenos | 3 |
> | E2 | Comparação principal | 500 vetores aleatórios | 10 |
> | E3 | Comportamento em entradas quase ordenadas | 200 vetores quase ordenados | 10 |

### Perguntas para revisar a sua Metodologia

- Um colega que não conhece o projeto conseguiria repetir o experimento só com este capítulo? O que faltaria?
- Cada escolha importante tem uma justificativa?
- Algum resultado (número obtido) apareceu aqui antes da hora?
- Os termos e códigos usados foram apresentados antes de aparecerem?
- Está claro qual é o experimento principal e quais são complementares?

---

## 5. Resultados e Discussão

### O que é

O capítulo de Resultados apresenta **o que foi obtido** com os experimentos ou com o desenvolvimento descrito na Metodologia. A Discussão **interpreta** esses resultados, ou seja, explica o que eles significam, por que aconteceram e como se relacionam com a pergunta de pesquisa e com outros trabalhos. Os dois podem ficar em capítulos separados ou juntos, mas as duas partes precisam existir.

### Perguntas que ele responde

1. **O que foi observado?** Os números, tabelas e gráficos obtidos.
2. **O que isso significa?** A interpretação de cada resultado.
3. **A pergunta de pesquisa foi respondida?** O resultado confirma ou não a hipótese.
4. **Por que os resultados foram esses?** Possíveis explicações, inclusive para resultados inesperados.
5. **Como eles se comparam com outros trabalhos?** Quando a comparação for possível.
6. **Quais são as limitações?** O que os resultados não permitem afirmar.

### Como apresentar cada resultado

Uma sequência que funciona bem para cada tabela ou figura:

1. **Anuncie:** diga o que a tabela ou figura mostra e em quais condições.
2. **Descreva:** destaque os números mais importantes, sem repetir a tabela inteira.
3. **Interprete:** explique o que eles significam para a pergunta do trabalho.

### Ordem dos resultados

Comece pelo resultado principal, aquele que responde à pergunta de pesquisa. Depois apresente os resultados complementares. Resultados de etapas de desenvolvimento ou de ajustes preliminares podem ir para a Metodologia ou para um apêndice.

### O que evitar

- **Tabelas e figuras sem comentário**, ou com um comentário do tipo "A Tabela 3 mostra os resultados".
- **Repetir no texto todos os números da tabela.** Destaque apenas os que importam.
- **Precisão excessiva.** Use o número de casas decimais que a medição sustenta (em geral, uma ou duas).
- **Esconder resultados ruins ou inesperados.** Eles devem ser apresentados e discutidos.
- **Conclusões que os dados não sustentam**, como generalizar para situações que não foram testadas.
- **Introduzir aqui métodos novos** que não foram descritos na Metodologia.

### Exemplo

**Tabela com parágrafo de apresentação** (continuação do exemplo fictício de ordenação usado na seção de Metodologia):

> Tabela 4 — Tempo mediano de execução (em milissegundos)
>
> | Tamanho do vetor | Algoritmo A | Algoritmo B |
> |---|---|---|
> | 1.000 | 0,4 | 0,3 |
> | 10.000 | 5,1 | 3,8 |
> | 100.000 | 62,7 | 41,2 |

> A Tabela 4 apresenta o tempo mediano de execução dos dois algoritmos para três tamanhos de vetor. O algoritmo B foi mais rápido em todos os tamanhos e a diferença cresceu com o tamanho da entrada. Para vetores de 1.000 elementos, a diferença foi de 0,1 ms. Para vetores de 100.000 elementos, chegou a 21,5 ms, o que corresponde a uma redução de cerca de 34% no tempo. Esse comportamento é compatível com o menor número de comparações do algoritmo B observado na Tabela 3, já que o custo das comparações domina o tempo de execução em vetores grandes.

O parágrafo anuncia a tabela, destaca os números principais, quantifica a diferença e oferece uma explicação ligada a outro resultado do trabalho.

**Parágrafo de discussão de um resultado inesperado:**

> Ao contrário do esperado, o algoritmo A foi mais rápido que o B em vetores quase ordenados (Tabela 5). Uma explicação possível é que o algoritmo A interrompe as passagens quando não encontra elementos fora de ordem, o que reduz o número de comparações nesse tipo de entrada. Esse resultado indica que a escolha entre os dois algoritmos depende do perfil dos dados e não apenas do tamanho do vetor.

### Perguntas para revisar o seu capítulo de Resultados

- O resultado principal aparece primeiro?
- Cada tabela e figura é anunciada, descrita e interpretada no texto?
- O capítulo deixa claro se a pergunta de pesquisa foi respondida?
- Os resultados inesperados foram discutidos?
- Alguma afirmação vai além do que os dados mostram?
- O número de casas decimais é adequado?

---

## 6. Conclusões (Considerações Finais)

### O que é

As Conclusões fecham o trabalho. Elas retomam a pergunta de pesquisa e os objetivos, dizem o que foi alcançado, quais são as contribuições e limitações e o que pode ser feito a seguir. O leitor que ler só a Introdução e as Conclusões deve entender o que o trabalho se propôs a fazer e o que conseguiu.

### Perguntas que ele responde

1. **A pergunta de pesquisa foi respondida? Qual é a resposta?**
2. **Os objetivos foram atendidos?** Onde, no texto, cada um foi tratado.
3. **Quais são as contribuições do trabalho?**
4. **Quais são as principais limitações?**
5. **O que pode ser feito em trabalhos futuros?**

### O que evitar

- **Apresentar resultados novos.** Tudo o que aparece nas Conclusões já deve ter sido apresentado antes.
- **Repetir o capítulo de Resultados.** Retome só os números principais, os que respondem à pergunta.
- **Trabalhos futuros genéricos** ("o trabalho pode ser melhorado"). Cada sugestão deve ser concreta e, se possível, ligada a uma limitação identificada.
- **Exagerar as contribuições.** Afirme apenas o que os resultados sustentam.
- **Terminar sem uma resposta clara** à pergunta que motivou o trabalho.

### Estrutura comum

1. Retomada breve do problema e do objetivo;
2. Resposta à pergunta de pesquisa, com os resultados principais;
3. Relação com os objetivos específicos;
4. Contribuições;
5. Limitações;
6. Trabalhos futuros.

### Exemplo

**Parágrafo de resposta à pergunta e retomada dos objetivos** (trabalho fictício das filas):

> Este trabalho investigou se os registros de entrada do restaurante universitário permitem estimar o tempo de espera na fila com precisão suficiente para planejar os horários de funcionamento. O modelo ajustado estimou o tempo de espera com erro médio de 3 minutos em relação às medições feitas no local (Seção 5.2), o que responde afirmativamente à pergunta de pesquisa. A coleta e o tratamento dos dados (primeiro objetivo específico) foram descritos no Capítulo 4. O ajuste do modelo e sua validação (segundo e terceiro objetivos) foram apresentados nas Seções 5.1 e 5.2. As simulações com horários alternativos (quarto objetivo) indicaram que abrir o restaurante 30 minutos mais cedo reduziria o tempo médio de espera em cerca de 40% nos dias de maior movimento.

**Parágrafo de limitações e trabalhos futuros:**

> Os dados se referem a um único semestre e a um único restaurante, o que limita a generalização dos resultados para outros períodos e campi. Além disso, o modelo supõe que as chegadas são independentes, o que não vale quando grupos de estudantes chegam juntos ao fim das aulas. Trabalhos futuros podem repetir a análise com dados de vários semestres, incluir no modelo a chegada em grupos e avaliar, com os gestores do restaurante, a viabilidade dos horários sugeridos.

### Perguntas para revisar as suas Conclusões

- Há uma frase que responde diretamente à pergunta de pesquisa?
- Cada objetivo específico é retomado?
- Algum número ou resultado aparece aqui pela primeira vez?
- As limitações citadas são as mais importantes para interpretar os resultados?
- Cada trabalho futuro é concreto e ligado a uma limitação ou a uma pergunta que ficou em aberto?

---

## Síntese: a pergunta central de cada parte

| Capítulo | Pergunta central |
|---|---|
| Resumo | O que o trabalho fez, como, com que resultados e o que isso indica, em um parágrafo? |
| Introdução | Qual é o problema, por que ele importa e o que este trabalho faz? |
| Referencial Teórico | O que o leitor precisa saber para entender o trabalho? |
| Trabalhos Relacionados | O que já foi feito e onde este trabalho se encaixa? |
| Metodologia | Como o trabalho foi feito e por que dessa forma? |
| Resultados e Discussão | O que foi obtido e o que isso significa? |
| Conclusões | A pergunta foi respondida, o que foi alcançado e o que fica para depois? |
