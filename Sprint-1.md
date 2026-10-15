# Sprint 1 — Grupo (?)

**Primeira etapa:** 16/10/2026  
**Repositório do grupo:** https://github.com/bielzinmene/UnB_RU  
**Branch de integração:** `sprint-1`

## Integrantes

| Nome completo | Matrícula | Usuário no GitHub | Responsabilidade nesta sprint |
| ----------------------------|-------------|----------------|-----------------------|
| [Gabriel Menezes de Araújo] | [241020803] | [@bielzinmene] | Cadastro de estudante |
| [Integrante 2] | [Matrícula] | [@usuário] | [Funcionalidade] |
| [Integrante 3] | [Matrícula] | [@usuário] | [Funcionalidade] |
| [Integrante 4] | [Matrícula] | [@usuário] | [Funcionalidade] |
| [Integrante 5] | [Matrícula] | [@usuário] | [Funcionalidade] |

## Papéis

- **Scrum Master:** [Erica].
- **Product Owner:** [Gabriel].
- **Como os papéis foram exercidos:** [descrever brevemente as responsabilidades assumidas nesta sprint].

## Funcionalidades e pontos

Cada integrante é responsável por especificar pelo menos um cenário feliz e um cenário triste para sua funcionalidade. Os pontos abaixo são estimativas acordadas pelo grupo; a velocidade será calculada a partir dos pontos efetivamente concluídos.

**Pontos planejados:** [soma dos pontos das histórias selecionadas].  
**Pontos concluídos na Sprint 1:** [soma dos pontos das histórias aceitas conforme o critério do grupo].  
**Critério para considerar uma história concluída:** [definir o que conta como concluído nesta primeira etapa].

## Regras de negócio por funcionalidade

### Cadastro de estudante — issue #1

- O cadastro é destinado a estudantes; cadastro por SIAPE fica fora do escopo desta funcionalidade.
- Nome completo, matrícula, senha e confirmação de senha são obrigatórios.
- A matrícula contém exatamente nove dígitos numéricos. Os dois primeiros indicam o ano de ingresso no formato `20AA`, que não pode ser posterior ao ano atual. O terceiro indica o semestre e deve ser `1` ou `2`.
- Nesta sprint, uma matrícula que atende a esse formato é considerada de estudante, sem consulta a uma base externa.
- A senha contém pelo menos oito caracteres, incluindo número, letra maiúscula, letra minúscula e caractere especial. A confirmação deve ser igual à senha.
- Uma matrícula já cadastrada é recusada com a mensagem **“Matricula já existente”**.

- **Responsável pela especificação:** [nome]. **Revisor:** [nome]. **PR interno:** [link].

### [Funcionalidade 2 — issue]

- [Regras de negócio aprovadas pelo grupo.]
- **Responsável:** [nome]. **Revisor:** [nome]. **PR interno:** [link].

### [Funcionalidade 3 — issue]

- [Regras de negócio aprovadas pelo grupo.]
- **Responsável:** [nome]. **Revisor:** [nome]. **PR interno:** [link].

### [Funcionalidade 4 — issue]

- [Regras de negócio aprovadas pelo grupo.]
- **Responsável:** [nome]. **Revisor:** [nome]. **PR interno:** [link].

### [Funcionalidade 5 — issue]

- [Regras de negócio aprovadas pelo grupo.]
- **Responsável:** [nome]. **Revisor:** [nome]. **PR interno:** [link].

## Política de colaboração

- **Padrão de commits:** [Conventional Commits com `test:`, `docs:` e `fix:`].
- **Branches:** [`feat/...` → `sprint-1`].
- **Revisão:** [definir quantas aprovações são necessárias, quem revisa e como comentários são resolvidos antes do merge].
- **Integração da sprint:** [responsável por conferir os cenários, criar a tag de release e abrir o PR para o repositório principal].

## Uso de IA

| Ferramenta | Parte do trabalho em que foi usada | Estratégia de uso | Como o grupo conferiu e compreendeu o resultado |
| --- | --- | --- | --- |
| [ChatGPT] | [Wiki] | [Esqueleto do wiki] | [Revisão humana realizada] |
