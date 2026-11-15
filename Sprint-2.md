# Grupo 6 — Sprint 2

[Início](Home) · [Estudante e cardápio](Estudante-e-cardapio) · [Operação e administração](Operacao-e-administracao) · [FastPass](FastPass) · [Execução e testes](Execucao-e-testes)

**Equipe:** Gabriel Menezes de Araújo (241020803), Erica Tawany Neres dos Anjos (241020788), Danilo Alves Ribeiro (242003754), Ian Pereira Silva (241024286) e Fernanda Marques Pereira (222024560). **Scrum Master:** Erica. **Product Owner:** Gabriel.

## Funcionalidades, responsáveis e pontos

| História | Funcionalidade | Implementação principal | Pontos | Regra central |
| --- | --- | --- | ---: | --- |
| [#1](https://github.com/neatzzy/UnB_RU/issues/1) | Cadastro | Gabriel | 3 | Matrícula única, senha válida e login do estudante. |
| [#2](https://github.com/neatzzy/UnB_RU/issues/2) | Recarga | Fernanda | 5 | PIX e cartão, com validação de valor e limite de saldo. |
| [#3](https://github.com/neatzzy/UnB_RU/issues/3) | Extrato | Fernanda | 3 | Cada estudante vê seus próprios registros. |
| [#4](https://github.com/neatzzy/UnB_RU/issues/4) | Login do funcionário | Gabriel | 3 | SIAPE ou usuário SIGAA e senha; acesso por papel. |
| [#5](https://github.com/neatzzy/UnB_RU/issues/5) | Ponto de acesso | Erica | 5 | Configuração e ativação de pontos autorizados. |
| [#6](https://github.com/neatzzy/UnB_RU/issues/6) | Entrada comum | Erica | 8 | Cadastro, saldo e turno antes de liberar e cobrar. |
| [#7](https://github.com/neatzzy/UnB_RU/issues/7) | Histórico local | Erica | 3 | Registros da catraca em operação. |
| [#8](https://github.com/neatzzy/UnB_RU/issues/8) | Restaurantes e catracas | Danilo | 5 | Gestão restrita à administração. |
| [#9](https://github.com/neatzzy/UnB_RU/issues/9) | Relatório global | Danilo | 5 | Consulta e filtros dos acessos. |
| [#10](https://github.com/neatzzy/UnB_RU/issues/10) | Cardápio | Gabriel | 3 | Refeições do dia, independentemente do horário. |
| [#11](https://github.com/neatzzy/UnB_RU/issues/11) | PDF do estudante | Fernanda | 3 | Apenas dados da conta autenticada. |
| [#12](https://github.com/neatzzy/UnB_RU/issues/12) | PDF da operação | Erica | 3 | Exportação restrita à administração. |
| [#14](https://github.com/neatzzy/UnB_RU/issues/14) | Inscrição FastPass | Gabriel | 5 | Uma inscrição gratuita por dia e turno. |
| [#15](https://github.com/neatzzy/UnB_RU/issues/15) | Resultado e notificação | Gabriel | 8 | Administrador marca ganhadores; aviso uma hora antes. |
| [#16](https://github.com/neatzzy/UnB_RU/issues/16) | Entrada FastPass | Gabriel | 8 | Ganhador entra na faixa escolhida com saldo. |
| [#17](https://github.com/neatzzy/UnB_RU/issues/17) | Turnos e faixas | Danilo; Gabriel concluiu a tela | 5 | Faixas dentro do turno e sem sobreposição. |

A tabela indica a implementação principal observada nos commits; os cenários BDD e as revisões podem ter outros autores. A história **#13 ficou fora do escopo**. O resultado da #15 é marcado manualmente pelo administrador, sem algoritmo de sorteio. As regras detalhadas estão nas páginas de cada área e nos [cenários Cucumber](https://github.com/bielzinmene/UnB_RU/tree/sprint-2/features).

## Processo e entrega

- Branches `feat/...`, `fix/...` e `docs/...`; commits `feat:`, `fix:`, `test:`, `docs:` e `ci:`.
- PRs para [`sprint-2`](https://github.com/bielzinmene/UnB_RU/tree/sprint-2), revisados por outro integrante. Os PRs [#6](https://github.com/bielzinmene/UnB_RU/pull/6), [#7](https://github.com/bielzinmene/UnB_RU/pull/7), [#8](https://github.com/bielzinmene/UnB_RU/pull/8), [#9](https://github.com/bielzinmene/UnB_RU/pull/9) e [#10](https://github.com/bielzinmene/UnB_RU/pull/10) registram o FastPass e o README.
- [Kanban](https://github.com/users/bielzinmene/projects/1/views/1): Backlog, Doing, Done e Accepted.
- Após revisão final, o grupo deve criar a release a partir de `sprint-2` e abrir o PR para `main` no [repositório principal](https://github.com/neatzzy/UnB_RU).

**Pontos e velocity:** estimativa em escala Fibonacci (3, 5 e 8), feita após a implementação pela complexidade relativa das regras, integrações e testes. Total das 16 histórias implementadas na `sprint-2`: **75 pontos**. Assim, a velocity técnica estimada da Sprint 2 é **75 pontos**.

## Uso de IA

Gabriel usou ChatGPT/Codex para apoiar implementação, testes e documentação de identidade, portal, cardápio e FastPass. Também para organizar a WIKI. As regras do FastPass foram discutidas com IA; o código foi conferido com Cucumber, RSpec, RuboCop, Brakeman e CI.

Fernanda usou ChatGPT/Codex para esclarecer dúvidas sobre os BDDs e auxiliar na escrita e revisão do código, dos testes e da [documentação do saldo do estudante](Saldo-do-estudante). Desenvolveu por etapas no VS Code, acompanhou as explicações e conferiu os resultados no console, no navegador, no RSpec e no Cucumber.

Danilo usou Gemini para apoiar a implementação, integração, testes e ajustes de interface do módulo de administração (gestão de restaurantes e catracas, configuração de turnos e faixas do FastPass e relatório global de acessos). Também para depurar cenários BDD e resolver conflitos de integração entre branches e rotas. Todo o código foi validado no navegador e conferido com Cucumber, RSpec, RuboCop e CI.

Érica utilizou o ChatGPT/Codex para o auxílio para a implementação, testes na interface do módulo das operações (ponto de acesso, validação de entrada e relatório da operação. Ademais, utilizou para resolver erros que o Ruby estava tendo na máquina local dela.

Os demais integrantes devem registrar aqui seus usos e formas de verificação, caso tenham usado IA.
