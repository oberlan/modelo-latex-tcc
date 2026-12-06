# Guia de escrita dos capítulos de um trabalho tecnológico

Resumo, Introdução, Fundamentação Teórica e Tecnologias, Soluções Relacionadas, Especificação de Requisitos, Projeto do Sistema, Implementação, Verificação e Validação e Considerações Finais.

Este guia explica o papel de cada capítulo em um TCC tecnológico, em que o foco principal é o produto desenvolvido (um software ou um hardware), o que cada capítulo deve conter e o que evitar. Ele complementa o [guia de escrita de trabalhos de pesquisa](guia-escrita-cientifica.md), que trata dos trabalhos científicos. Os exemplos usam um sistema fictício de chamados de manutenção para os laboratórios de informática de um campus, diferente do exemplo do modelo LaTeX, para mostrar a estrutura dos parágrafos sem servir de texto pronto.

---

## Regras gerais para todos os capítulos

- **Todo capítulo começa com pelo menos um parágrafo** antes da primeira seção. Esse parágrafo diz o que o capítulo apresenta, em que ordem e como ele se liga ao restante do trabalho.
- **Toda seção começa dizendo o que apresenta** e por que isso importa para o trabalho.
- **Defina cada termo antes de usá-lo.** Siglas são escritas por extenso na primeira vez.
- **Toda tabela, figura, quadro, diagrama e código são citados e comentados no texto** antes de aparecerem. Um diagrama sem explicação não mostra nada ao leitor.
- **Escreva para um colega de curso que não conhece o seu sistema.** Ele precisa entender o problema, as decisões e o resultado sem ter usado o software.
- **Capítulo ou seção.** A NBR 14724:2024 determina que o trabalho seja dividido em seções, e não em capítulos. Este guia usa "Capítulo" porque é o termo mais comum nos cursos e o padrão do modelo LaTeX. Siga o termo adotado no seu modelo e use-o do começo ao fim.
- **Mantenha os mesmos nomes** do começo ao fim. Se uma funcionalidade se chama "abertura de chamado" nos requisitos, ela não pode virar "registro de ocorrência" na implementação. O mesmo vale para os códigos dos requisitos (RF01, RNF02), que devem ser os mesmos em todos os capítulos.
- **O texto não é um manual do sistema nem um diário do desenvolvimento.** Ele mostra o problema, as decisões tomadas, o produto e a evidência de que o produto atende aos requisitos.

---

## Ordem de escrita

Em um trabalho tecnológico, boa parte do texto pode ser escrita junto com o desenvolvimento. Uma sequência que costuma funcionar:

1. **Estrutura primeiro.** Monte o esqueleto do trabalho, com capítulos, seções e alguns tópicos em cada uma, e discuta-o com o orientador.
2. **Uma primeira versão da Introdução.** Escreva o problema, os usuários e os objetivos. Ela serve de guia e será reescrita no final.
3. **Soluções Relacionadas e Requisitos no início do projeto.** A análise das soluções existentes e o levantamento de requisitos acontecem antes da implementação. Escreva esses capítulos enquanto as entrevistas e as comparações estão frescas.
4. **Projeto do Sistema antes de implementar.** Os diagramas e as decisões de projeto devem ser registrados quando são tomados, com as alternativas consideradas. Depois de implementado, fica difícil lembrar por que uma escolha foi feita.
5. **Implementação durante o desenvolvimento.** Anote as dificuldades, as soluções não óbvias e os trechos de código que merecem destaque. Capture as telas quando estiverem estáveis.
6. **Fundamentação Teórica e Tecnologias aos poucos.** Feche esse capítulo quando souber exatamente quais conceitos e tecnologias o texto usa.
7. **Verificação e Validação a partir dos resultados.** Primeiro organize os resultados dos testes e da avaliação com usuários em tabelas e gráficos. Depois escreva o texto.
8. **Considerações Finais, Introdução final e Resumo,** nessa ordem. O Abstract vem por último, como tradução do Resumo final.

Algumas dicas para todo o processo:

- **Use o controle de versões também para o texto.** Um repositório com o código e o LaTeX evita perder trabalho e facilita mostrar o progresso ao orientador.
- **Registre o projeto enquanto ele acontece.** Datas dos ciclos, problemas encontrados e decisões tomadas viram material para os capítulos de Implementação e de Considerações Finais.
- **Revise depois de uma pausa** e **leia em voz alta** os trechos mais importantes.
- **Releia o trabalho inteiro antes de entregar.** Uma mudança no sistema pode deixar requisitos, diagramas e telas desatualizados.

