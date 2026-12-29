---
tags: [alinhamento, code-review, cicd]
date: 2026-12-29
---
# Alinhamento DEV

> [!summary] Resumo
> - PRs gigantes tornaram o review linha a linha inviável
> - A qualidade passa a ser garantida por **gates automáticos na CI** (com baseline em "catraca"), e o humano revisa **arquitetura, padrões e requisitos**
> - Propostas: PRs menores, spec revisada antes do código, quality gate com baseline
> - Objetivo da reunião: decidir limite de tamanho, o que o review humano olha e quais gates adotar

## 1. O problema
### Onde estamos
- Desde o SDD, nossas features passam de 6k linhas alteradas por PR
- O review vira "LGTM na fé" ou uma guerra de horas que trava a sprint[^tabnews]
- CI atual: lint, testes automatizados e code review

### Como a área mudou
- **2025:** "O pull request de 1000 linhas, se ninguém tiver lendo, é melhor você nem ter. (...) Te dá uma falsa sensação de segurança."[^galego25]
- **2026:** PRs de 10k linhas já são normais[^montano-talk] e "boa parte das pessoas pararam de fazer code review"[^galego26]
- O Uncle Bob diz que não lê mais o código dos agentes; no lugar disso, impõe "restrições extremas": testes unitários, testes de aceitação, métricas de qualidade, teste de mutação e cobertura[^montano-morreu]
- "Code quality still matters. It matters a lot. I verify it by using tools that measure." (Uncle Bob)[^montano-morreu]
- "Eu acabei virando o gargalo da IA (...) não consigo entregar quatro tarefas ao mesmo tempo se eu precisar ler 10.000 linhas de código por dia."[^montano-gate]

A pergunta deixa de ser "como revisar 6k linhas" e passa a ser **"o que substitui esse review"**. A resposta do Montano: "já surgiu", e são os processos de qualidade automatizados[^montano-morreu].

### O review morreu? Depende do contexto
O próprio Montano separa os dois casos[^montano-morreu]:
- **Projeto solo:** revisar cada linha da IA é "red flag", porque significa que "não colocou nenhum teste de qualidade no pipeline"
- **Time:** ele ainda revisa PRs, "não porque eu não confio no código", mas "porque para mim é importante ter contexto do que tá sendo feito". Ele revisa a **arquitetura**, se os **padrões do projeto** foram seguidos, se os **requisitos** foram implementados, e **testa localmente**
- Em times, o review continua importante: a empresa quer processo e conhecimento compartilhado, não um sistema que só quem fez o merge entende (*bus factor*)

> [!tip] Para nós
> Somos um time, então o review humano continua, mas **muda de objeto**: em vez de ler linhas, olha arquitetura, padrões, requisitos e o comportamento. O resto vai para a CI.

## 2. O que a comunidade está fazendo
Síntese de 8 threads do r/brdev[^reddit], da prática mais citada para a menos citada:
1. **IA como primeira camada de review**: o agente revisa e gera um relatório, e o humano olha o que foi apontado e o que é crítico
2. **Testes como filtro principal**: TDD, pirâmide de testes, e2e, teste que falha antes e passa depois
3. **PRs pequenos ou empilhados**: "PR gigante eu peço pra quebrar antes de olhar, senão a revisão vira só carimbo"
4. **Revisar a spec ou o plano em vez das linhas**: "o review não morreu, ele mudou de camada"
5. **Gates determinísticos na CI**: regras que "não dependem da interpretação dos modelos"
6. **Regras e contexto escritos**: CLAUDE.md, ADRs, política de PR ("te dá suporte pra bloquear PRs")

> [!warning] Riscos citados
> - **IA revisando IA sem humano:** é complacente, "não critica o approach", entra em loop infinito porque não entende trade-off, e "no final ninguém sabe porra nenhuma"
> - **Pressão para aprovar rápido:** revisar passa a ser visto como travar o processo
> - **Cansaço:** "nunca estive tão cansado (...) revisar PR de 300 arquivos"
> - **Responsabilidade:** alguém precisa ser dono do "isso pode ir pra produção?", senão quem faz esse papel é o cliente

