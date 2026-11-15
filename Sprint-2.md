# Grupo 6 — Sprint 2

[Início](Home) · [Estudante e cardápio](Estudante-e-cardapio) · [Operação e administração](Operacao-e-administracao) · [FastPass](FastPass) · [Execução e testes](Execucao-e-testes)

**Equipe:** Gabriel Menezes de Araújo (241020803), Erica Tawany Neres dos Anjos (241020788), Danilo Alves Ribeiro (242003754), Ian Pereira Silva (241024286) e Fernanda Marques Pereira (222024560). **Scrum Master:** Erica. **Product Owner:** Gabriel.

## Funcionalidades e responsáveis

| História | Funcionalidade | Implementação principal | Regra central |
| --- | --- | --- | --- |
| [#1](https://github.com/neatzzy/UnB_RU/issues/1) | Cadastro | Gabriel | Matrícula única, senha válida e login do estudante. |
| [#2](https://github.com/neatzzy/UnB_RU/issues/2) | Recarga | Fernanda | PIX e cartão, com validação de valor e limite de saldo. |
| [#3](https://github.com/neatzzy/UnB_RU/issues/3) | Extrato | Fernanda | Cada estudante vê seus próprios registros. |
| [#4](https://github.com/neatzzy/UnB_RU/issues/4) | Login do funcionário | Gabriel | SIAPE ou usuário SIGAA e senha; acesso por papel. |
| [#5](https://github.com/neatzzy/UnB_RU/issues/5) | Ponto de acesso | Erica | Configuração e ativação de pontos autorizados. |
| [#6](https://github.com/neatzzy/UnB_RU/issues/6) | Entrada comum | Erica | Cadastro, saldo e turno antes de liberar e cobrar. |
| [#7](https://github.com/neatzzy/UnB_RU/issues/7) | Histórico local | Erica | Registros da catraca em operação. |
| [#8](https://github.com/neatzzy/UnB_RU/issues/8) | Restaurantes e catracas | Danilo | Gestão restrita à administração. |
| [#9](https://github.com/neatzzy/UnB_RU/issues/9) | Relatório global | Danilo | Consulta e filtros dos acessos. |
| [#10](https://github.com/neatzzy/UnB_RU/issues/10) | Cardápio | Gabriel | Refeições do dia, independentemente do horário. |
| [#11](https://github.com/neatzzy/UnB_RU/issues/11) | PDF do estudante | Fernanda | Apenas dados da conta autenticada. |
| [#12](https://github.com/neatzzy/UnB_RU/issues/12) | PDF da operação | Erica | Exportação restrita à administração. |
| [#14](https://github.com/neatzzy/UnB_RU/issues/14) | Inscrição FastPass | Gabriel | Uma inscrição gratuita por dia e turno. |
| [#15](https://github.com/neatzzy/UnB_RU/issues/15) | Resultado e notificação | Gabriel | Administrador marca ganhadores; aviso uma hora antes. |
| [#16](https://github.com/neatzzy/UnB_RU/issues/16) | Entrada FastPass | Gabriel | Ganhador entra na faixa escolhida com saldo. |
| [#17](https://github.com/neatzzy/UnB_RU/issues/17) | Turnos e faixas | Danilo; Gabriel concluiu a tela | Faixas dentro do turno e sem sobreposição. |

A tabela indica a implementação principal observada nos commits; os cenários BDD e as revisões podem ter outros autores. A história **#13 ficou fora do escopo**. O resultado da #15 é marcado manualmente pelo administrador, sem algoritmo de sorteio. As regras detalhadas estão nas páginas de cada área e nos [cenários Cucumber](https://github.com/bielzinmene/UnB_RU/tree/sprint-2/features).

## Processo e entrega

- Branches `feat/...`, `fix/...` e `docs/...`; commits `feat:`, `fix:`, `test:`, `docs:` e `ci:`.
- PRs para [`sprint-2`](https://github.com/bielzinmene/UnB_RU/tree/sprint-2), revisados por outro integrante. Os PRs [#6](https://github.com/bielzinmene/UnB_RU/pull/6), [#7](https://github.com/bielzinmene/UnB_RU/pull/7), [#8](https://github.com/bielzinmene/UnB_RU/pull/8), [#9](https://github.com/bielzinmene/UnB_RU/pull/9) e [#10](https://github.com/bielzinmene/UnB_RU/pull/10) registram o FastPass e o README.
- [Kanban](https://github.com/users/bielzinmene/projects/1/views/1): Backlog, Doing, Done e Accepted.
- Após revisão final, o grupo deve criar a release a partir de `sprint-2` e abrir o PR para `main` no [repositório principal](https://github.com/neatzzy/UnB_RU).

**Pontos e velocity:** as fontes consultadas não registram estimativas consensuais. O grupo precisa atribuir os pontos e calcular a velocity antes da entrega.

## Uso de IA

Gabriel usou ChatGPT/Codex para apoiar implementação, testes e documentação de identidade, portal, cardápio e FastPass. As regras do FastPass foram discutidas com ele; o código foi conferido com Cucumber, RSpec, RuboCop, Brakeman e CI. Os demais integrantes devem registrar aqui seus usos e formas de verificação, caso tenham usado IA.