---

## Resumo

### O que é

O Resumo apresenta o trabalho inteiro em um único parágrafo. Ele precisa ser compreensível sozinho, porque muitos leitores leem apenas o Resumo para decidir se o trabalho interessa.

### O que ele deve conter

1. **Contexto e problema:** em que situação o problema aparece e quem é afetado (uma ou duas frases);
2. **Objetivo:** o que o sistema faz e para quem;
3. **Método:** como foi desenvolvido, em linhas gerais (processo, levantamento de requisitos, tecnologias principais);
4. **Resultados principais:** o que foi entregue e como foi avaliado, com números (cobertura de testes, número de usuários, pontuação de usabilidade);
5. **Conclusão:** o que os resultados indicam e, se couber, a principal limitação.

### Regras de forma

As regras são as mesmas do trabalho científico (NBR 6028:2021):

- parágrafo único, sem tabelas, figuras, fórmulas ou citações;
- entre 150 e 500 palavras;
- verbo na terceira pessoa (a voz ativa deixou de ser exigida, mas costuma deixar o texto mais direto);
- siglas escritas por extenso na primeira vez;
- palavras-chave logo abaixo, separadas por ponto e vírgula e terminadas com ponto;
- Abstract e Keywords como tradução fiel do Resumo e das palavras-chave.

### O que evitar

- **Listar tecnologias** como se fossem o resultado ("foram utilizados React, Node.js, MongoDB e Docker"). Cite apenas as principais e diga o que o sistema faz.
- **Resultados sem números,** como "o sistema foi bem avaliado pelos usuários". Diga quantos usuários e qual foi a avaliação.
- **Começar pelo objetivo** sem dizer qual problema o sistema resolve.
- **Prometer funcionalidades** que não foram implementadas ou avaliadas.

### Exemplo

**Resumo completo** (sistema fictício de chamados, usado nos demais exemplos):

> Os laboratórios de informática de um campus universitário atendem mais de mil estudantes por semana. Os defeitos nos computadores costumam ser comunicados por mensagens informais aos técnicos, o que atrasa os reparos e impede saber quais equipamentos falham com mais frequência. Este trabalho apresenta um sistema web para abertura e acompanhamento de chamados de manutenção, que permite a professores e estudantes registrar defeitos a partir de um código afixado em cada computador e aos técnicos priorizar e registrar os atendimentos. O sistema foi desenvolvido em quatro ciclos iterativos, a partir de requisitos levantados com os dois técnicos responsáveis e com professores que usam os laboratórios. A verificação combinou testes automatizados, com cobertura de 82% do código, e um período de uso de seis semanas em dois laboratórios. Nesse período, foram abertos 143 chamados e o tempo médio entre a abertura e o reparo caiu de 6 para 2 dias úteis, segundo os registros dos técnicos. Os resultados indicam que o sistema organiza o trabalho de manutenção, embora a avaliação tenha se limitado a dois laboratórios e a um único semestre.
>
> Palavras-chave: sistema web; manutenção; chamados técnicos; laboratórios de informática.

As duas primeiras frases trazem o contexto e o problema, a terceira traz o objetivo e os usuários, a quarta descreve o método, a quinta e a sexta trazem os resultados com números e a última traz a conclusão e a principal limitação.

### Perguntas para revisar o seu Resumo

- Alguém que não leu o trabalho entende qual problema o sistema resolve e para quem?
- O Resumo diz como o sistema foi avaliado e com que resultado, em números?
- As tecnologias aparecem só na medida necessária?
- Todas as informações do Resumo aparecem no trabalho?

---

## 1. Introdução

### O que é

A Introdução apresenta o trabalho ao leitor. Em um trabalho tecnológico, ela situa o problema do ponto de vista de quem o enfrenta, diz quem são os usuários, o que o sistema pretende resolver, como foi desenvolvido e como o texto está organizado.

### Perguntas que ela responde

1. **Qual é o contexto?** Em que ambiente o problema aparece.
2. **Qual é o problema?** O que hoje não funciona bem, e para quem.
3. **Por que uma solução própria?** Por que as soluções existentes não bastam (o detalhamento fica para Soluções Relacionadas).
4. **O que este trabalho entrega?** Objetivo geral e objetivos específicos.
5. **Como o sistema foi desenvolvido?** O processo seguido, em linhas gerais.
6. **Como o texto está organizado?**

