---
tags: [alinhamento, code-review, cicd]
date: 2026-12-29
---
# Alinhamento DEV

> [!summary] Resumo
> - PRs gigantes tornaram o review linha a linha inviável
> - Propostas: PRs menores, review da spec antes do código, gates na CI
> - Objetivo da reunião: decidir limite de tamanho, formato de documentação e quais gates adotar

## 1. O problema
### Onde estamos
- Desde o SDD, nossas features passam de 6k linhas alteradas por PR
- O review vira "LGTM na fé" ou uma guerra de horas que trava a sprint[^tabnews]
- CI atual: lint, testes automatizados e code review

### Como a área mudou
- **2025:** "O pull request de 1000 linhas, se ninguém tiver lendo, é melhor você nem ter. (...) Te dá uma falsa sensação de segurança."[^galego25]
- **2026:** PRs de 10k linhas já são normais[^montano] e "boa parte das pessoas pararam de fazer code review"[^galego26]
- A pergunta deixa de ser "como revisar 6k linhas" e passa a ser **"o que substitui esse review"**
- "O que bloqueia de fato o AI slop é evoluir a forma que você revisa seu código"[^montano]

## 2. O que a comunidade está fazendo
Síntese de 8 threads do r/brdev[^reddit], da prática mais citada para a menos citada:
1. **IA como primeira camada de review**: o agente revisa e gera um relatório, e o humano olha o que foi apontado e o que é crítico
2. **Testes como filtro principal**: TDD, pirâmide de testes, e2e, teste que falha antes e passa depois
3. **PRs pequenos ou empilhados**: quebrar a task antes; "PR gigante eu peço pra quebrar antes de olhar, senão a revisão vira só carimbo"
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

### Documentação
- Review em duas etapas: revisar a spec antes do código; depois o review do código só confere se ela foi seguida[^tabnews]
- PR com título claro, descrição, screenshots e checklist[^galego25]
- Quem abre o PR consegue explicar em 3 frases o que mudou e onde pode quebrar[^reddit]
- PR em draft quando o caminho ainda está incerto, para receber feedback cedo[^galego25]
- Registrar decisões importantes (ADR): o porquê importa mais que o como[^fosa-leis]

### CI/CD
- Check de tamanho de PR: só aviso nas primeiras semanas, depois bloqueia[^tabnews]
- Quality gates determinísticos: [[Fundamentals of Software Architecture#Complexidade Ciclomática (CC)|complexidade ciclomática]], regras no linter e no pre-commit[^montano]
- Funções de adequação: a CI protege a arquitetura sem depender de revisão manual[^fosa]
- Bot de review por IA como apoio, não como aprovador final[^reddit]
- Benchmarks e security review automatizado[^montano]

Exemplo de esteira mostrado pelo Montano (repare no benchmark *non-blocking*):
![[Pasted image 20261214231217.png]]

## 4. Para decidir
- [ ] Qual limite de linhas? Por quantas sprints fica só como aviso?
- [ ] Quem revisa a spec, e em que momento?
- [ ] Template de PR: o que é obrigatório?
- [ ] Quais gates entram primeiro?
- [ ] Onde o review humano continua obrigatório (migrations, auth, regras de negócio críticas...)?

## 5. Decisões
_(preencher na reunião)_

---
[^tabnews]: [TabNews: Como vocês lidam com code review em PRs gigantes na era da IA?](https://www.tabnews.com.br/lucaspaniago/como-voces-lidam-com-code-review-em-prs-gigantes-na-era-da-ia), discussão com plugandship
[^montano]: [Lucas Montano: O que significa ser dev na era da IA](<../Talks/Frontin Floripa [2026]/[Lucas Montano] O que significa ser dev na era da IA.md>), Front in Floripa 2026 ([vídeo](https://youtu.be/9y0u8tabjdQ))
[^galego25]: [Augusto Galego: Processos de engenharia que realmente funcionam](https://www.youtube.com/watch?v=vXbNBeithq8&t=1140), Front in Floripa 2025, 19:00–22:41
[^galego26]: [Augusto Galego: A Programação Nunca Mais Vai Ser a Mesma](https://youtu.be/fXX_H_M6xkc?t=250), dez/2026, 04:10–05:17
[^reddit]: Threads do r/brdev: [Morte do code review](https://www.reddit.com/r/brdev/comments/1ys1xil/morte_do_code_review/) · [Como vocês fazem review de código feito por IA?](https://www.reddit.com/r/brdev/comments/1vxgzy1/como_voc%C3%AAs_fazem_review_de_c%C3%B3digo_feito_por_ia/) · [Como melhorar meu processo de code review](https://www.reddit.com/r/brdev/comments/1ygwcqv/como_melhorar_meu_processo_de_code_review_e/) · [Code review acabou tb?](https://www.reddit.com/r/brdev/comments/1xn1r6k/code_review_acabou_tb/) · [Ainda existe QA?](https://www.reddit.com/r/brdev/comments/1ys8lt4/ainda_existe_qa/) · [Code Review](https://www.reddit.com/r/brdev/comments/1vo927g/code_review/) · [Revisão de código gerado por IA](https://www.reddit.com/r/brdev/comments/1vv94ps/revis%C3%A3o_de_c%C3%B3digo_gerado_por_ia/) · [Boas práticas de desenvolvimento com IA](https://www.reddit.com/r/brdev/comments/1xhukm4/boas_pr%C3%A1ticas_de_desenvolvimento_com_ia/)
[^fosa]: [[Fundamentals of Software Architecture#Funções de adequação|Fundamentals of Software Architecture: Funções de adequação]], cap. 6
[^fosa-leis]: [[Fundamentals of Software Architecture#Leis da Arquitetura de Software|Fundamentals of Software Architecture: Leis da Arquitetura]], cap. 1
