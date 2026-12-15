---
title: Fundamentals of Software Architecture
title_pt: Fundamentos da Arquitetura de Software
authors:
  - Mark Richards
  - Neal Ford
tags:
  - book
  - software-architecture
---
Anotações sobre o livro “Fundamentos da Arquitetura de Software, uma abordagem de engenharia”

---

> [!abstract]+ Sumário
> - [[#Prefácio|Prefácio]]
> - [[#Capítulo 1 - O que é um arquiteto?|Capítulo 1 - O que é um arquiteto?]]
>   - [[#Capítulo 1 - O que é um arquiteto?#Leis da Arquitetura de Software|Leis da Arquitetura de Software]]
> - [[#Capítulo 2  - Como pensa um arquiteto?|Capítulo 2  - Como pensa um arquiteto?]]
>   - [[#Capítulo 2  - Como pensa um arquiteto?#Trade-offs|Trade-offs]]
>   - [[#Capítulo 2  - Como pensa um arquiteto?#Traduzir negócio para tecnologia && arquiteto desenvolve?|Traduzir negócio para tecnologia && arquiteto desenvolve?]]
> - [[#Capítulo 3 - Modularidade|Capítulo 3 - Modularidade]]
>   - [[#Capítulo 3 - Modularidade#Coesão|Coesão]]
>   - [[#Capítulo 3 - Modularidade#Acoplamento|Acoplamento]]
>   - [[#Capítulo 3 - Modularidade#Conascência|Conascência]]
> - [[#Capítulo 4 - Características da Arquitetura|Capítulo 4 - Características da Arquitetura]]
>   - [[#Capítulo 4 - Características da Arquitetura#O que define uma característica de arquitetura?|O que define uma característica de arquitetura?]]
>   - [[#Capítulo 4 - Características da Arquitetura#As 3 grandes famílias de características|As 3 grandes famílias de características]]
>   - [[#Capítulo 4 - Características da Arquitetura#Como essas características podem aparecer?|Como essas características podem aparecer?]]
>   - [[#Capítulo 4 - Características da Arquitetura#A busca pela arquitetura “Menos Pior”|A busca pela arquitetura “Menos Pior”]]
> - [[#Capítulo 5 - Identificando Características de Arquitetura|Capítulo 5 - Identificando Características de Arquitetura]]
>   - [[#Capítulo 5 - Identificando Características de Arquitetura#Perigo da "Arquitetura Genérica"|Perigo da "Arquitetura Genérica"]]
>   - [[#Capítulo 5 - Identificando Características de Arquitetura#Tradução de Idiomas (Negócios → Tecnologia)|Tradução de Idiomas (Negócios → Tecnologia)]]
>   - [[#Capítulo 5 - Identificando Características de Arquitetura#Escalabilidade VS Elasticidade|Escalabilidade VS Elasticidade]]
>   - [[#Capítulo 5 - Identificando Características de Arquitetura#Architecture Katas (Treinamento para Arquitetos)|Architecture Katas (Treinamento para Arquitetos)]]
>   - [[#Capítulo 5 - Identificando Características de Arquitetura#O grande objetivo: A Arquitetura Menos Pior|O grande objetivo: A Arquitetura Menos Pior]]
> - [[#Capítulo 6 - Medindo e Governando Características de Arquitetura|Capítulo 6 - Medindo e Governando Características de Arquitetura]]
>   - [[#Capítulo 6 - Medindo e Governando Características de Arquitetura#Os três desafios da medição de arquitetura|Os três desafios da medição de arquitetura]]
>   - [[#Capítulo 6 - Medindo e Governando Características de Arquitetura#Medidas operacionais e orçamentos de desempenho|Medidas operacionais e orçamentos de desempenho]]
>   - [[#Capítulo 6 - Medindo e Governando Características de Arquitetura#Complexidade Ciclomática (CC)|Complexidade Ciclomática (CC)]]
>   - [[#Capítulo 6 - Medindo e Governando Características de Arquitetura#Medidas de processo (coisas abstratas)|Medidas de processo (coisas abstratas)]]
>   - [[#Capítulo 6 - Medindo e Governando Características de Arquitetura#Governança de Arquitetura|Governança de Arquitetura]]
>   - [[#Capítulo 6 - Medindo e Governando Características de Arquitetura#Funções de adequação|Funções de adequação]]
>   - [[#Capítulo 6 - Medindo e Governando Características de Arquitetura#Engenharia do caos (Simian Army)|Engenharia do caos (Simian Army)]]
> - [[#Capítulo 7 - Escopo das Características de Arquitetura|Capítulo 7 - Escopo das Características de Arquitetura]]
>   - [[#Capítulo 7 - Escopo das Características de Arquitetura#A mudança na visão do escopo|A mudança na visão do escopo]]
>   - [[#Capítulo 7 - Escopo das Características de Arquitetura#"Quantum" de Arquitetura|"Quantum" de Arquitetura]]
>   - [[#Capítulo 7 - Escopo das Características de Arquitetura#Os três pilares de um Quantum|Os três pilares de um Quantum]]
>   - [[#Capítulo 7 - Escopo das Características de Arquitetura#Domain-Driven Design (DDD) e o Fim da "Reutilização Global"|Domain-Driven Design (DDD) e o Fim da "Reutilização Global"]]
>   - [[#Capítulo 7 - Escopo das Características de Arquitetura#Monolito vs. Distribuído|Monolito vs. Distribuído]]
> - [[#Capítulo 8 - Pensamento baseado em componentes|Capítulo 8 - Pensamento baseado em componentes]]
>   - [[#Capítulo 8 - Pensamento baseado em componentes#Módulo VS Componente|Módulo VS Componente]]
>   - [[#Capítulo 8 - Pensamento baseado em componentes#O papel do arquiteto VS do desenvolvedor|O papel do arquiteto VS do desenvolvedor]]
>   - [[#Capítulo 8 - Pensamento baseado em componentes#Particionamento da Arquitetura|Particionamento da Arquitetura]]
>   - [[#Capítulo 8 - Pensamento baseado em componentes#Entity trap|Entity trap]]
>   - [[#Capítulo 8 - Pensamento baseado em componentes#Técnica de descoberta de componentes|Técnica de descoberta de componentes]]
>   - [[#Capítulo 8 - Pensamento baseado em componentes#O Fluxo de Identificação|O Fluxo de Identificação]]
>   - [[#Capítulo 8 - Pensamento baseado em componentes#O problema da granularidade|O problema da granularidade]]
>   - [[#Capítulo 8 - Pensamento baseado em componentes#A Decisão: Monolito vs. Distribuído|A Decisão: Monolito vs. Distribuído]]
> - [[#Capítulo 9 - Fundamentos|Capítulo 9 - Fundamentos]]
>   - [[#Capítulo 9 - Fundamentos#Padrões Fundamentais de Estrutura|Padrões Fundamentais de Estrutura]]
>   - [[#Capítulo 9 - Fundamentos#As 8 Falácias da Computação Distribuída|As 8 Falácias da Computação Distribuída]]
>   - [[#Capítulo 9 - Fundamentos#O perigo do Stamp Coupling|O perigo do Stamp Coupling]]
>   - [[#Capítulo 9 - Fundamentos#Outras Encrencas do Mundo Distribuído|Outras Encrencas do Mundo Distribuído]]
>   - [[#Capítulo 9 - Fundamentos#Conexões|Conexões]]

# Prefácio

O prefácio do livro aborda a volatilidade da área e a dificuldade de mensurar e detalhar o trabalho de um arquiteto de software, pois se trata de uma área aonde os *axiomas* não são padrões tão fundamentados quanto deveriam ser, podendo ser alterados de acordo com a atualização de tecnologias ou padrões de arquitetura.

# Capítulo 1 - O que é um arquiteto?

Há uma grande dificuldade em se definir o que é um Arquiteto de Software e o que ele faz, e isso não é algo específico de uma região ou de um grupo, isso é quase que geral mesmo.

Por se tratar de uma difícil definição, o o livro prefere passar 4 pilares da função para que entenda de uma maneira micro o que um Arquiteto deve fazer, os 4 pilares são:

1. **Estrutura:** Refere-se aos estilos arquiteturais utilizados no sistema, como microsserviços ou arquitetura em camadas.
2. **Características da Arquitetura:** São os critérios de sucesso do sistema (os famosos "-ilities"), como escalabilidade, disponibilidade, confiabilidade e segurança.
3. **Decisões de Arquitetura:** São as regras restritivas que definem como o sistema deve ser construído, determinando o que é ou não permitido (ex: regras de acesso ao banco de dados).
4. **Princípios de Design:** São diretrizes mais flexíveis que oferecem orientação sobre a melhor forma de implementar algo, permitindo que os desenvolvedores escolham a tecnologia mais apropriada para a situação.

Dentro disso possuem outras 8 expectativas que um arquiteto deve cumprir:

1. **Tomar decisões arquiteturais:** Guiar as equipes nas escolhas tecnológicas em vez de apenas ditar regras.
2. **Analisar continuamente a arquitetura:** Avaliar a vitalidade do sistema e agir para evitar a degradação estrutural ao longo do tempo.
3. **Manter-se atualizado:** Acompanhar as tendências da indústria e da tecnologia.
4. **Garantir a conformidade (compliance):** Assegurar que as equipes de desenvolvimento estão seguindo as decisões e princípios estabelecidos.
5. **Exposição e experiência diversas:** Focar na amplitude técnica (conhecer várias tecnologias) em vez de apenas na profundidade (ser especialista em apenas uma).
6. **Conhecimento do domínio de negócios:** Entender o problema de negócio para se comunicar efetivamente com executivos e usuários.
7. **Habilidades interpessoais:** Possuir capacidade de liderança, trabalho em equipe e facilitação.
8. **Compreender e navegar na política:** Saber negociar e justificar decisões, já que quase toda decisão arquitetural será desafiada por desenvolvedores ou *stakeholders*

## Leis da Arquitetura de Software

O livro também define duas leis como sendo as principais da arquitetura de software.

- **Primeira Lei:** "Tudo na arquitetura de software é um *trade-off* (uma concessão)". Se você acha que encontrou uma solução sem desvantagens, provavelmente apenas não identificou o *trade-off* ainda.
- **Segunda Lei:** "O *porquê* é mais importante do que o *como*". Compreender os motivos pelos quais uma decisão foi tomada é muito mais valioso do que apenas entender a estrutura de como ela foi implementada.

🔗 *Conexão:* um exemplo de trade-off em algoritmos: [[Grokking Algorithms#Quando usar quick e merge?|Quicksort × Mergesort]].

# Capítulo 2  - Como pensa um arquiteto?

O foco do capítulo 2 é mostrar o que significa “pensar como um arquiteto”, mostrando como é cruzar a barreira de DEV e ir para ARQUITETO.

Antigamente era normal o profissional cruzar essa barreira e acabar se isolando e deixando a equipe de desenvolvimento de lado, hoje essa opção não é mais viável e pode inclusive comprometer o projeto. Ter contato direto com a equipe de desenvolvimento é fundamental e irá contribuir para que **Arquitetura** e **Desgin de Código** andem lado a lado.

Outra tópico importante é sobre a mudança de foco nos estudos quando arquiteto, visto que:

- **Desenvolvedor = Profundidade**: foca em se especializar e ter sua stack principal fortalecida
- **Arquiteto = Amplitude**: foca mais em saber um pouco de tudo do que tudo de um pouco. Isso é importante porque da uma base e te deixa atualizado sobre as tecnologias e como elas podem ser aplicadas para resolvimento de problemas.

## Trade-offs

Que tudo na arquitetura “depende” nós já sabemos. Tanto que existem diversos memes sobre o maior traço para saber se o cara é arquiteto ser ele falar a palavra **depende** para tudo. Porém por mais engraçado que isso seja, **é verdade**. Na arquitetura nada é errado ou certo, tudo se baseia em trade-offs, portanto basta escolher aquilo que mais te favorece.

## Traduzir negócio para tecnologia && arquiteto desenvolve?

Infelizmente ou felizmente o arquiteto não deve viver apenas no mundinho do código, suas atribuições extrapolam essas barreiras. É extremamente necessário que o arquiteto **entenda as necessidades da empresa**, aqui o seu foco é realmente **traduzir os problemas** que escuta da equipe de negócio em requisitos técnicos como escalabilidade ou perfomance.

Sim, o arquiteto é claramente capaz de desenvolver, mas isso deve ser interpretado de outra maneira. Como um arquiteto precisa sempre participar de reuniões e fazer escolher de uma camada acima, é normal que ele perca grande parte do contato com o desenvolvimento.

Portanto nessa etapa o desenvolvimento vem mais para ajudar em coisas mais simples, fazer revisões com o time e até participar de provas de conceito (as famosas POC’s).

# Capítulo 3 - Modularidade

O capítulo 3 é mais focado em modularidade, que nada mais é que a organização das coisas para que elas não se tornem uma bagunça completa. Na física existe um conceito chamado *entropia*, ela diz que:

> Todo sistema complexo tende à desordem

**E isso não é diferente em código.**

A ideia é separar o código em “gavetas” lógicas para agrupar códigos que tratam sobre o mesmo assunto.

## Coesão

É valido lembrar que existe uma linha muito tênue entre **organizar** e **organizar da maneira correta**. Inclusive é bem fácil ver em diversos sistemas uma modularidade que não faz sentido, entrar em pastas e encontrar coisas que não deveriam estar juntas. Por isso existe o conceito de:

- **Alta Coesão**: É como uma gaveta só de meias, onde todas as partes ali dentro são essenciais umas para as outras e funcionam para o mesmo objetivo.
- **Baixa Coesão**:  É como abrir uma gaveta e encontrar meias, uma panela e um cabo de rede. As coisas estão ali no mesmo arquivo fonte apenas por acaso e não têm relação nenhuma.

## Acoplamento

O acoplamento diz sobre o **nível de dependência** entre essas gavetas que a modularidade gera. Até porque não adianta muito pegar seu feature-based separar tudo por features e depois no final ter features que dependem uma das outras. De forma que excluir uma feature causaria problema de dependência em outras.

O livro divide isso da seguinte forma:

- **Entrada (Aferente):** Quantas outras partes do sistema precisam do seu módulo para funcionar.
- **Saída (Eferente):** De quantas partes externas o seu módulo depende para conseguir fazer o trabalho dele.

Para achar o equilíbrio perfeito no acoplamento, os autores mostram que o arquiteto deve fugir de dois extremos:

- **A Zona da Dor:** O código é super rígido (concreto) e amarrado a várias outras partes. Se você tentar mudar uma vírgula, o sistema inteiro quebra e dói muito para dar manutenção.
- **A Zona da Inutilidade:** O código é tão teórico e abstrato que se torna inútil, sendo quase impossível de entender e usar na prática.

## Conascência

Apesar do nome estranho, "Conascência" é uma ideia bem simples: "se eu mudar o componente A, eu serei obrigado a modificar o componente B para o sistema continuar funcionando?”.

- **Efeito Dominó Estático (Mais tranquilo):** É aquele problema que você vê logo que olha o código. Por exemplo, se você mudar o nome de uma função, obviamente terá que ir no outro componente e atualizar o nome de quem a chama.
- **Efeito Dominó Dinâmico (Perigoso):** É o acoplamento que você só descobre quando o sistema está rodando. Por exemplo, duas coisas precisam rodar em uma ordem exata ou no mesmo milissegundo; se uma atrasar, o sistema inteiro trava ou salva dados pela metade.

A grande dica de ouro que o livro dá para os arquitetos é: **tente sempre transformar os problemas perigosos (dinâmicos) em coisas mais simples de checar (estáticos)**. Além disso, quanto mais longe dois pedaços de código estiverem um do outro dentro do sistema, menos dependentes (acoplados) eles devem ser.

# Capítulo 4 - Características da Arquitetura

O capítulo 4 aborda as *características da arquitetura*, que a priori não quer dizer nada e parece muito amplo, certo? Mas na verdade ele é um velho conhecido, o famoso “**Requisito Não-Funcional**”.

Aqui no livro ele leva esse nome diferente porque os autores não gostam de como o termo “não funcional” pode acabar soando como algo dispensável ou até mesmo inútil. 

Portanto agora vamos entender como ele funciona, quem é e o que fazer com ele do ponto de vista de um arquiteto de software. 

## O que define uma característica de arquitetura?

Para que algo seja considerado uma "Característica de Arquitetura" no seu projeto, ela precisa de ==3 coisas==:

> [!note]- 1\.  **Não pode ser sobre domínio**: ou seja, ela não pode descrever uma regra de negócio.
> ```markdown
> Por exemplo:
> "Deve listar eventos" -> essa porra é um requisito funcional
> "Deve listar eventos em 5000ms" -> isso sim é uma característica de arquitetura
> ```

> [!note]- 2\.  **Deve mudar a estrutura**: Afeta diretamente a forma como você vai desenhar o código ou a infraestrutura.
> ```markdown
> Por exemplo:
> Se for algo que se resolve apenas escrevendo um código mais limpo, é design. 
> Se exigir a criação de um módulo novo ou servidor separado, é arquitetura.
> ```

> [!note]- 3\.  **Tem que ser crítico para o sucesso**: Se essa característica falhar, o projeto inteiro fracassa.
> ```markdown
> Por exemplo:
> Se a segurança de criptografia não funcionar FUDEU
> ```

## As 3 grandes famílias de características

Existem dezenas de tipos de características, as mais famosas são as terminadas em “bilidade”, como: “escalabilidade”, “manutenibilidade”, “testabilidade”, etc. Essas características são divididas em 3 “gavetas”:

- **Operacionais (o sistema rodando)**: tudo no que diz respeito ao sistema no ar, ou seja: o quão rápido ele é (**Perfomance**); o quanto ele pode crescer sem travar (**Escalabilidade**); o quanto ele consegue ficar no ar sem cair (**Disponibilidade**).
- **Estruturais (o backstage do código)**: coisas que afetam o DX: é de boa de inserir novas funções? (**Extensibilidade**); é de boa de dar manutenção e achar possíveis bugs? (**Manutenibilidade e Testabilidade**).
- Transversais (que corta o sistema por inteiro): coisas que afetam todas as área, como segurança (ninguém pode invadir), **Privacidade** e **Acessibilidade**.

## Como essas características podem aparecer?

O arquiteto precisa ter uma veia de investigador nesses casos, porque nem sempre essas características vem de mão beijada, geralmente elas aparecem de duas formas:

1. **Explícitas**: estão descritas no documento de requisitos
2. **Implícitas**: o cliente nunca pediu isso, mas só pela toada você já entendeu que vai precisar ser feito. Ele nunca vai falar “Cria um sistema seguro e que não viva caindo”, mas você sabe que esse é uma característica que COM CERTEZA ele quer.

## A busca pela arquitetura “Menos Pior”

Esse é o tópico de fechamento do capítulo e é muito importante, pois é comum vermos arquitetos novatos tentando implementar “arquiteturas coringas” que em tese servem para qualquer tipo de sistema, mas pode saber que isso é uma **FALÁCIA**.

Não existe uma arquitetura genérica que resolva todos os problemas existentes, por isso o melhor é sempre escolher uma arquitetura analisando os **trade-offs** para ver se eles valem a pena ou não.

Até porque as características brigam entre si, ou seja, se você quiser um sistema 100% SEGURO você já não consegue bater a característica do sistema mais rápido, porque segurança acarreta em lentidão (por isso de apps de banco serem tão lerdos).

> [!tip]
> Pega essa dica: conversa com o stakeholder e tenta entender qual é a característica vital e super importante para o projeto. Com isso em mãos, você trabalha em cima dela.

# Capítulo 5 - Identificando Características de Arquitetura

O capítulo 5 continua no tema de características de arquitetura, aqui iremos entrar de maneira mais profunda nos problemas.

## Perigo da "Arquitetura Genérica"

Para quem esta começando ter uma arquitetura genérica parece ser a melhor solução possível, visto que basta aplicá-la em todos os projetos e ir trabalhando, mas isso gera um grande problema que pode ser exemplificado pelo **Navio Vasa**. Navio Vasa foi um navio construído na Suécia a mando de um rei que quis fazer um navio com tudo que há de melhor:

- canhões grandes;
- maior tamanho de todos;
- mais rápido de todos.

E adivinha o que aconteceu quando colocaram esse navio no mar… **AFUNDOU**. Ou seja, não adianta tentar forçar uma arquitetura que cubra todos os problemas e que funcione como uma **bala de prata**. Por isso a arquitetura genérica é um **anti-padrão**.

## Tradução de Idiomas (Negócios → Tecnologia)

Muita das vezes o stakeholder não vai dizer exatamente quais são as características necessárias no projeto, até porque talvez ele nem saiba os termos técnicos ou possa se esquecer de citá-los explicitamente.
Por isso, o arquiteto precisa agir como um interpretador, ouvindo o que a barreira de negócios tem a dizer tentando traduzir aquilo para a linguagem de arquitetura.

> [!tip]
> Por exemplo:
>
> O stakeholder pode citar “Tempo de chegada ao mercado” **traduzindo** → **Agilidade, Testabilidade e Capacidade de implantação (*Deployability*)**
>
> O stakeholder pode citar “Que o negócio pede vantagem competitiva” **traduzindo** → **Agilidade, Testabilidade, Deployability, Escalabilidade, Disponibilidade e Tolerância a Falhas**

### Características Implícitas e Explícitas

Além de precisar traduzir a linguagem de negócio para arquitetura também é necessário analisar características implícitas e explícitas.

- **Explícitas**: são aquelas que aparecem escritas claramente nos documentos de requisitos do projeto (ex: "o sistema deve suportar 1.000 usuários simultâneos")
- **Implícitas**: são características vitais que quase nunca são listadas nos requisitos, mas que o arquiteto deve extrair do seu stakeholder. Coisas como segurança, disponibilidade e confiabilidade quase nunca são ditas, porém pode ter certeza que qualquer stakeholder vai querer.

### Técnicas de Consenso e Priorização com Stakeholders

Ao serem questionados sobre características pode ser que eles não consigam falar sobre todas ou dar a devida importância para as necessárias, por isso o livro cita uma técnica para resolver isso.

Basta pedir para os stakeholders escolherem 3 características, em qualquer ordem. Isso força discussões importantes sobre o que é vital e ajuda o arquiteto a entender a mente do cliente para analisar os *trade-offs.* Porque além de saber os 3 que mais importam você ainda pode ver o debate entre eles para saber qual é o critério de relevância utilizado.

## Escalabilidade VS Elasticidade

Muitas pessoas confundem e de fato são parecidas, porém tem sim seu grau de disparidade. Segue explicação:

- **Escalabilidade** diz sobre o quanto um sistema pode aguentar um crescimento constante e duradouro de coisas como base de usuários. É algo que vai aumentando com o tempo e o seu sistema deve estar preparado para isso.
- **Elasticidade** diz mais sobre os spikes, ou seja, os picos de usuários, por exemplo. Quem mais sofre com isso são os sites de ingresso, na maioria das vezes o acesso será baixo, mas em caso de um show importante os acessos irão ter um pico gigante e o sistema precisa estar preparado tal pico.

## Architecture Katas (Treinamento para Arquitetos)

Para pra pensar, mesmo que você seja arquiteto quantas vezes você vai ter a chance de poder desenhar uma arquitetura do zero? Levando em consideração que esse número é baixo, como então isso poderia ser treinado? Vide que a melhora só é possível através dos treinos.

Aí entram os ***Katas***, eles são exercícios de treinamento criados por Ted Neward, para que arquitetos possam praticar o design de software em pequenos times e em pouco tempo.

| **Como é feito?** | São entregues problemas de domínio falsos e você precisa encontrar as características e apresentar para outras pessoas validarem |
|---|---|
| **Qual é o prazo de tempo?** | 45 minutos |

## O grande objetivo: A Arquitetura Menos Pior

Depois de tudo que passamos nesse capítulo fica claro que escolher estruturas genéricas e tentar utilizá-las para todo tipo de problema é de longe uma das piores e mais conhecidas saídas de um arquiteto iniciante.

**NÃO BUSQUE UMA BALA DE PRATA**

Infelizmente não existe uma estrutura padrão que se encaixe em todos os projetos, portanto pega o que você conseguiu extrair de características esperadas para o sistema e escolha o design de acordo com os melhores trade-offs para o seu sistema.

Nunca que a estrutura escolhida não apresentará problemas ou pontos ruins, por isso focamos em não escolher A **==MELHOR==**, mas simplesmente a **==MENOS PIOR==**. Então é isso, foca na redução de danos, papai.

# Capítulo 6 - Medindo e Governando Características de Arquitetura

Esse capítulo dedica-se na parte da explicação sobre medição de desempenho e governança. O foco aqui é mostrar como quantificar melhorias e governar software da maneira mais simples e eficiente.

## Os três desafios da medição de arquitetura

Realizar medições em software é um grande problema, os 3 desafios abaixo são os mais comuns

1. **Não é algo físico**: na maioria das vezes a medida tem significado vago e não é tangível, portanto dificulta a medição;
2. **Diferentes definições sobre o mesmo tema**: não há um padrão claro sobre diversos termos como “escala” e “alta performance”, há casos em que existem divergências de significado até na mesma empresa;
3. **Características compostas:** uma característica da arquitetura pode ser composta por outras características, o que dificulta sua medição. Características como “agilidade”, são compostas por testabilidade + *deployability* + modularidade.

## Medidas operacionais e orçamentos de desempenho

O que é preciso entender desse tema é que nada é tão simples quanto parece. É muito simples e muito utilizado medições rasas aonde o arquiteto simplesmente sai testando os endpoints e features do sistema medindo o tempo.

De certa forma até ajuda, mas isso descaracteriza e generaliza qualquer tipo de teste real. Fazendo dessa forma você ignora possíveis tópicos e fatos importantes, como os outliers. Onde uma minoria das requisições pode estar demorando 10 vezes mais. É vital medir os tempos máximos e específicos (percentis 95/99).

Outro tópico importante é sobre os **orçamentos de desempenho**, não basta apenas medir, pe importante definir “orçamentos” e exibir que eles sejam cumpridos. Como "a tela deve carregar em no máximo 500ms”.

## Complexidade Ciclomática (CC)

Complexidade Ciclomática é uma métrica que avalia o quanto o seu software tem de complexidade. No geral ele conta pontos de decisão (**`if`**, **`else`**, **`switch`**) para avaliar o quão complexo e difícil de manter é um trecho de código.

Logicamente ter trechos de código complexos não é um problema, ainda mais quando o código resolve um problema complexo de fato. Isso é chamado de **Complexidade Essencial**. O problema real vem quando o seu código se torna algo extremamente complexo e resolve um problema simples, isso é chamado de **Complexidade Acidental**.

Se você pode ter um código simples, porque não ter?

## Medidas de processo (coisas abstratas)

Como dito acima existem características que são abstratas, como agilidade. Como medir isso, vide que isso é um critério completamente abstrato.

Para isso os arquitetos devem quebrar a característica em partes, no caso da agilidade ela pode ser quebrada em verificar **Testabilidade** (através de ferramentas de cobertura de código) e a **Capacidade de Implantação /** ***Deployability*** (medindo o tempo de *deploy*, a porcentagem de falhas nas entregas e os bugs gerados. A junção disso pode ser considerado agilidade.

## Governança de Arquitetura

A palavra vem do grego kubernan (pilotar/guiar), é qualquer aspecto do processo de desenvolvimento onde o arquiteto precisa exercer controle para proteger o sistema. 

Na vida real isso se traduz em: garantir que a equipe como um todo não quebre os contratos da arquitetura. Por isso precisa sempre ficar analisando código para verificar se não foi quebrada a modularidade, decisões de camada e de comunicação entre camadas, etc.

## Funções de adequação

Como aplicar a governança de arquitetura é muito trabalhoso, são utilizadas as funções de adequação. São as ferramentas ou mecanismos que automatizam a proteção da arquitetura. Em vez de revisar código manualmente, o arquiteto insere ferramentas na esteira (CI/CD) para testar a governança.

Na prática da pra usar o JDepend para reprovar o deploy se os desenvolvedores criarem Dependências Cíclicas (módulos presos num ciclo infinito de importação), ou o ArchUnit/NetArchTest para garantir que uma camada do sistema não pule a outra para acessar o banco de dados direto.

## Engenharia do caos (Simian Army)

Tentar se preparar para um momento de caos como uma queda da AWS é sempre bem difícil, porque é algo que raramente cai e testar isso levaria muito tempo e trabalho. Para isso a Netflix inventou o Simian Army, sua função é literalmente alastrar o caos na aplicação. Aqui o jogo é emular um caos total e ver como sua aplicação se sai.

O mais importante disso é levar a lição: **O arquiteto não deve projetar pensando** ***SE*** **o sistema vai quebrar, mas sim assumindo** ***QUANDO*** **ele vai quebrar.**

# Capítulo 7 - Escopo das Características de Arquitetura

O capítulo aborda de maneira geral a visão sobre o escopo da arquitetura.

## A mudança na visão do escopo

Antigamente assumia-se que características de arquitetura deveriam ser aplicadas no sistema inteiro, portanto quando se pensava em escalabilidade a ideia era aplicar isso para o sistema inteiro. E não que isso seja um problema, até porque era compatível com a realidade da época.

Atualmente com o avanço da modularização e de arquiteturas com microsserviços esse escopo foi alterado, vide que é possível personalizar e trabalhar características de arquitetura de maneira individual. 

Imaginando um sistema com diversos microsserviços é possível implementar diversas características que antes se divergiam quando o sistema era unificado.

## "Quantum" de Arquitetura

Quantum é a medida utilizada na arquitetura para medir quantas partes do sistema são realmente isoladas, portanto a cada parte isolada equivale a uma unidade de quantum e esse número é somado no final.

Vale lembrar que existe um grande porém, imaginando que temos dois microsserviços e eles consomem do mesmo banco de dados temos apenas uma unidade de quantum. Já que em uma possível queda do banco de dados, ambos estariam fora.

Sua definição técnica é: 

> *Um artefato implantável de forma independente, com alta coesão funcional e conascência síncrona*

## Os três pilares de um Quantum

1. **Implantação Independente:** O artefato precisa ter absolutamente tudo o que precisa para rodar sozinho, incluindo o banco de dados
2. **Alta Coesão Funcional:** O artefato deve ter um propósito único e focado, resolvendo um fluxo de trabalho específico do negócio em vez de fazer várias coisas genéricas ao mesmo tempo
3. **Conascência Síncrona (Comunicação):** Se o Serviço A chama o Serviço B de forma síncrona (fica esperando a resposta), eles ficam amarrados. Se o Serviço B for lento, o Serviço A também será. Logo, chamadas síncronas forçam os dois componentes a terem as mesmas características operacionais, fundindo-os no mesmo *Quantum* durante aquela chamada. Para separar em dois *Quanta*, usa-se comunicação assíncrona

## Domain-Driven Design (DDD) e o Fim da "Reutilização Global"

Antes do DDD os projetos podiam ser considerados grandes bagunças, já que o foco era poder reutilizar códigos e camadas. A ideia até que não é ruim, mas o caos de verdade vem quando você precisa algo de CLIENTE e se depara com diversos arquivos, funções, pastas e não tem a mínima ideia de onde as coisas ficam. **Acoplamento altíssimo.**

Com a chegada do DDD foi possível identificar que separar as coisas por domínio era muito mais eficiente, mesmo que dessa forma acabavam sendo criados códigos e dados duplicados. No fim, o *trade-off* vale a pena.

## Monolito vs. Distribuído 

> [!tip]
> O estudo de caso **"Going, Going, Gone"** (que é a expressão em inglês para "Dou-lhe uma, dou-lhe duas, vendido!" usada em leilões) é um dos *Architecture Katas* (exercícios práticos) mais famosos do livro. Ele é usado repetidas vezes nos capítulos para mostrar como as decisões arquiteturais evoluem do início ao fim de um projeto.

Essa briga de monolito e distribuído já é antiga e para mim que sempre esteve de fora me parecia algo muito distante, mas na realidade nem é tão complicado assim. O livro nos passou um kata de nome “Going, Going, Gone” aonde ele pede um sistema de leilão e é possível captar algumas características de arquitetura.

O maior problema é que as características são opostas entre si e chegando nessa etapa temos duas opções:

- Validar com o stakeholder a real necessidade e prioridade das características com o intuito de enxugá-las e deixar somente as que não se contrapõe
- Como as características se opõe, podemos contabilizar dois QUANTA, ou seja, para realização dessa arquitetura é necessário a utilização de um sistema distribuído

Então a partir disso podemos tirar duas lições:

> [!note] 1️⃣
> Se o sistema inteiro puder compartilhar o mesmo nível de escalabilidade, disponibilidade e performance, **1 único Quantum** é suficiente, e uma **arquitetura monolítica** é a melhor escolha.

> [!note] 2️⃣
> Se o arquiteto percebe que uma parte do sistema exige características totalmente diferentes de outra (ex: o Leiloeiro não pode cair de jeito nenhum, mas os Licitantes exigem alta escalabilidade), o sistema naturalmente exige **múltiplos Quanta**. Isso direciona o arquiteto obrigatoriamente para uma **arquitetura distribuída** (como Microsserviços), onde cada parte pode ser escalada e protegida individualmente

# Capítulo 8 - Pensamento baseado em componentes

## Módulo VS Componente

Há muita confusão sobre o uso desses termos e a diferença entre eles é muito grande e simples.

- **Módulo:** esse cara é um agrupamento lógico de código, como um pacote ou namespace;
- **Componente:** enquanto o componente seria mais como a manifestação física do módulo, ou seja, empacotamento real como arquivo `.jar` no Java, .`dll` no .NET ou um `gem` no Ruby.

## O papel do arquiteto VS do desenvolvedor

Essa barreira entre um e outro é muito discutida e inclusive pode mudar de acordo com a linha de pensamento da equipe, porém a separação que o livro nos apresenta é:

- **Arquiteto:** Tem papel focado na **identificação e design dos componentes de alto nível**
- **Desenvolvedor:** Tem papel focado em **projetar o interior do componente cumprindo as guard rails impostas pelo arquiteto**. Algo como trabalhar em como as classes serão estruturadas e como as funções serão executadas aplicando os padrões de design adequados.

## Particionamento da Arquitetura

Como já dito por aqui, o DDD veio para mudar o mercado e a maneira como as pessoas pensam em desenvolvimento. Antes do DDD esse particionamento da arquitetura poderia ser feito de maneira técnica, ou seja, agrupando códigos por similaridade, como: 

- /Apresentacao
- /Negocios
- /Persistencia

A primeira vista pode ser até algo não muito difícil de trabalhar, mas o problema é que isso causa muito vazamento de regra de negócio e gera uma mistura de código que complica muito a vida de quem vai realizar manutenções e alterações.

Já com o particionamento de domínio esse problema foi eliminado, já que nele estamos agrupando código por fluxos reais, por exemplo:

- /User
  - /Repository
  - /Services
  - /Controller

Nessa forma acima, temos um código agrupado pelo fluxo real de um usuário. Além disso as camadas possuem separação lógica, portanto repository é puro e não possui regra de negócio, enquanto o service é quem de fato aplica a regra de negócio.

## Entity trap

É uma armadilha comum achar que como estamos particionando por domínio basta ir separando os domínios pelas tabelas do banco, isso é considerado um anti-padrão. Fazer dessa forma no máximo te daria um mapeamento do banco.

## Técnica de descoberta de componentes

Existem 3 abordagens principais para extrair blocos de construção a partir dos requisitos, seguem:

1. **Actor/Actions:** Mapeia os usuários do sistema (atores) e o que eles fazem (ações), baseando os componentes nesses papéis;
2. **Event Stormin:** Usado em sistemas de microsserviços e DDD, o arquiteto finge que o sistema opera via mensagens, identificando eventos e reações para desenhar o fluxo;
3. **Workflow:** Modela os componentes baseado nas etapas macro do fluxo de trabalho sem focar em eventos.

## O Fluxo de Identificação

O design de componentes é um ciclo iterativo. O arquiteto pode planejar um único componente logicamente coeso no início. Porém, ao analisar as "Características de Arquitetura", ele percebe necessidades conflitantes (uma parte exige alta disponibilidade e outra alta escalabilidade).

## O problema da granularidade

Encontrar a granularidade exata de um componente é um dos trabalhos mais duros do arquiteto. Como nas caixinhas individuais, componentes muito granulares e pequenos exigirão comunicação de rede excessiva para concluir algo útil, gerando gargalos de desempenho. Por outro lado, componentes muito grossos geram acoplamento interno gigante, prejudicando características como testabilidade e capacidade de deploy, já que tudo está duramente amarrado (como no contêiner).

## A Decisão: Monolito vs. Distribuído

Após modelar os componentes, o arquiteto usa o conceito de Architecture Quantum para definir a topologia. Se a análise apontar que o sistema inteiro pode compartilhar o mesmo banco de dados e as mesmas características (1 Quantum), a solução é uma **Arquitetura Monolítica**. Mas se os componentes têm necessidades operacionais divergentes que forçam a separação física de bancos e deploys (Múltiplos Quanta), o arquiteto é obrigado a escolher uma **Arquitetura Distribuída** (ex: Microsserviços).

# Capítulo 9 - Fundamentos

O Capítulo 9 abre a Parte II do livro, mudando o foco para os Estilos de Arquitetura. Os autores estabelecem a base técnica para entender a grande diferença entre o mundo monolítico e o distribuído, além de alertarem sobre as famosas e perigosas armadilhas da rede.

## Padrões Fundamentais de Estrutura

Ao longo da história da arquitetura, alguns padrões básicos sempre aparecem para organizar o código e os deploys:

- **Big Ball of Mud (Grande Bola de Lama):** É a completa falta de estrutura arquitetural. Um sistema macarrônico, emaranhado ("duct-tape-and-baling-wire"), onde as informações são compartilhadas de forma promíscua e duplicada entre elementos distantes. Geralmente surge de forma inadvertida devido à falta de governança sobre a qualidade do código e da estrutura.
- **Arquitetura Unitária:** O modelo mais antigo, onde o software rodava em um único computador físico.
- **Cliente/Servidor (Two-Tier):** Separa a aplicação em duas camadas técnicas principais: o frontend (cliente) e o backend (servidor). Pode ser o clássico desktop conectado diretamente a um banco de dados, ou um navegador web acessando um servidor web.
- **Três Camadas (Three-Tier):** Muito popular no fim dos anos 90, divide o sistema de forma física em três partes: o banco de dados, o servidor de aplicação e a camada de apresentação (HTML/JavaScript).

> [!tip]
> **O legado da herança do Java**
> Na época em que o Java foi criado, o modelo de **três camadas** era a grande febre da indústria. Os criadores da linguagem assumiram que essa arquitetura duraria para sempre e decidiram embutir a serialização diretamente no coração da classe raiz Object. 
>
> Hoje, esse modelo de três camadas caiu em desuso, mas o Java carrega essa "herança" até hoje por questões de compatibilidade reversa, o que frustra severamente os designers modernos da linguagem. Isso prova como as decisões de design de longo prazo podem cobrar um preço alto no futuro.

## As 8 Falácias da Computação Distribuída

Cunhadas por L. Peter Deutsch em 1994, estas falácias são falsas premissas que os desenvolvedores e arquitetos assumem como verdadeiras e que destroem sistemas em produção:

1. **A rede é confiável:** 
Não é. Falhas acontecem o tempo todo e é por isso que precisamos projetar pensando em timeouts e disjuntores (circuit breakers). Quanto mais um sistema depende da rede, menos confiável ele potencialmente se torna.
2. **A latência é zero:** 
Fazer uma chamada local ($tlocal$) leva nanossegundos ou microssegundos; fazer uma chamada remota de rede ($tremote$) leva milissegundos. A latência remota é sempre maior. Além disso, medir o desempenho apenas pela "latência média" é uma armadilha; deve-se focar na latência de cauda longa (percentis 95 e 99).
3. **A largura de banda é infinita:** 
Trafegar dados pela rede consome recursos preciosos. Sistemas distribuídos utilizam a banda intensamente, o que pode gargalar a rede, prejudicar a latência e afetar a confiabilidade global.
4. **A rede é segura:** 
O perímetro seguro é uma ilusão. Mover-se para o modelo distribuído aumenta absurdamente a superfície de ataque, exigindo segurança em cada endpoint, o que acaba deixando a comunicação síncrona mais lenta.
5. **A topologia nunca muda:** 
Roteadores, firewalls e switches mudam constantemente. Uma "pequena" atualização de rede feita de madrugada pode invalidar todas as suas premissas de latência e disparar alarmes e timeouts pela manhã.
6. **Existe apenas um administrador:** 
Em grandes empresas, existem dezenas de administradores de rede agindo de forma independente. Isso exige um esforço gigante de coordenação que não existe no monolito.
7. **O custo de transporte é zero:** 
Montar uma infraestrutura distribuída custa muito dinheiro em servidores, gateways, firewalls, subnets e proxies.
8. **A rede é homogênea:** 
Redes reais são feitas de equipamentos de vários fabricantes diferentes (Cisco, Juniper, etc.) que nem sempre trabalham 100% em harmonia, o que pode causar perda ocasional de pacotes.

🔗 *Conexão:* o [[Grokking Algorithms#Algoritmos Paralelos|paralelismo distribuído]] divide o processamento entre máquinas na rede e fica sujeito a essas falácias.

## O perigo do Stamp Coupling

Imagine que o seu serviço de `Wishlist` precisa apenas do nome do cliente para renderizar uma tela. Ele faz uma chamada para o serviço de `Customer Profile`, que por sua vez devolve um JSON enorme de 500 KB contendo 45 atributos desnecessários. Se essa chamada acontecer 2.000 vezes por segundo, você estará consumindo 1 GB de largura de banda puramente com dados inútei! Esse acoplamento de dados desnecessários é o **Stamp Coupling**.

Como resolver? O livro lista algumas saídas:

- Criar endpoints REST privados específicos;
- Usar seletores de campos (field selectors) no contrato;
- Utilizar GraphQL para desacoplar os contratos;
- Usar contratos orientados a valor com Consumer-Driven Contracts (CDCs);
- Usar endpoints de mensageria interna.

## Outras Encrencas do Mundo Distribuído

Além das 8 falácias, o arquiteto precisa lidar com três grandes problemas ao sair do monolito:

- **Logs Distribuídos:** Em vez de olhar um arquivo de log único, os logs agora ficam espalhados por dezenas de servidores e em formatos diferentes. Ferramentas de consolidação como o Splunk ajudam, mas apenas arranham a superfície da complexidade de rastrear o fluxo de uma transação.
- **Transações Distribuídas:** No monolito, gerenciar consistência é fácil usando transações ACID locais (commit e rollback). No mundo distribuído, manter a consistência de dados entre múltiplos bancos de dados independentes é extremamente complexo.
- **Manutenção e Versionamento de Contratos:** Como os serviços são independentes e mantidos por times diferentes, gerenciar as versões das APIs, evitar quebras de contratos e planejar a depreciação de rotinas antigas exige um esforço político e técnico enorme.

---

## Conexões

- [[Grokking Algorithms]]: trade-off na escolha entre Quicksort e Mergesort; paralelismo distribuído e as falácias da rede.