### Estrutura comum

1. Contexto (do geral para o específico, com referências ou dados);
2. Problema e usuários afetados;
3. Objetivo geral;
4. Objetivos específicos;
5. Justificativa;
6. Método de desenvolvimento;
7. Organização do texto.

### O que evitar

- **Descrever o problema pela tecnologia.** "Não existe um aplicativo em React para chamados" não é um problema. "Os defeitos nos laboratórios levam dias para chegar aos técnicos" é.
- **Afirmações vagas e grandiosas** como "a tecnologia está presente em todas as áreas". Elas não dizem nada sobre o seu problema.
- **Objetivos que são tecnologias ou tarefas** ("usar o Django", "aprender Docker", "fazer as telas"). Os objetivos específicos devem ser resultados verificáveis, que em geral correspondem às etapas do desenvolvimento.
- **Antecipar detalhes de implementação.** Eles pertencem aos capítulos seguintes.

### Exemplos

**Parágrafo de contexto e problema:**

> Os laboratórios de informática do campus recebem cerca de 1.200 estudantes por semana e contam com dois técnicos para a manutenção de 160 computadores. Hoje, os defeitos são comunicados por mensagens enviadas aos técnicos ou por bilhetes deixados nas bancadas. Esse processo faz com que muitos defeitos só sejam percebidos quando um professor tenta usar o equipamento em aula e não permite saber quais máquinas falham com mais frequência, informação necessária para planejar substituições.

O parágrafo descreve a situação com números, mostra quem é afetado e termina apontando as consequências que o sistema pretende resolver.

**Objetivos:**

> **Objetivo geral:** desenvolver um sistema web que permita registrar defeitos nos computadores dos laboratórios e acompanhar o seu reparo.
>
> **Objetivos específicos:**
> 1. levantar e especificar os requisitos com os técnicos e com professores usuários dos laboratórios;
> 2. comparar o sistema proposto com as ferramentas de chamados disponíveis;
> 3. projetar a arquitetura e o modelo de dados do sistema;
> 4. implementar o sistema e implantá-lo em dois laboratórios;
> 5. avaliar o sistema por meio de testes automatizados e de um período de uso real.

Os objetivos começam com verbo no infinitivo, correspondem às etapas do desenvolvimento e cada um pode ser verificado em um capítulo do texto.

### Perguntas para revisar a sua Introdução

- O problema está descrito do ponto de vista dos usuários, e não da tecnologia?
- Está claro quem vai usar o sistema?
- Os objetivos específicos são resultados verificáveis? Onde cada um é tratado no texto?
- A Introdução promete algo que o sistema não entrega?

---

## 2. Fundamentação Teórica e Tecnologias

### O que é

Este capítulo reúne os **conceitos** necessários para entender o desenvolvimento e as **tecnologias** usadas, com a justificativa de cada escolha. Ele responde à pergunta "o que o leitor precisa saber para acompanhar o projeto e a implementação?".

### Perguntas que ele responde

1. **Quais conceitos sustentam o trabalho?** Processos de desenvolvimento, técnicas de requisitos, padrões de arquitetura, critérios de qualidade e de usabilidade.
2. **Quais tecnologias foram usadas?** Linguagens, arcabouços, bancos de dados, serviços e bibliotecas importantes.
3. **Por que essas tecnologias?** O que pesou na escolha (requisitos, infraestrutura disponível, experiência prévia, custo).

### O que incluir

- Conceitos com referência a fontes de qualidade (livros de engenharia de software, artigos, normas).
- Uma descrição curta de cada tecnologia, com o papel que ela cumpre no sistema e a versão usada. Um quadro com tecnologia, versão e finalidade organiza bem essa parte.
- A justificativa das escolhas, de preferência ligada aos requisitos.

### O que evitar

- **Tutoriais.** O leitor não precisa saber instalar o Django ou criar um componente React. Precisa saber por que essas ferramentas foram escolhidas e o que fazem no sistema.
- **Histórico das tecnologias** ("o Python foi criado em 1991 por...") e listas de vantagens copiadas da página oficial.
- **Conceitos que não aparecem depois.** Se o padrão de projeto não é usado na arquitetura, ele não precisa estar aqui.
- **Fontes fracas** no lugar de livros e documentação oficial.