## 3. Propostas
### Tamanho de PRs
- Quebrar a feature em PRs empilhados (migration → backend → tela), não um PR por feature[^tabnews]
- Pedir a divisão já na spec, porque o agente faz isso bem quando a spec pede[^tabnews]
- Fast follow: fazer merge do principal e tratar os ajustes pequenos em outro PR[^galego25]
- Referências de limite:
	- ~200 linhas, mas "não gosto de dar números" (1000 linhas de JSON é fácil de ler, 20 linhas podem ser complexas)[^galego25]
	- ~800 linhas, ignorando lockfile, snapshot e arquivo gerado[^tabnews]
	- O PR que o Montano usa de exemplo tem ~800 linhas em 16 arquivos, e mesmo assim ele não revisa linha a linha: o gate faz isso[^montano-gate]

### O que o review humano olha
- Arquitetura, padrões do projeto, requisitos implementados e teste local[^montano-morreu]
- O diff de comportamento: o que mudou de regra e quais testes cobrem isso[^reddit]
- Revisão obrigatória e detalhada só nas partes críticas (migrations, permissões, regras de negócio sensíveis)[^reddit][^montano-morreu]

### Documentação
- Review em duas etapas: revisar a spec antes do código; depois o review do código só confere se ela foi seguida[^tabnews]
- PR com título claro, descrição, screenshots e checklist[^galego25]
- Quem abre o PR consegue explicar em 3 frases o que mudou e onde pode quebrar[^reddit]
- PR em draft quando o caminho ainda está incerto, para receber feedback cedo[^galego25]
- **Manter comentários no código explicando o porquê**: os agentes leem o arquivo que vão alterar, e "comentário perto do código (...) é muito melhor do que tu ter um MD gigante". O Montano diz que está revendo a ideia de que o código é a própria documentação[^montano-gate]
- Registrar decisões importantes (ADR): o porquê importa mais que o como[^fosa-leis]

### CI/CD
**Quality gate com baseline em catraca (*ratchet*)**[^montano-gate]
- Congelar as métricas atuais num `baseline.json`; a regra de ouro: "cada PR pode adicionar código, mas não pode aumentar nenhuma das métricas, nem por uma violação, nem por uma linha, nem por 0,1 ponto percentual"
- O repositório "só pode melhorar a partir dali ou empatar". Refactors melhoram o baseline aos poucos
- **Funciona em codebase ruim**: o projeto dele tem 7% de cobertura e um arquivo de 4.600 linhas, e ainda assim ele "dorme mais tranquilo". Se o gate exigir o ideal logo de cara, tudo falha e nada é mergeado
- Métricas usadas: violações de lint, duplicação de código, cobertura de testes, arquivos acima do limite de tamanho
- Na prática é "colar um monte de ferramentas": ESLint, jscpd (duplicação), Jest (coverage); ou SonarQube / GitHub Code Quality

**Pipeline de exemplo**[^montano-gate]
1. Instalação determinística (`npm ci`)
2. `npm audit`: vulnerabilidade crítica **bloqueia**, alta só **avisa**
3. Lint
4. Testes com coverage
5. Script do quality gate (compara com o baseline)
6. Comentário e sumário no PR, e upload dos relatórios como artefatos, para que o agente consiga ler o que falhou

