---
title: Grokking Algorithms
title_pt: Entendendo Algoritmos
authors:
  - Aditya Bhargava
tags:
  - book
  - algorithms
  - data-structures
---
Anotações sobre o livro “Entendendo Algoritmos - Um guia ilustrado para programadores e curiosos”

---

> [!abstract]+ Sumário
> - [[#Capítulo 1 - Introdução a algoritmos|Capítulo 1 - Introdução a algoritmos]]
>   - [[#Capítulo 1 - Introdução a algoritmos#Tempo de execução|Tempo de execução]]
>   - [[#Capítulo 1 - Introdução a algoritmos#Notação Big O|Notação Big O]]
>   - [[#Capítulo 1 - Introdução a algoritmos#Caixeiro-Viajante|Caixeiro-Viajante]]
>   - [[#Capítulo 1 - Introdução a algoritmos#Recapitulando:|Recapitulando:]]
> - [[#Capítulo 2 - Ordenação por Seleção|Capítulo 2 - Ordenação por Seleção]]
>   - [[#Capítulo 2 - Ordenação por Seleção#Como funciona a memória?|Como funciona a memória?]]
>   - [[#Capítulo 2 - Ordenação por Seleção#Arrays e Listas Encadeadas|Arrays e Listas Encadeadas]]
>   - [[#Capítulo 2 - Ordenação por Seleção#Comparação entre Array e Listas Encadeadas|Comparação entre Array e Listas Encadeadas]]
>   - [[#Capítulo 2 - Ordenação por Seleção#Recapitulando:|Recapitulando:]]
> - [[#Capítulo 3 - Recursão|Capítulo 3 - Recursão]]
>   - [[#Capítulo 3 - Recursão#Caso Base e Caso Recursivo|Caso Base e Caso Recursivo]]
>   - [[#Capítulo 3 - Recursão#Picha de chamados (Call Stack)|Picha de chamados (Call Stack)]]
>   - [[#Capítulo 3 - Recursão#Recapitulando:|Recapitulando:]]
> - [[#Capítulo 4 - Quicksort|Capítulo 4 - Quicksort]]
>   - [[#Capítulo 4 - Quicksort#Dividir para Conquistar (DC)|Dividir para Conquistar (DC)]]
>   - [[#Capítulo 4 - Quicksort#QuickSort|QuickSort]]
>   - [[#Capítulo 4 - Quicksort#Recapitulando:|Recapitulando:]]
> - [[#Capítulo 5 - Tabelas Hash|Capítulo 5 - Tabelas Hash]]
>   - [[#Capítulo 5 - Tabelas Hash#Funções Hash|Funções Hash]]
>   - [[#Capítulo 5 - Tabelas Hash#Tabela Hash|Tabela Hash]]
>   - [[#Capítulo 5 - Tabelas Hash#Colisões|Colisões]]
>   - [[#Capítulo 5 - Tabelas Hash#Recapitulando:|Recapitulando:]]
> - [[#Capítulo 6 - Pesquisa em largura|Capítulo 6 - Pesquisa em largura]]
>   - [[#Capítulo 6 - Pesquisa em largura#O que é um grafo?|O que é um grafo?]]
>   - [[#Capítulo 6 - Pesquisa em largura#Filas|Filas]]
>   - [[#Capítulo 6 - Pesquisa em largura#Pesquisa em largura|Pesquisa em largura]]
>   - [[#Capítulo 6 - Pesquisa em largura#Recapitulando:|Recapitulando:]]
> - [[#Capítulo 7 - Algoritmo de Dijkstra|Capítulo 7 - Algoritmo de Dijkstra]]
>   - [[#Capítulo 7 - Algoritmo de Dijkstra#Trabalhando com o algoritmo de Dijkstra|Trabalhando com o algoritmo de Dijkstra]]
>   - [[#Capítulo 7 - Algoritmo de Dijkstra#A falha do algoritmo de Dijkstra|A falha do algoritmo de Dijkstra]]
>   - [[#Capítulo 7 - Algoritmo de Dijkstra#Recapitulando:|Recapitulando:]]
> - [[#Capítulo 8 - Algoritmos gulosos|Capítulo 8 - Algoritmos gulosos]]
>   - [[#Capítulo 8 - Algoritmos gulosos#Como funcionam|Como funcionam]]
>   - [[#Capítulo 8 - Algoritmos gulosos#Problemas NP-Completo|Problemas NP-Completo]]
>   - [[#Capítulo 8 - Algoritmos gulosos#Recapitulando:|Recapitulando:]]
> - [[#Capítulo 9 - Programação Dinâmica|Capítulo 9 - Programação Dinâmica]]
>   - [[#Capítulo 9 - Programação Dinâmica#Maior substring/subsequência em comum|Maior substring/subsequência em comum]]
>   - [[#Capítulo 9 - Programação Dinâmica#Recapitulando:|Recapitulando:]]
> - [[#Capítulo 10 - K-vizinhos mais próximos|Capítulo 10 - K-vizinhos mais próximos]]
>   - [[#Capítulo 10 - K-vizinhos mais próximos#Funcionamento|Funcionamento]]
>   - [[#Capítulo 10 - K-vizinhos mais próximos#Introdução ao aprendizado de máquina|Introdução ao aprendizado de máquina]]
>   - [[#Capítulo 10 - K-vizinhos mais próximos#Recapitulando:|Recapitulando:]]
> - [[#Próximos passos|Próximos passos]]
>   - [[#Próximos passos#Árvore Binária|Árvore Binária]]
>   - [[#Próximos passos#Índice invertido|Índice invertido]]
>   - [[#Próximos passos#Transformada de Fourier|Transformada de Fourier]]
>   - [[#Próximos passos#Algoritmos Paralelos|Algoritmos Paralelos]]
>   - [[#Próximos passos#Filtro de Bloom|Filtro de Bloom]]
>   - [[#Próximos passos#HyperLogLog|HyperLogLog]]
>   - [[#Próximos passos#SHA|SHA]]
>   - [[#Próximos passos#Simhash|Simhash]]
>   - [[#Próximos passos#Algoritmo de Diffie Hellman|Algoritmo de Diffie Hellman]]
>   - [[#Próximos passos#Programação linear|Programação linear]]
>   - [[#Próximos passos#Conexões|Conexões]]

# Capítulo 1 - Introdução a algoritmos

## Tempo de execução

No início do capítulo 1, o livro aborda o **tempo de execução**, ou seja, quanto tempo um algoritmo leva para executar a função que lhe é passada. A princípio, pode-se achar que isso seja irrelevante, pois algumas soluções têm ganhos de apenas segundos. No entanto, quanto maior for a aplicação, maior será o impacto. Por exemplo:

> [!example]
> Imagine tentar encontrar um número numa lista de 100 números:
>
> - Em uma pesquisa simples, que é o método normal, seria necessário no máximo percorrer 100 números. Porque pode ser que o número certo seja a centésima tentativa
>
> Agora imagine se elevarmos essa lista para 1.000 números ou ainda mais, 10.000 números? O tempo de checagem ficaria altíssimo

Portanto, faz-se necessária a utilização da pesquisa binária. Ao invés de percorrermos toda a lista procurando por um número, podemos simplesmente dividi-la pela metade e verificar em qual das duas partes o número se encontra, seguindo esse caminho até encontrá-lo. Neste processo, o log do número de itens representa o número de tentativas.

$$
\log _2\left(4096\right) = 12
$$

Neste caso em uma lista de 4096 itens, o algoritmo testaria 12 vezes enquanto em uma pesquisa simples o número de testes seria de no máximo 4096.

## Notação Big O

A notação Big O é uma foram de descrever o comportamento do tempo de execução de um algoritmo conforme o tamanho da entrada cresce. É uma ferramenta de análise, usada para medir a eficiência de qualquer algoritmo — incluindo busca binária, busca simples, ordenação, árvores, grafos, etc.

Por exemplo:

> [!note]
> - **Busca simples** → O(n)
>
>   (Você percorre todos os elementos até achar o que procura.)
>
> - **Busca binária** → O(log n)
>
>   (Você divide a busca ao meio a cada passo.)
>
> - **Ordenação por bolha (bubble sort)** → O(n²)
>
>   (Comparações em pares em laços aninhados.)
>
> - **Inserção em árvore binária balanceada** → O(log n)

O foco dele é verificar qual é o pior caso de número de operações em um algoritmo. 

| Algoritmo / Operação | Notação Big O | Tipo de Crescimento | Exemplo de Uso |
|---|---|---|---|
| Acesso direto a array | O(1) | **Constante** | `array[i]` |
| Busca binária | O(log n) | **Logarítmica** | Buscar em array ordenado |
| Busca linear (simples) | O(n) | **Linear** | Buscar em array não ordenado |
| Merge Sort / Quick Sort | O(n log n) | **Quase Linear** | Ordenação eficiente |
| Bubble Sort / Insertion Sort | O(n²) | **Quadrática** | Ordenações simples (arrays pequenos) |
| Algoritmos ingênuos em grafos | O(n³) | **Cúbica** | Caminho entre todos os pares |
| Caixeiro Viajante (brute-force) | O(n!) | **Fatorial / Exponencial** | Problemas de otimização extrema |

## Caixeiro-Viajante

O Caixeiro Viajante é um problema clássico que envolve um vendedor que precisa se locomover entre várias cidades e retornar ao ponto de partida, percorrendo a menor distância possível.

![[grokking-caixeiro-viajante.png]]

No entanto, o verdadeiro desafio está no fato de que o número de possíveis rotas cresce exponencialmente conforme o número de cidades aumenta. Por exemplo:

![[grokking-caixeiro-viajante-rotas.jpg]]

Atualmente, não existe uma solução eficiente para esse problema em larga escala, então, na prática, busca-se reduzir os danos.

## Recapitulando:

- A pesquisa binária é **muito mais rápida** do que a pesquisa simples;
- A rapidez de um algoritmo não é medida em segundos, mas sim pelo **crescimento do número de operações**;
- O tempo de execução de um algoritmo é medido por meio de seu **crescimento**;
- O tempo de execução dos algoritmos é expresso na **notação Big O**;
- O  $O(log N)$ é mais rápido do que $O(n)$, e $O(log N)$ fica ainda mais rápido conforme a lista aumenta

# Capítulo 2 - Ordenação por Seleção

## Como funciona a memória?

A memória do computador funciona como gavetas com endereços, ou seja, ao **"guardar"** um arquivo em um espaço de memória, você acaba ocupando um espaço, e esse espaço tem um nome para que possa ser encontrado/identificado posteriormente.

Para guardar múltiplos itens, existem duas maneiras:

- Arrays
- Listas

## Arrays e Listas Encadeadas

Apesar de parecidas, *arrays* e *listas encadeadas* são diferentes na maneira em que **guardam a informação** na memória.

### Array

O array armazena os dados de forma contígua (um ao lado do outro) na memória. Dessa forma, ao criarmos um array de 3 índices, ele aloca 3 espaços na memória, um ao lado do outro. Se não houver esses 3 espaços consecutivos, ele aloca esses dados em outro local da memória que possua essa quantidade de espaços livres.

Por exemplo:

Ao utilizarmos um array para guardar elementos de uma lista de afazeres, um espaço na memória será alocado com o tamanho do array.

![[grokking-array-memoria.jpg]]

Os dados acima foram alocados um ao lado do outro e, se outra tarefa fosse adicionada, o array buscaria outro espaço na memória que possua 4 espaços livres, gerando um atraso no processo de adição de dados.

Uma forma de contornar isso seria já estabelecer uma quantidade maior de espaços do que a necessária, garantindo que, no momento de adicionar, o espaço já estaria reservado. No entanto, essa "solução" leva a dois problemas:

- O espaço pré-alocado pode não ser utilizado, bloqueando outros recursos que precisem dessa memória.
- Você pode precisar adicionar mais elementos do que o pré-alocado, e então será necessário mover os dados novamente.

### Listas Encadeadas

Diferentemente do array, as listas encadeadas não guardam as informações de maneira contígua, mas sim espalhadas pelo espaço da memória. Para conseguir fazer isso, cada item armazena consigo o endereço do próximo elemento da lista.

![[grokking-lista-encadeada.jpg]]

Dessa forma temos um pro e outro contra:

> [!note]- **Pro**
> As inserções se tornam mais rápidas com listas encadeadas, pois não é necessário verificar os espaços de memória.

> [!note]- **Contra**
> Encontrar dados no meio da lista fica mais lento, pois é necessário percorrer todos os dados anteriores para saber a posição correta

## Comparação entre Array e Listas Encadeadas

| Operação | Melhor escolha | Motivo |
|---|---|---|
| Inserção | Lista Encadeada | Porque basta mudar o endereço para qual o elemento anterior esta apontando |
| Deleção | Lista Encadeada | Porque basta mudar o endereço para qual o elemento anterior esta apontando |
| Acesso Aleatório | Array | Porque os índices e endereços já estão definidos na memória |
| Acesso Sequencial | Lista Encadeada | Poderiam ser ambos, mas a lista encadeada pode ter um desempenho melhor |

## Recapitulando:

- A memória do seu computador é como um **conjunto de gavetas**;
- Para armazenar múltiplos elementos, utiliza-se arrays ou listas;
- No array todos os elementos são armazenados **um ao lado do outro**;
- Na lista, os elementos **ficam espalhados** e cada elemento guarda consigo o endereço do próximo elemento;
- Array permitem **leituras rápidas**;
- Listas permitem **rápidas inserções e eliminações**;
- Todos os elementos de um array devem ser **do mesmo tipo**;

# Capítulo 3 - Recursão

A recursão é o ato de utilizar uma função dentro de si mesma. Apesar de parecer confuso, este recurso deixa o código mais simples e limpo, como pode ser visto no exemplo abaixo:

Imagine você precise procurar por uma chave dentro de diversas caixas que estão uma dentro da outra.

```javascript
function procuraChave(caixa)
{
	for(let item of caixa)
	{
		if(item.ehUmaCaixa())
		{
			procuraChave(item) //Aqui esta a Recursão
		} 
			else if
			{
				console.log("achei a chave")
			}
	}
}
```

## Caso Base e Caso Recursivo

Ao escrever uma função recursiva, é necessário informar quando a função deve parar, portanto a função recursiva tem duas partes:

> [!note]- Caso Recursivo
> Que é quando a função chama a si mesma.

> [!note]- Caso Base
> Que é quando a função não chama a si mesma, evitando um loop infinito.

## Picha de chamados (Call Stack)

A pilha de chamados nada mais é que uma pilha de funções para serem executadas, funciona assim como uma pilha de pratos quando se esta lavando a louça:

- O primeiro prato é lavado e inserido na pilha
- O segundo prato é lavado e inserido na pilha
- O terceiro prato é lavado e inserido na pilha

Desta forma, quando formos enxugar os pratos a ordem será: terceiro, segundo, primeiro. Pois os últimos pratos estão no topo da pia.

O mesmo ocorre com funções em códigos, como no exemplo abaixo.

```javascript
function primeiro()
{
	console.log("Iniciando a primeira função")
	segundo()
	console.log("Finalizando a primeira função")
}
function segundo()
{
	console.log("Iniciando a segunda função")
	terceiro()
	console.log("Finalizando a segunda função")
}
function terceiro()
{
	console.log("Iniciando a terceira função")
	console.log("Finalizando a terceira função")
}
```

No exemplo acima a *call stack* fica assim como na imagem abaixo.

![[grokking-call-stack.jpg]]

Ou seja, a função começa a ser executada, porém é pausada para que outra comece a ser executada. Assim que é finalizada, ela é descartada e a função abaixo sai do estado de pausa e volta a ser executada.
Vale ressaltar que a recursão deve ser utilizada com cautela. Cada chamada de função recursiva empilha um novo quadro na pilha de execução (*call stack*), consumindo recursos de memória. Se a profundidade da recursão for muito grande, a pilha pode exceder seu limite de memória alocado, resultando no ***stack overflow***.

## Recapitulando:

- Recursão é quando uma função **chama a si mesma**;
- Toda função recursiva tem dois casos: **caso-base e caso recursivo**;
- Uma pilha possui duas operações: **push** e **pop**.
- Todas as chamadas de função vão para a **pilha de chamada**;
- A pilha de chamada pode ficar muito grande e causar stack overflow.

# Capítulo 4 - Quicksort

## Dividir para Conquistar (DC)

Dividir para conquistar se trata de uma técnica realizada para facilitar a resolução de problemas. 
Para aplicá-la, utilizamos a **recursividade** estudada no capítulo anterior. Essa técnica consiste em:

1. **Dividir** - Dividir o problema em subproblemas menores, o que nos leva ao caso-base;
2. **Conquistar** - Resolver esses subproblemas, normalmente de maneira recursiva.

Um exemplo de uso o **Merge Sort**:

```javascript
[38, 27, 43, 3, 9, 82, 10]
      /               \
[38, 27, 43, 3]    [9, 82, 10]
   /       \          /     \
[38, 27]  [43, 3]    [9, 82]  [10]
 /   \     /   \      /   \      |
[38] [27] [43] [3]  [9] [82]   [10]
```

Para ordenar a lista `[38, 27, 43, 3, 9, 82, 10]`, o algoritmo a divide até que restem apenas números individuais. Em seguida, ele começa a juntar esses valores novamente, agora de forma ordenada, até reconstruir a lista completa em ordem crescente.

> [!tip]
> O caso-base de um *array* na maioria das vezes será um *array* vazio ou um *array* com apenas um elemento. Se estiver com problemas, utilize esse caso-base

Exemplo de DC em Java contando os números de uma lista.

```java
public class DividirConquistar02 {
    public static int contador(int[] array, int indice){
        if (array.length == indice){
            return 0;
        }
        return 1 + contador(array, indice +1);
    }

    public static void main(String[] args) {
        int[] numeros = {4, 5, 6};

        System.out.println(contador(numeros, 0));
    }
}
```

## QuickSort

O Quick Sort é um algoritmo de ordenação do tipo **"dividir e conquistar"**. Ele funciona dividindo o problema em subproblemas menores, resolvendo cada um individualmente e combinando os resultados.

### Como funciona?

Aqui está o passo a passo básico:

1. Escolhe um "pivô" (um elemento aleatório da lista).
2. Particiona os elementos da lista em dois grupos:
   - Elementos **menores que o pivô** vão para a **esquerda**.
   - Elementos **maiores que o pivô** vão para a **direita**.
3. **Recursivamente** aplica o Quick Sort nas duas partes (esquerda e direita).
4. Junta tudo: esquerda + pivô + direita.

![[grokking-quicksort.jpg]]

### MergeSort

O MergeSort, assim como o QuickSort ordena listas e arrays, porém com algumas diferenças. Ele realiza muitas cópias de elementos do array original para um array auxiliar e depois de volta. Essas operações de cópia são mais lentas e o processo de alocação de memória para o array auxiliar (que pode ser no heap) adiciona uma sobrecarga significativa.

### Pros e Contras (Quick e Merge)

**QuickSort**

| Prós | Contras |
|---|---|
| É mais rápido que o merge nos casos médio | No seu pior caso pode ser muito mais lento, visto que ele pode escolher sempre o pior pivô |
| Utiliza **menos memória**, visto que ao invés de colocar os dados em outro array, ele apenas faz o swap dos elementos | |

**MergeSort**

| Prós | Contras |
|---|---|
| É sempre constante, ou seja, não apresenta o problema do pior caso do quick | Sua constante é maior do que a do quick em casos médio e base |

### Quando usar quick e merge?

> [!note]- Quicksort
> Deve ser usado:
>
> - Em sistemas que permitam um possível atraso na execução
> - Em computadores com memória limitada
> - Se tiver certeza que os elementos virão sempre de modo desordenado, visto que o pior caso do quick é com elementos ordenados

> [!note]- Mergesort
> Deve ser usado quando:
>
> - Em sistemas que é inaceitável possíveis demoras além do esperado, como micro transações financeiras, sistemas de avião, hospital, etc.

🔗 *Conexão:* escolher entre quick e merge é um trade-off clássico (velocidade média × previsibilidade), a [[Fundamentals of Software Architecture#Leis da Arquitetura de Software|Primeira Lei da arquitetura]] aplicada a algoritmos.

## Recapitulando:

- A estratégia DC funciona **dividindo os problemas em problemas menores** até achar o caso base (caso mais fácil). Desta forma se estivermos falando de **arrays e listas, o caso base sempre será um array vazio ou de apenas um elemento**.
- Ao implementar o quicksort, utilize **elementos aleatórios como pivô**. O tempo médio de um quicksort é **O(n log n)**
- A constante pode ser relevante em alguns casos como **quicksort e mergesort**, porém pode ser irrelevante em outros, como **pesquisa binária e pesquisa simples**.

# Capítulo 5 - Tabelas Hash

## Funções Hash

Uma função na qual você insere uma string e depois disso a função retorna um número.
Exemplo:

```javascript
"Olá" -> 2
```

Dessa forma, sempre que a string “Olá” for inserida, ela sempre resultará no número 2. Existem alguns requisitos para uma função HASH, sendo eles:

- Deve ser consistente, ou seja, sempre que inserirmos “Olá” o retorno será 2
- Deve mapear diferentes palavras para diferentes números, ou seja, se inserirmos “Hello” o retorno não poderá ser 2

Então a função HASH **mapeia strings e as relaciona a números**.

## Tabela Hash

Coloque uma função HASH em conjunto com um array e você terá uma estrutura de dados chamada de Tabela Hash. Essas tabelas são extremamente úteis e quase nunca precisarão ser implementadas do zero, vide que as linguagens de programação já vem com uma implementação própria dela.

```javascript
No Javascript podemos considerar duas como hash table

OBJECT
const obj = { nome: "Lucas", idade: 25 };

console.log(obj["nome"]); // Lucas
console.log(obj["idade"]); // 25

MAP
const mapa = new Map();
mapa.set("nome", "Lucas");
mapa.set("idade", 25);
mapa.set({ id: 1 }, "valor com objeto");

console.log(mapa.get("nome"));   // Lucas
console.log(mapa.get({ id: 1 })); // undefined (objetos diferentes na memória)
```

As tabelas hash podem ser usadas para:

- Pesquisas
- Evitar entradas duplicadas
- Como cache

## Colisões

Quando você tem uma função hash, ela pega uma chave qualquer e calcula um índice dentro da tabela.

O problema é que diferentes chaves podem gerar o mesmo índice → isso é chamado de colisão.

Exemplo simplificado:

- Suponha que sua tabela hash tenha 5 posições (índices de 0 a 4).
- Sua função hash é `chave.length % 5`.

Então:

- `"Lucas"` → 5 letras → `5 % 5 = 0`
- `"Maria"` → 5 letras → `5 % 5 = 0`

➡️ As duas chaves caem na **mesma posição da tabela** → colisão.

---

### Como resolver colisões?

Existem algumas estratégias clássicas:

1. **Encadeamento (Chaining)**
   - Cada posição da tabela guarda uma **lista (ou array)** de elementos que caíram no mesmo índice.
   - Então, no exemplo acima, no índice `0` ficaria uma lista: `[("Lucas", valor1), ("Maria", valor2)]`.
2. **Endereçamento aberto (Open addressing)**
   - Se a posição calculada já está ocupada, a função procura outro lugar disponível (ex: índice seguinte, ou baseado em outra regra).
   - Variações:
     - **Linear probing** → procura sequencialmente até achar espaço.
     - **Quadratic probing** → procura em saltos quadráticos (1, 4, 9, …).
     - **Double hashing** → usa uma segunda função hash para achar outra posição.
3. **Re-hashing**
   - Se a tabela está ficando cheia de colisões, cria-se uma tabela maior e recalculam-se todas as posições (redimensionamento).

---

### Impacto das colisões

Idealmente, uma tabela hash tem **O(1)** para inserção e busca,  mas muitas colisões podem degradar a performance para **O(n)** em casos extremos.

Por isso é importante ter:

- **Boa função hash** (espalhar bem os valores);
- **Tabela com espaço sobrando** (load factor baixo).

## Recapitulando:

- Você **nunca precisará implementar uma tabela hash**, visto que as linguagens de programação fornecem nativamente uma implementação desta funcionalidade;
- Uma **tabela hash é feita combinando uma função hash com um array**
- Colisões **são problemas**, é necessário ter uma boa função hash que **minimize colisões**
- Tabelas Hash são **extremamente rápidas** para **pesquisar**, **inserir** e **remover** itens
- Se o fator de carga (load factor) **for maior que 0,7** será necessário **redimensionar para outra tabela maior**
- Tabelas hash são **ótimas para modelar relações entre dois itens**
- Tabelas hash são utilizadas como **cache de dados** (como em um servidor WEB)
- Tabelas hash são **ótimas** para **localizar duplicatas**

# Capítulo 6 - Pesquisa em largura

## O que é um grafo?

Antes de falarmos sobre pesquisa de largura, vamos explorar os grafos. Grafo nada mais é que uma representação visual de conexões utilizando vértices e arestas. 

Um exemplo que podemos representar com grafo seria o seguinte: Imagine que ocorrerá uma festa na escola. Lucas convidou Luis e Felipe, Felipe convidou Ana e Luis também convidou Ana.

![[grokking-grafo-festa.jpg]]

No grafo acima, Lucas é vizinho de Luis e Felipe mas não é vizinho de Ana, pois eles não estão diretamente conectados.

Portanto grafos são uma maneira de representar como diferentes eventos se conectam.

## Filas

Filas em estruturas de dados funcionam como na vida real. Não é possível pegar um elemento aleatório, somente o elemento cujo esta na sua vez. Portanto apenas duas operações são possíveis:

1. **Enqueue** (enfileirar) - Adicionar um número na lista
2. **Dequeue** (desenfileirar) - Remover um número da lista

Filas são estruturas do tipo **FIFO** (First In, First Out), enquanto pilhas são do tipo **LIFO** (Last In, First Out).

## Pesquisa em largura

A pesquisa em largura é um tipo diferente de algoritmo, pois utiliza grafos. Este algoritmo te ajuda a responder duas perguntas:

1. Existe algum caminho do vértice A até o vértice B?
2. Qual o caminho mínimo do vértice A até o vértice B?

---

Imagine que você está procurando a pessoa mais próxima de você que sabe tocar violão.

Você tem amigos → que têm amigos → que têm outros amigos...

A pesquisa em largura serve para explorar camadas de conexões (ou níveis) até achar o que você procura.

### Como funciona?

1. Você começa com um nó inicial (por exemplo, você mesmo).
2. Coloca todos os vizinhos diretos (amigos imediatos) em uma fila.
3. Pega o primeiro da fila, verifica se é a pessoa que você procura.
   - Se for, acabou ✅
   - Se não for, coloca os amigos desse amigo no final da fila.
4. Repete até achar ou até a fila ficar vazia.

**A diferença está na fila**

- A fila (FIFO – primeiro que entra, primeiro que sai) garante que você sempre explore primeiro os mais próximos, depois os mais distantes.
- Isso é o que diferencia a pesquisa em largura da pesquisa em profundidade (DFS).

## Recapitulando:

- A pesquisa lhe diz se **há** um caminho de A até B
- Se esse caminho existir, ela retornará o **caminho mínimo**
- Ao encontrar problemas do tipo “**Encontrar o menor X**”, tente modelar com grafos e utilizar a pesquisa em largura
- Um grafo tem setas e as **relações seguem a direção das setas**. Lucas → Felipe (Lucas convidou Felipe)
- Grafos **não direcionados** não contêm setas e a relação **ocorre nos dois sentidos**. Lucas - Felipe, Lucas é amigo de Felipe e Felipe é amigo de Lucas
- Filas são **FIFO**
- Pilhas são **LIFO**
- As coisas precisam ser verificadas na **ordem em que entraram**, portanto a lista **deve ser uma  fila**
- Consiga um jeito de **armazenar quem já foi verificado**, se não há uma grande possibilidade de **criar um loop**

# Capítulo 7 - Algoritmo de Dijkstra

No capítulo anterior estávamos falando sobre **grafos** e este assunto ainda irá perdurar neste capítulo, porém com uma diferença: o peso. A única coisa na qual estávamos nos importando era a quantidade de passos até chegar ao ponto desejado, agora iremos considerar o peso destes passos, por exemplo:

![[grokking-dijkstra-rotas.jpg]]

Acima temos um trajeto de casa até o trabalho e quero pegar o caminho mais rápido, olhando de forma simples (como estávamos no capítulo passado) o trajeto é o mesmo, visto que ambos passam por apenas um ponto antes de chegar ao destino. Porém, agora com os pesos adicionados, podemos ver que um dos caminhos é mais rápido, já que leva menos tempo para percorrê-lo.

Desta forma podemos concluir que o caminho passando por B é mais rápido que o caminho passando por A, devido que que gasta apenas 12 minutos, enquanto o caminho passando por A gasta 14 minutos.

O algoritmo que iremos ver nesta capítulo aborda esta temática do peso das rotas.

## Trabalhando com o algoritmo de Dijkstra

O algoritmo possui 4 passos:

1. Encontre o vértice mais “**barato**”;
2. Verifique se há um caminho mais barato para os vizinhos deste vértice;
3. Repita isso para todos os vértices deste grafo;
4. Calcule o tamanho final para todos eles.

## A falha do algoritmo de Dijkstra

O único problema para este algoritmo é que ele não calcula pesos negativos. Neste caso vértices que possuem pesos negativos não são levados em consideração na conta, desta forma quando envolver valores negativos o algoritmo pode acabar escolhendo o **caminho errado**.

Então caso tenha um grafo com pesos negativos, o recomendado é utilizar o algoritmo de **Bellman-Ford**.

## Recapitulando:

- A pesquisa em largura é utilizada para calcular o caminho mínimo para um **grafo não ponderado**;
- O algoritmo de Dijkstra é utilizado para calcular o caminho mínimo para um **grafo ponderado**;
- O algoritmo de Dijkstra só funciona quando **não há pesos negativos** no grafo;
- Se o grafo tiver pesos negativos, utilize o algoritmo de Bellman-Ford.

# Capítulo 8 - Algoritmos gulosos

Esse é um tipo de algoritmo que trabalha com aproximação, então nem sempre ele irá entregar o melhor valor. Porém, há casos em que o algoritmo que entrega o valor correto é lento demais devido a grande quantidade de possibilidades e aí que os algoritmos gulosos entram.

Apesar de nem sempre entregar o melhor valor, conseguem se aproximar bem da melhor resposta e ainda são muito mais performáticos do que o algoritmo que “resolveria” a situação.

## Como funcionam

- **Escolha localmente ótima:** Em cada passo, o algoritmo escolhe a alternativa que parece a mais promissora naquele momento, sem olhar para o problema como um todo.
- **Ações irreversíveis:** Uma vez que uma decisão é tomada, ela nunca é desfeita. O algoritmo não retrocede para experimentar outras alternativas.
- **Função de seleção:** É necessária uma função que determine qual a ação mais promissora para cada problema específico.
- **Não garantem a otimização global:** Embora sejam rápidos e eficientes, algoritmos gulosos não garantem uma solução ótima para todos os problemas. A escolha localmente ótima pode, por vezes, não levar à melhor solução para o problema em geral.

## Problemas NP-Completo

Um problema NP é aquele em que, mesmo que não saibamos resolver rapidamente, conseguimos verificar uma solução rapidamente. Já um problema NP-completo é um problema dentro de NP que é tão difícil quanto qualquer outro problema dessa classe. Ou seja, se conseguirmos resolver um NP-Completo de forma eficiente, conseguimos resolver todos os problemas em NP eficientemente.

> [!tip]
> ### SIGLAS - (P) Polynomial Time
>
> É o conjunto de problemas que podem ser resolvidos eficientemente (ou seja, em tempo polinomial) por um algoritmo determinístico.
>
> ### 2. NP (Nondeterministic Polynomial Time)
>
> É o conjunto de problemas cujas soluções podem ser verificadas rapidamente (em tempo polinomial), mesmo que não saibamos como encontrá-las rapidamente.

## Recapitulando:

- Algoritmos gulosos otimizam localmente na **esperança** de acabar em uma otimização global;
- Problemas NP-Completo não possuem solução rápida;
- Se estiver com um problema NP-Completo o melhor a se fazer é usar um **algoritmo de aproximação**;
- Algoritmos gulosos são fáceis de escrever e possuem tempo de execução baixo, portanto são bons algoritmos de aproximação.

# Capítulo 9 - Programação Dinâmica

**Programação dinâmica** é uma técnica de otimização usada em algoritmos para resolver problemas complexos dividindo-os em subproblemas menores e armazenando os resultados desses subproblemas para evitar cálculos repetidos.

A programação dinâmica funciona bem em problemas que têm:

- **Subproblemas sobrepostos**: o mesmo subproblema é resolvido várias vezes.
- **Optimal substructure** (estrutura ótima de subproblemas): a solução do problema maior pode ser construída a partir das soluções ótimas dos subproblemas.

## Maior substring/subsequência em comum

Para calcularmos a semelhança entre duas palavras utilizamos dois tipos de algoritmos:

> [!note]- Maior substring em comum
> Este pega as duas palavras e compara todas as letras procurando por quais dão match, por exemplo:
>
> > [!note]
> > **Facebook → Brook**
> >
> > Entre essas duas palavras temos em comum as letras = book
>
> Para calcular isto utilizamos uma tabela de comparação que funciona como na imagem abaixo.
>
> ![[grokking-maior-substring.png]]

> [!note]- Maior subsequência em comum
> Este pega as duas palavras e compara a sequencia de letras que são match, por exemplo:
>
> > [!note]
> > Facebook → Brook = ook
> >
> > Essas palavras tem a **sequência** “ook” em comum.
>
> Para calcular isso também utilizamos uma tabela.

## Recapitulando:

- Você pode utilizar a programação dinâmica quando o problema pode ser dividido em subproblemas;
- Todas as soluções dinâmicas envolvem uma tabela;
- Os valores na célula são, geralmente, o que você esta tentando otimizar;
- Cada célula é um subproblema, então pense como é possível dividir esse subproblema em mais subproblemas;
- Não existe uma fórmula única para calcular um subproblema em programação dinâmica.

# Capítulo 10 - K-vizinhos mais próximos

O K-Vizinhos Mais Próximos, ou KNN (do inglês *K-Nearest Neighbors*), é um dos algoritmos mais simples e intuitivos no mundo do aprendizado de máquina. A sua ideia central pode ser resumida pelo ditado popular: "diga-me com quem andas e eu te direi quem és".

De forma simplificada, o KNN classifica um novo dado com base nos dados mais próximos a ele. Imagine que você tem um novo ponto de dados e quer saber a que grupo ele pertence. O KNN simplesmente olha para os 'K' vizinhos mais próximos desse novo ponto e, a partir daí, toma uma decisão.

## Funcionamento

O funcionamento do KNN pode ser dividido em algumas etapas principais:

1. **Definição do "K":** O primeiro passo é escolher um número 'K', que representa a quantidade de vizinhos que serão considerados na análise. Esse é um parâmetro crucial para o bom funcionamento do algoritmo.
2. **Cálculo das Distâncias:** Para um novo dado que se deseja classificar, o algoritmo calcula a distância entre ele e todos os outros dados já existentes. A medida de distância mais comum é a **distância euclidiana**, que é basicamente a distância em linha reta entre dois pontos.
3. **Identificação dos Vizinhos Mais Próximos:** Após calcular todas as distâncias, o algoritmo as ordena da menor para a maior e seleciona os 'K' dados com as menores distâncias, ou seja, os vizinhos mais próximos.
4. **Votação (para Classificação):** Em problemas de classificação, o KNN verifica qual a classe mais comum entre os 'K' vizinhos selecionados. A classe que aparecer mais vezes "ganha" e é atribuída ao novo dado.
5. **Média (para Regressão):** Em problemas de regressão, onde o objetivo é prever um valor numérico, o KNN calcula a média (ou a mediana) dos valores dos 'K' vizinhos mais próximos. Esse resultado é a previsão para o novo dado.

Exemplo:

![[grokking-knn.png]]

Na imagem acima temos um ponto desconhecido e queremos classificá-lo entre vermelho ou verde, para isso vamos utilizar o algoritmo de K-Vizinhos:

1. **Definir K:** Primeiro vamos definir um número K, este número é a quantidade de pontinhos vizinhos ao azul que iremos considerar no algoritmo. Neste exemplo vamos considerar 4;
2. Cálculo de distância: Agora vamos pegar os 4 mais próximos para analisar;
3. **Votação**: Com o número de K definido, vamos para a votação e ver quais ganham. No exemplo, 4 foram escolhidos e 4 são vermelhos, portanto é unânime, o ponto desconhecido(azul) é **VERMELHO**.

## Introdução ao aprendizado de máquina

O algoritmo de K-vizinhos é o começo no mundo de aprendizado de máquina, que nada mais é que fazer com que a máquina aprenda sobre padrões e diversos outros tópicos. Esse tipo de tecnologia pode ser percebida em:

### OCR

O OCR é uma tecnologia que converte texto de imagens em dados de textos editáveis e pesquisáveis, portanto quando estamos com uma imagem que as letras não são reconhecidas no CTRL+F, isso quer dizer que o OCR ainda não foi aplicado.

O computador entende e consegue replicar o OCR em duas etapas:

1. Percorre diversas imagens de números e extrai as características de cada um deles;
2. Assim que obtiver uma imagem nova, extrai as características dela e verifica quais são os K-vizinhos mais próximos

De um modo geral, algoritmos OCR medem linhas, pontos e curvas

O ponto em comum de todas as tecnologias de aprendizagem de máquina é sua etapa de treinamento, como esta que foi exemplificada na etapa 1.

### Filtro de SPAM

O filtro de SPAM utiliza o algoritmo de Naive Bayes, suas etapas são:

1. Aprende quais tipos de palavras e assuntos podem ser considerados SPAM, por exemplo:

   > “Você ganhou” == SPAM
   > “Recuperação de senha” == Não SPAM

2. Depois, assim que receber um e-mail ele irá o quebrar em palavras e verificar para cada uma delas a probabilidade de ser SPAM

## Recapitulando:

- O algoritmo de k-vizinhos mais próximos é utilizado na **classificação e regressão**, aonde:
  - Classificação = classificar em grupos
  - Regressão = adivinhar uma resposta (como um número)
- Extrair características significa **converter um item em uma lista de números** que podem ser comparados;
- Escolher boas características é uma parte importante para que um algoritmo de k-vizinhos mais próximos opere corretamente.

# Próximos passos

Aqui iremos estudar 10 algoritmos que são relevantes, porém ainda não foram abordados no livros.

## Árvore Binária

Uma árvore binária é uma estrutura de dados onde cada nó pode ter, no máximo, dois filhos: um à esquerda e outro à direita. Em uma árvore binária de busca (ABB), os valores seguem a regra:

- Esquerda: O valor do nó filho é menor que o nó pai.
- Direita: O valor do nó filho é maior que o nó pai.

Essa organização permite realizar buscas rápidas, inserções e remoções de forma eficiente, descartando metade dos elementos a cada passo. A busca é feita de forma similar a uma busca binária: começamos pela raiz e vamos para a esquerda ou direita, dependendo da comparação.

![[grokking-arvore-binaria.png]]

## Índice invertido

Um índice invertido é um tipo de estrutura de dados usada principalmente em sistemas de busca, como o Google, para tornar a busca mais rápida. Ele é como um "mapa" que associa palavras a onde elas aparecem, permitindo que você encontre rapidamente onde uma palavra ou termo está presente em um conjunto de documentos.

### Como funciona?

Imagine que você tem um conjunto de documentos. Em vez de ler cada documento inteiro para procurar uma palavra, você cria um índice invertido que diz exatamente em qual documento cada palavra aparece.

### Exemplo:

Vamos supor que temos 3 documentos:

1. **Doc 1**: "O gato está no telhado."
2. **Doc 2**: "O cachorro está no quintal."
3. **Doc 3**: "O gato e o cachorro brincam juntos."

Agora, ao invés de procurar em cada documento, você cria um índice invertido. Esse índice lista as palavras que aparecem em todos os documentos e onde elas aparecem. Por exemplo:

- **gato** → \[Doc 1, Doc 3\]
- **cachorro** → \[Doc 2, Doc 3\]
- **está** → \[Doc 1, Doc 2\]
- **no** → \[Doc 1, Doc 2, Doc 3\]
- **telhado** → \[Doc 1\]
- **quintal** → \[Doc 2\]
- **brincam** → \[Doc 3\]
- **juntos** → \[Doc 3\]

### Como isso ajuda?

Quando você quer procurar pela palavra "gato", por exemplo, em vez de olhar em cada documento, você vai direto ao índice e vê que "gato" aparece no Doc 1 e Doc 3. Isso torna a busca muito mais rápida!

### E a parte "invertida"?

O termo invertido vem da ideia de inverter o processo de busca. Em vez de procurar documentos que contêm uma palavra, você constrói um índice que mapeia as palavras para os documentos que as contêm. Isso acelera o processo de busca.

## Transformada de Fourier

Imagine que você está ouvindo uma orquestra. Mesmo de olhos fechados, você consegue distinguir o som grave de um violoncelo, a melodia suave de um violino e o toque brilhante de um trompete. Seu cérebro, de forma intuitiva, está separando uma onda sonora complexa — a música da orquestra — em seus componentes mais simples: os sons de cada instrumento. A Transformada de Fourier é uma ferramenta matemática que faz exatamente isso com qualquer tipo de sinal, seja ele um som, uma imagem ou uma onda de rádio.

### Domínio do Tempo VS Domínio da Frequência

Pense em um smoothie de frutas. Ao prová-lo, você sente o gosto da mistura completa. Isso é análogo a ver um sinal no que chamamos de **domínio do tempo** — como o sinal se comporta a cada instante. A Transformada de Fourier seria como pegar esse smoothie e passá-lo por uma máquina mágica que o separa em copos distintos: um com o puro suco de morango, outro com o de banana, e um terceiro com o de laranja, mostrando a quantidade exata de cada fruta usada. Essa visão separada dos "ingredientes" é o que chamamos de **domínio da frequência**.

### Por Que Isso é Tão Útil?

Analisar um sinal no domínio da frequência abre um leque imenso de possibilidades que seriam muito complicadas ou até impossíveis de realizar no domínio do tempo. As principais vantagens são:

- **Filtragem:** Se um som tem um ruído agudo e irritante, a Transformada de Fourier nos permite identificar exatamente a frequência desse ruído. Uma vez identificada, podemos simplesmente "diminuir o volume" dessa frequência específica e, em seguida, reconstruir o som já sem o ruído. É assim que funcionam os redutores de ruído em softwares de áudio e em fones de ouvido com cancelamento de ruído.
- **Compressão de Dados:** Nossos sentidos não percebem todas as frequências com a mesma importância. Ao tirar uma foto, o formato JPEG usa uma variação da Transformada de Fourier para identificar as frequências espaciais menos importantes na imagem e descartá-las ou representá-las com menos dados. Isso reduz drasticamente o tamanho do arquivo sem que haja uma perda significativa de qualidade visual. O mesmo princípio é usado na compressão de músicas para o formato MP3.
- **Análise e Identificação:** Em áreas como a medicina, a ressonância magnética (MRI) gera sinais de rádio a partir do corpo do paciente. A aplicação da Transformada de Fourier a esses sinais permite a construção de uma imagem detalhada dos órgãos internos. Da mesma forma, astrônomos analisam a luz de estrelas distantes. Ao decompor essa luz em suas frequências (cores), eles conseguem identificar os elementos químicos que compõem aquela estrela.

### Aplicações no Dia a Dia

A Transformada de Fourier é uma tecnologia invisível, mas fundamental, em nosso cotidiano:

- **Música:** Os equalizadores em seu smartphone ou aparelho de som, que permitem aumentar os graves ou os agudos, funcionam ajustando a intensidade de diferentes faixas de frequência do áudio.
- **Comunicações:** Tecnologias como Wi-Fi, 4G e 5G dependem dela para transmitir múltiplos fluxos de dados simultaneamente, sem interferência, alocando diferentes "fatias" de frequência para cada um.
- **Shazam e Aplicativos de Reconhecimento:** Quando você usa o Shazam para identificar uma música, o aplicativo grava um trecho do som, aplica a Transformada de Fourier para criar uma "impressão digital" baseada nas frequências dominantes da música e a compara com um vasto banco de dados.

## Algoritmos Paralelos

Um algoritmo paralelo é um jeito de resolver um problema dividindo o trabalho em partes menores e fazendo essas partes ao mesmo tempo (em paralelo) em vez de uma de cada vez (em série). Dentro do paralelismo temos:

> [!note]- **Paralelismo em thread ou núcleo**
> Também conhecido como paralelismo local ou multi-threading, esse é o tipo de paralelismo que engloba a divisão de problemas para diferentes threads ou núcleos dentro do próprio computador, exemplo:
>
> > [!note]
> > Uma tarefa esta levando muito tempo para ser realizada, portanto foi dividida e colocada em paralelo para que os dois núcleos do computador a executassem ao mesmo tempo.

> [!note]- **Paralelismo distribuído**
> Ocorre em múltiplos computadores (nós) conectados por rede, cada servidor (nó) roda uma parte do algoritmo, ou processa uma parte dos dados. Exemplo:
>
> Algoritmos distribuídos na sua grande maioria utilizam do MapReduce, que nada mais é que ua função que 
>
> > [!note]
> > Um processamento em nuvem ou algo relacionado a big data esta sendo processado e foi splitado em diversos servidores para que o processamento seja feito em paralelo

🔗 *Conexão:* o paralelismo distribuído depende da rede, e aí valem as [[Fundamentals of Software Architecture#As 8 Falácias da Computação Distribuída|8 falácias da computação distribuída]].

## Filtro de Bloom

Um filtro de Bloom é uma estrutura de dados usada para verificar rapidamente se um item *possivelmente está* ou *com certeza não está* em um conjunto.

- É muito rápido e econômico em memória.
- Pode dar falsos positivos (dizer que algo está quando não está), mas nunca falsos negativos (se diz que não está, é certeza que não está).

### Como funciona?

1. Usa um vetor de bits (todos começando com 0).
2. Aplica várias funções hash ao item.
3. Marca certas posições do vetor como 1 ao inserir.
4. Para consultar, verifica se essas posições estão em 1:
   - Se todas estão em 1 → o item pode estar.
   - Se alguma está em 0 → o item com certeza não está.

### Para que serve?

- Evitar buscas desnecessárias em bancos de dados.
- Detectar duplicatas.
- Usado em sistemas como caches, filtros de spam e redes distribuídas.

## HyperLogLog

HyperLogLog é uma estrutura de dados probabilística usada para estimar a quantidade de elementos distintos (cardinalidade) em um conjunto — mesmo quando o conjunto é enorme.

- Muito eficiente em memória: consegue estimar bilhões de elementos usando apenas alguns kilobytes.
- Não armazena os dados em si, apenas uma estimativa da contagem.

### Para que serve?

É usado quando você quer saber "quantos itens únicos tenho?", mas não precisa de exatidão total, apenas uma boa estimativa com baixo custo de memória.

**Exemplos de uso:**

- Contar visitantes únicos em sites.
- Contar palavras únicas em um grande texto.
- Sistemas de análise de dados (como no Redis, Google BigQuery etc.).

### Como funciona (resumo simples):

1. Usa funções hash para transformar cada item em um número binário.
2. Observa o número de zeros à esquerda em cada hash.
3. Quanto mais zeros, maior a chance de que muitos itens únicos foram vistos.
4. Agrupa os dados e aplica uma fórmula estatística para estimar o total de elementos distintos.

### Pontos importantes:

- **Alta eficiência**: funciona bem com conjuntos muito grandes.
- **Probabilístico**: pode ter um pequeno erro (controlável), mas é geralmente muito preciso.
- **Não permite ver os elementos**, apenas contar.

## SHA

SHA (Secure Hash Algorithm) é uma família de funções de hash usadas para gerar sequências únicas e seguras a partir de dados, como textos e arquivos. O mais usado hoje é o SHA-256.

### Uso:

- **Segurança**: Para armazenar senhas ou garantir integridade de dados.
- **Verificação**: Comparar hashes para saber se um arquivo foi alterado.

Exemplo de hash SHA-256 para "gato":

```txt
gato → 6cf4c4d2b8a6c9f593c3e5053c9d0d18e7e132d04b2c5ad832417f03d76063f7
```

### Como o SHA é utilizado para proteger senhas:

1. **Armazenamento Seguro de Senhas:**
   - Em vez de armazenar a senha de um usuário diretamente no banco de dados, o sistema armazena o hash (resultado da função de hash) da senha.
   - Quando o usuário faz login, o sistema gera o hash da senha digitada e o compara com o hash armazenado. Se os dois hashes forem iguais, a senha está correta.
2. **Processo:**
   - Quando o usuário cria uma senha, por exemplo, `minhaSenha123`, o sistema passa essa senha pela função de hash (como SHA-256), e o resultado é um hash único, por exemplo:

     `b7a97c1b37b0a2cc7d62753fd22d5b3c15a6a56e4de1f05794cdfe1da7f4ee0a`.

   - Esse hash é armazenado no banco de dados.
   - Quando o usuário tenta fazer login, o sistema gera o hash da senha digitada e compara com o hash armazenado. Se os hashes forem iguais, o login é permitido.
3. **Segurança:**
   - **Irreversibilidade:** O hash gerado pelo SHA é irreversível, ou seja, não é possível "desfazer" o hash para obter a senha original. Isso impede que alguém, mesmo com acesso ao banco de dados, recupere a senha real.
   - **Salting:** Para aumentar a segurança, o sistema pode adicionar um salt (um valor aleatório) à senha antes de gerar o hash. Isso impede que senhas iguais gerem hashes idênticos e torna mais difícil para atacantes usarem ataques de dicionário ou força bruta.
4. **Vantagens do SHA:**
   - **Segurança:** O hash garante que as senhas nunca sejam armazenadas de forma legível. Mesmo se um atacante acessar o banco de dados, ele verá apenas os hashes, não as senhas reais.
   - **Integridade:** O hash gerado é sempre o mesmo para uma senha específica. Isso significa que, ao fazer login, o sistema pode verificar se a senha digitada corresponde à original sem precisar conhecê-la diretamente.

## Simhash

SimHash é um tipo especial de hash usado para comparar semelhança entre textos.

Diferente do hash tradicional (que muda completamente com pequenas mudanças), o SimHash gera códigos parecidos para textos parecidos.

### Exemplo:

- Texto A: `"o gato dorme no sofá"`
- Texto B: `"o gato dorme no sofa"` *(sem acento)*

  → O SimHash dos dois será **muito parecido**.

Isso permite:

- Detectar textos quase idênticos.
- Encontrar cópias ou plágio.
- Deduplicar conteúdos parecidos.

## Algoritmo de Diffie Hellman

O algoritmo de Diffie-Hellman é um protocolo de troca de chaves que permite que duas partes compartilhem uma chave secreta, mesmo que nunca tenham se comunicado antes, e sem a necessidade de um canal seguro para trocar a chave. Esse método é usado para estabelecer uma chave de criptografia comum, que depois pode ser usada para criptografar a comunicação subsequente entre as duas partes. O mais interessante é que ele permite que essa chave secreta seja compartilhada de forma segura, mesmo que os adversários possam estar observando a comunicação.

## Programação linear

A **Programação Linear** é uma poderosa técnica matemática usada para encontrar a melhor solução possível (como o lucro máximo ou o custo mínimo) para um problema, dadas certas limitações ou restrições. Ela é chamada de "linear" porque todas as relações matemáticas envolvidas são equações ou inequações lineares.

Pense nela como uma forma de tomar decisões ótimas com recursos limitados.

---

### 🎯 Os 3 Componentes Essenciais da Programação Linear

Todo problema de programação linear é composto por três elementos principais:

1. **Variáveis de Decisão:** São as "coisas" que você pode controlar e que precisam ser decididas. Por exemplo:
   - Quantos produtos do tipo A e quantos do tipo B fabricar?
   - Qual a quantidade de cada ingrediente a ser usada em uma ração animal?
   - Quanto dinheiro investir em diferentes tipos de ações?
2. **Função Objetivo:** É a meta que você quer otimizar (maximizar ou minimizar). Ela é uma equação matemática que representa seu objetivo em termos das variáveis de decisão. Por exemplo:
   - **Maximizar Lucro:** `Lucro = (Lucro por produto A * Quantidade de A) + (Lucro por produto B * Quantidade de B)`
   - **Minimizar Custo:** `Custo = (Custo do ingrediente X * Quantidade de X) + (Custo do ingrediente Y * Quantidade de Y)`
3. **Restrições:** São as limitações ou regras que você deve respeitar. Elas representam os recursos limitados, como tempo, matéria-prima, mão de obra ou orçamento. São expressas como inequações ou equações lineares. Por exemplo:
   - **Limite de Matéria-Prima:** `(Matéria-prima usada por A * Quantidade de A) + (Matéria-prima usada por B * Quantidade de B) ≤ Total de matéria-prima disponível`
   - **Limite de Tempo de Máquina:** `(Tempo de máquina por A * Quantidade de A) + (Tempo de máquina por B * Quantidade de B) ≤ Horas de máquina disponíveis`
   - **Não-negatividade:** As variáveis de decisão não podem ser negativas (ex: não se pode fabricar -5 cadeiras). `Quantidade de A ≥ 0`, `Quantidade de B ≥ 0`.

---

## Conexões

- [[Fundamentals of Software Architecture]]: trade-off na escolha entre Quicksort e Mergesort; paralelismo distribuído e as falácias da rede.