### Exemplo

**Um contraste entre versão fraca e versão melhor:**

> *Fraca:* O PostgreSQL é um poderoso sistema gerenciador de banco de dados relacional de código aberto, com mais de 35 anos de desenvolvimento ativo, conhecido por sua confiabilidade e robustez.
>
> *Melhor:* Os dados do sistema são armazenados no PostgreSQL, versão 16. A escolha considerou dois fatores. O banco já é mantido pela equipe de tecnologia do campus, o que simplifica a implantação e as cópias de segurança. Além disso, o suporte a restrições de integridade permite garantir no próprio banco que um chamado não seja atribuído a dois técnicos ao mesmo tempo (requisito RN02).

A versão fraca repete a propaganda da tecnologia. A versão melhor diz a versão, o papel no sistema e por que a escolha faz sentido para este projeto.

### Perguntas para revisar o seu capítulo

- Cada conceito apresentado é usado em algum capítulo posterior?
- Cada tecnologia tem versão, papel no sistema e justificativa?
- Há trechos que parecem tutorial ou propaganda?
- As referências são livros, artigos ou documentação oficial?

---

## 3. Soluções Relacionadas

### O que é

Este capítulo corresponde aos Trabalhos Relacionados de um trabalho científico. Ele mostra quais soluções já existem para o mesmo problema e por que o sistema desenvolvido faz sentido mesmo assim.

### Perguntas que ele responde

1. **O que já existe?** Produtos comerciais, ferramentas gratuitas, sistemas institucionais e trabalhos acadêmicos que resolvem o mesmo problema ou parte dele.
2. **Com que critérios elas foram comparadas?** Critérios ligados às necessidades levantadas com os usuários.
3. **Em que o sistema proposto se diferencia?** O que ele oferece que as outras soluções não oferecem, ou por que elas não servem ao contexto (custo, integração, privacidade dos dados, adequação ao processo).

### O que evitar

- **Comparar características irrelevantes** para o problema, só porque aparecem na página do produto.
- **Afirmar que "não existe nada parecido"** sem ter pesquisado. Quase sempre existe algo. Além disso, a banca costuma conhecer essas soluções.
- **Descrever produtos comerciais sem data.** Funcionalidades e preços mudam. Informe quando a consulta foi feita.
- **Esconder que uma solução existente resolve bem o problema.** Se ela resolve, explique por que não foi adotada.

### Como organizar

- Agrupe as soluções por categoria (ferramentas genéricas, sistemas institucionais, trabalhos acadêmicos).
- Para cada categoria, explique o que as soluções oferecem e quais limitações têm em relação ao seu contexto.
- Termine com um quadro comparativo, com os mesmos critérios para todas as soluções, e um parágrafo que mostre o diferencial do sistema proposto.

### Exemplo

**Parágrafo sobre uma categoria de soluções:**

> Ferramentas de chamados de uso geral, como as usadas por equipes de suporte de empresas, oferecem abertura de chamados por formulário, filas de atendimento e notificações por e-mail. Elas atendem bem equipes que recebem chamados de usuários identificados por conta, mas exigem que cada pessoa tenha um cadastro antes de registrar um problema. No contexto dos laboratórios, em que o estudante percebe o defeito durante uma aula e precisa registrá-lo em poucos segundos, essa exigência desestimula o uso. Além disso, essas ferramentas não associam o chamado a um equipamento específico, o que impede obter o histórico de defeitos de cada computador.

O parágrafo descreve o que a categoria oferece, aponta a limitação concreta em relação ao contexto e liga essa limitação a uma necessidade do projeto.

### Perguntas para revisar o seu capítulo

- Os critérios de comparação vêm das necessidades dos usuários?
- Todas as soluções foram avaliadas pelos mesmos critérios?
- Está claro por que as soluções existentes não foram adotadas?
- As informações sobre produtos comerciais têm data de consulta?

---

## 4. Especificação de Requisitos

### O que é

A Especificação de Requisitos descreve **o que** o sistema deve fazer e para quem, sem entrar em como ele será construído. Os requisitos são a referência para o projeto, a implementação e os testes.

### Perguntas que ela responde