**Outros pontos**
- O agente faz *babysit* do PR: acompanha a CI e os comentários de review, corrige e resolve as conversas, sem precisar de alguém mandando[^montano-gate]
- Check de tamanho de PR: só aviso nas primeiras semanas, depois bloqueia[^tabnews]
- Regras determinísticas no linter e no pre-commit, [[Fundamentals of Software Architecture#Complexidade Ciclomática (CC)|complexidade ciclomática]], benchmarks e security review automatizado[^montano-talk]
- Bot de review por IA como apoio, não como aprovador final[^reddit]
- Base teórica: funções de adequação, a CI protegendo a arquitetura sem depender de revisão manual[^fosa]

Exemplo de esteira mostrado pelo Montano no Front in Floripa (repare no benchmark *non-blocking*):
![[Pasted image 20261214231217.png]]

## 4. Para decidir
- [ ] Review humano: adotamos o foco em arquitetura, padrões, requisitos e teste local?
- [ ] Onde o review detalhado continua obrigatório (migrations, auth, regras de negócio críticas...)?
- [ ] Quality gate: quais métricas entram no baseline primeiro (lint, duplicação, cobertura, tamanho de arquivo)?
- [ ] O que bloqueia e o que só avisa?
- [ ] Qual limite de linhas por PR? Por quantas sprints fica só como aviso?
- [ ] Quem revisa a spec, e em que momento?
- [ ] Template de PR: o que é obrigatório?

## 5. Decisões
_(preencher na reunião)_

---
[^tabnews]: [TabNews: Como vocês lidam com code review em PRs gigantes na era da IA?](https://www.tabnews.com.br/lucaspaniago/como-voces-lidam-com-code-review-em-prs-gigantes-na-era-da-ia), discussão com plugandship
[^montano-talk]: [Lucas Montano: O que significa ser dev na era da IA](<../Talks/Frontin Floripa [2026]/[Lucas Montano] O que significa ser dev na era da IA.md>), Front in Floripa 2026 ([vídeo](https://youtu.be/9y0u8tabjdQ))
[^montano-gate]: [Lucas Montano: Por que NÃO faço mais Review de AI (Vídeo Técnico)](https://www.youtube.com/watch?v=qToBgU8K4Ms), mai/2026. Quality gate e catraca: [06:34](https://www.youtube.com/watch?v=qToBgU8K4Ms&t=394)–[11:43](https://www.youtube.com/watch?v=qToBgU8K4Ms&t=703) · pipeline: [12:14](https://www.youtube.com/watch?v=qToBgU8K4Ms&t=734) · comentários no código: [15:22](https://www.youtube.com/watch?v=qToBgU8K4Ms&t=922) · "virei o gargalo": [16:55](https://www.youtube.com/watch?v=qToBgU8K4Ms&t=1015)
[^montano-morreu]: [Lucas Montano: Code Review Morreu](https://www.youtube.com/watch?v=XdhI-Dnnrmg), jul/2026. Post do Uncle Bob: [00:25](https://www.youtube.com/watch?v=XdhI-Dnnrmg&t=25) · qualidade é mensurável: [05:50](https://www.youtube.com/watch?v=XdhI-Dnnrmg&t=350) · Gergely e "o que substitui o review": [06:17](https://www.youtube.com/watch?v=XdhI-Dnnrmg&t=377) · solo × time: [10:30](https://www.youtube.com/watch?v=XdhI-Dnnrmg&t=630)–[12:37](https://www.youtube.com/watch?v=XdhI-Dnnrmg&t=757)
[^galego25]: [Augusto Galego: Processos de engenharia que realmente funcionam](https://www.youtube.com/watch?v=vXbNBeithq8&t=1140), Front in Floripa 2025, 19:00–22:41
[^galego26]: [Augusto Galego: A Programação Nunca Mais Vai Ser a Mesma](https://youtu.be/fXX_H_M6xkc?t=250), dez/2026, 04:10–05:17
[^reddit]: Threads do r/brdev: [Morte do code review](https://www.reddit.com/r/brdev/comments/1ys1xil/morte_do_code_review/) · [Como vocês fazem review de código feito por IA?](https://www.reddit.com/r/brdev/comments/1vxgzy1/como_voc%C3%AAs_fazem_review_de_c%C3%B3digo_feito_por_ia/) · [Como melhorar meu processo de code review](https://www.reddit.com/r/brdev/comments/1ygwcqv/como_melhorar_meu_processo_de_code_review_e/) · [Code review acabou tb?](https://www.reddit.com/r/brdev/comments/1xn1r6k/code_review_acabou_tb/) · [Ainda existe QA?](https://www.reddit.com/r/brdev/comments/1ys8lt4/ainda_existe_qa/) · [Code Review](https://www.reddit.com/r/brdev/comments/1vo927g/code_review/) · [Revisão de código gerado por IA](https://www.reddit.com/r/brdev/comments/1vv94ps/revis%C3%A3o_de_c%C3%B3digo_gerado_por_ia/) · [Boas práticas de desenvolvimento com IA](https://www.reddit.com/r/brdev/comments/1xhukm4/boas_pr%C3%A1ticas_de_desenvolvimento_com_ia/)
[^fosa]: [[Fundamentals of Software Architecture#Funções de adequação|Fundamentals of Software Architecture: Funções de adequação]], cap. 6
[^fosa-leis]: [[Fundamentals of Software Architecture#Leis da Arquitetura de Software|Fundamentals of Software Architecture: Leis da Arquitetura]], cap. 1