1. **Como os requisitos foram levantados?** Técnica usada (entrevistas, questionários, observação, análise de documentos) e com quem.
2. **Quem são os usuários?** Perfis e partes interessadas.
3. **O que o sistema deve fazer?** Requisitos funcionais, como casos de uso, histórias de usuário ou abordagem equivalente.
4. **Com que qualidade?** Requisitos não funcionais, de forma verificável.
5. **Quais regras o sistema deve respeitar?** Regras de negócio.
6. **Os requisitos foram validados?** Protótipos e retorno dos usuários.

### O que evitar

- **Requisitos não verificáveis,** como "o sistema deve ser rápido" ou "a interface deve ser amigável". Associe cada requisito não funcional a uma medida e a um valor esperado.
- **Requisitos que descrevem a solução,** como "o sistema deve usar uma tabela no banco para os chamados". Isso é decisão de projeto.
- **Requisitos sem identificação.** Cada requisito precisa de um código (RF01, RNF01, RN01), porque será citado no projeto e nos testes.
- **Inventar requisitos** que não vieram dos usuários nem do contexto. Se um requisito surgiu de uma decisão do autor, diga isso.

### Exemplos

**Um contraste entre requisito não funcional fraco e melhor:**

> *Fraco:* RNF02. O sistema deve ser fácil de usar.
>
> *Melhor:* RNF02 (usabilidade). Um usuário sem treinamento deve conseguir abrir um chamado em menos de um minuto, a partir da leitura do código afixado no computador.

**História de usuário com critérios de aceitação:**

> RF01. Como estudante, quero registrar um defeito no computador que estou usando para que ele seja consertado antes da próxima aula.
>
> Critérios de aceitação:
> 1. o chamado pode ser aberto sem cadastro prévio, a partir do código do computador;
> 2. o sistema exige a descrição do defeito e aceita uma foto opcional;
> 3. após o registro, o chamado aparece na fila dos técnicos com o laboratório e a bancada identificados.

Os critérios de aceitação tornam a história verificável e serão usados nos testes do capítulo de Verificação e Validação.

### Perguntas para revisar o seu capítulo

- Está claro como e com quem os requisitos foram levantados?
- Todos os requisitos têm código e são verificáveis?
- Algum requisito descreve a solução em vez do problema?
- Os protótipos e o retorno dos usuários mudaram algum requisito? Isso está relatado?

---

## 5. Projeto do Sistema

### O que é

O Projeto do Sistema mostra **como** o sistema foi organizado para atender aos requisitos. Ele apresenta a arquitetura, os modelos de estrutura e de comportamento e as decisões de projeto.

### Perguntas que ele responde

1. **Como o sistema está organizado?** Componentes, camadas, serviços externos e a comunicação entre eles.
2. **Como os dados estão estruturados?** Diagrama de classes ou modelo de dados.
3. **Como os fluxos principais acontecem?** Diagramas de sequência, de atividades ou de estados para os casos mais importantes.
4. **Por que o projeto é assim?** Alternativas consideradas, escolha feita e justificativa, ligadas aos requisitos e aos atributos de qualidade.

### O que evitar

- **Diagramas sem explicação.** Cada diagrama precisa de um ou dois parágrafos que apontem o que ele mostra de relevante.
- **Diagramas gerados automaticamente a partir do código,** com dezenas de classes e atributos. Mostre o modelo de domínio, com o que importa para entender o sistema.
- **Diagramas que não correspondem ao sistema implementado.** Se o projeto mudou durante o desenvolvimento, atualize os diagramas.
- **Decisões sem alternativas.** Dizer apenas o que foi escolhido não mostra que a decisão foi pensada.

### Exemplo

**Parágrafo de decisão de projeto:**

> Para permitir que estudantes abram chamados sem cadastro (RF01), foram consideradas duas alternativas. A primeira era um formulário público, sem nenhuma identificação, que tornaria o sistema vulnerável a registros falsos em grande quantidade. A segunda, adotada, associa cada computador a um código único impresso em uma etiqueta. O formulário só aceita chamados com um código válido e limita o número de chamados abertos por código a cada hora. Essa decisão mantém a abertura rápida exigida pelo RNF02 e reduz o risco de abuso sem exigir cadastro dos estudantes.

O parágrafo apresenta o problema, as alternativas, a escolha e a justificativa, sempre ligando a decisão aos requisitos.

### Perguntas para revisar o seu capítulo

- Cada diagrama é apresentado e explicado no texto?
- Os diagramas correspondem ao sistema que foi implementado?
- As decisões importantes apresentam as alternativas consideradas e a justificativa?
- Está claro como o projeto atende aos requisitos não funcionais?

---

## 6. Implementação

### O que é

A Implementação mostra como o projeto foi transformado em software (ou em hardware). Ela apresenta o ambiente de desenvolvimento, a organização do código, as soluções relevantes e as telas que evidenciam o atendimento aos requisitos.

### Perguntas que ela responde

1. **Com que ferramentas o sistema foi desenvolvido?** Ambiente, controle de versões, padrões de codificação.
2. **Como o código está organizado?** Módulos e responsabilidades.
3. **Quais soluções merecem destaque?** Trechos que resolvem problemas não óbvios.
4. **Como o sistema ficou?** As telas principais, relacionadas aos requisitos que atendem.
5. **Como o sistema foi implantado?** Ambiente de execução e forma de distribuição.

### O que evitar

- **Código demais.** Mostre trechos curtos e relevantes, em geral com menos de 30 linhas. O código completo fica no repositório, com o endereço informado no texto.
- **Capturas de tela de código.** Use o ambiente de código do LaTeX, que permite ler e copiar o trecho.
- **Um manual do usuário** ("clique em Salvar para salvar o chamado"). Se houver manual, ele vai para um apêndice.
- **Telas sem contexto.** Cada tela deve vir com o que ela permite fazer e quais requisitos atende.
- **Dados pessoais reais** nas capturas de tela. Use dados fictícios.

### Exemplo

**Parágrafo que apresenta um trecho de código:**

> O Código 3 mostra a função que atribui um chamado a um técnico. A transação das linhas 8 a 15 bloqueia o registro do chamado durante a atribuição, de modo que dois técnicos não consigam assumir o mesmo chamado ao mesmo tempo. Sem esse bloqueio, os testes de carga mostraram atribuições duplicadas quando dois técnicos abriam a fila no mesmo instante, situação comum no início do expediente.

O parágrafo diz o que o código faz, aponta as linhas importantes e explica por que a solução foi necessária.

### Perguntas para revisar o seu capítulo

- Os trechos de código são curtos e explicados no texto?
- Cada tela é relacionada aos requisitos que atende?
- O endereço do repositório está informado?
- Há dados pessoais reais em alguma captura de tela?

---

## 7. Verificação, Validação e Testes

### O que é

Este capítulo mostra que o sistema funciona e que atende aos requisitos. Ele trata de dois aspectos complementares. A **verificação** responde se o sistema foi construído corretamente. A **validação** responde se o sistema certo foi construído, ou seja, se ele resolve o problema dos usuários.

### Perguntas que ele responde

1. **Como o sistema foi testado?** Tipos de teste (unidade, integração, sistema, aceitação), ferramentas e cobertura.
2. **Os requisitos foram atendidos?** Para cada requisito, como foi verificado e com que resultado.
3. **Os usuários conseguem usar o sistema?** Avaliação com usuários reais, como testes de usabilidade, questionários ou período de uso.
4. **O sistema resolveu o problema?** Indicadores do problema antes e depois, quando for possível medi-los.
5. **O que não funcionou?** Requisitos não atendidos, falhas encontradas e limitações da avaliação.

### O que evitar

- **Dizer apenas que "o sistema foi testado e funcionou".** Mostre quais testes foram feitos e quais foram os resultados.
- **Avaliar só com colegas de curso** quando o sistema é destinado a outro público. Se não for possível avaliar com os usuários reais, diga isso como limitação.
- **Esconder requisitos não atendidos ou falhas.** Eles devem ser relatados e explicados.
- **Coletar dados de pessoas sem cuidado ético.** Explique o objetivo da avaliação aos participantes, obtenha o consentimento deles, não colete dados pessoais desnecessários e converse com o orientador sobre a necessidade de submeter o projeto a um Comitê de Ética em Pesquisa.

### Exemplo

**Parágrafo de apresentação de resultado:**

> A Tabela 6 compara o tempo entre a abertura do chamado e o reparo antes e depois da implantação do sistema. Os valores anteriores foram estimados a partir das anotações dos técnicos. Os posteriores vêm dos registros do próprio sistema, nas seis semanas de uso. O tempo médio caiu de 6 para 2 dias úteis e a proporção de defeitos percebidos apenas durante uma aula passou de 41% para 12%. Parte dessa melhora pode ser atribuída à atenção maior que os técnicos deram aos laboratórios durante a avaliação, efeito que só um período de uso mais longo permitiria separar.

O parágrafo anuncia a tabela, explica a origem dos dados, destaca os números principais e reconhece uma limitação na interpretação.

### Perguntas para revisar o seu capítulo

- Cada requisito, funcional e não funcional, tem a forma de verificação e o resultado?
- A avaliação envolveu os usuários reais do sistema?
- Os requisitos não atendidos e as falhas foram relatados?
- Os cuidados éticos com os participantes estão descritos?

---

## 8. Considerações Finais

### O que é

As Considerações Finais fecham o trabalho. Elas retomam o problema e os objetivos, dizem o que foi entregue, quais são as limitações, o que foi aprendido com o processo e o que pode ser feito a seguir.

### Perguntas que elas respondem

1. **O sistema resolveu o problema? Em que medida?**
2. **Os objetivos foram atendidos?** Onde, no texto, cada um foi tratado.
3. **Em que situação está o sistema?** Em uso, em homologação ou aguardando implantação, e o que falta para colocá-lo em produção.
4. **Quais são as limitações?**
5. **O que foi aprendido com o processo de desenvolvimento?** Dificuldades e decisões que fariam diferente.
6. **O que pode ser feito em trabalhos futuros?**

### O que evitar

- **Apresentar resultados novos.**
- **Repetir o capítulo de Verificação e Validação.** Retome só os resultados que respondem ao problema.
- **Trabalhos futuros genéricos** ("melhorar a interface", "adicionar mais funcionalidades"). Cada sugestão deve vir de uma limitação, de um requisito não implementado ou de um retorno dos usuários.
- **Lições aprendidas vagas** ("o trabalho foi muito enriquecedor"). Diga o que concretamente funcionou ou não funcionou no processo.

### Exemplo

**Parágrafo de limitações e trabalhos futuros:**

> O sistema foi avaliado em apenas dois dos seis laboratórios do campus e durante um único semestre, o que limita a generalização dos resultados. Além disso, a abertura de chamados depende das etiquetas afixadas nos computadores, que precisam ser repostas quando danificadas. Os técnicos sugeriram integrar o sistema ao inventário patrimonial do campus, o que permitiria cadastrar automaticamente os novos equipamentos. Outra extensão possível é usar o histórico de chamados para identificar os computadores com falhas recorrentes e apoiar o planejamento de substituições.

### Perguntas para revisar as suas Considerações Finais

- Há uma frase que diz claramente se o problema foi resolvido e em que medida?
- Cada objetivo específico é retomado?
- A situação atual do sistema está informada?
- Cada trabalho futuro é concreto e ligado a uma limitação ou a um retorno dos usuários?

---

## Projetos de hardware

Em projetos de hardware, a lógica dos capítulos é a mesma, com algumas adaptações:

- **Requisitos** incluem características elétricas, consumo de energia, condições ambientais de operação, dimensões e custo máximo.
- **Projeto** apresenta o diagrama de blocos, a seleção de componentes com justificativa, os esquemáticos e a arquitetura do firmware.
- **Implementação** descreve a montagem, a placa de circuito impresso, a programação do firmware e traz fotos do protótipo.
- **Verificação e Validação** vira **Testes e Medições**, com os procedimentos, os instrumentos usados, os resultados e a comparação com os requisitos.
- Inclua uma **estimativa de custos**, com componentes, quantidades, preços e data da cotação.
- Coloque esquemáticos completos e listas de materiais em apêndices, exportados em PDF para manter a qualidade.

---

## Síntese: a pergunta central de cada parte

| Capítulo | Pergunta central |
|---|---|
| Resumo | Qual problema o sistema resolve, como foi desenvolvido e avaliado e o que isso indica, em um parágrafo? |
| Introdução | Qual é o problema, quem é afetado e o que este trabalho entrega? |
| Fundamentação Teórica e Tecnologias | O que o leitor precisa saber e por que estas tecnologias foram escolhidas? |
| Soluções Relacionadas | O que já existe e por que um sistema próprio faz sentido? |
| Especificação de Requisitos | O que o sistema deve fazer, para quem e com que qualidade? |
| Projeto do Sistema | Como o sistema foi organizado e por que dessa forma? |
| Implementação | Como o projeto virou software e como ele ficou? |
| Verificação, Validação e Testes | O sistema funciona e resolve o problema dos usuários? |
| Considerações Finais | O que foi entregue, o que ficou de fora e o que vem depois? |
