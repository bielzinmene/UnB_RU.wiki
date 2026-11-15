# FastPass

[Início](Home) · [Sprint 2](Sprint-2)

O FastPass organiza entradas por faixas de horário. A inscrição é gratuita. A refeição custa a mesma tarifa da entrada comum: **R$ 2,50 no uso normal**. Os cenários BDD também usam R$ 6,00 para verificar a cobrança com outro preço configurado.

## #17 Turnos e faixas

**Implementação: Danilo; Gabriel concluiu a tela e seus testes.** Implementei a modelagem, os serviços e os cenários BDD para criação de turnos por data e tipo de refeição, bem como o cadastro de faixas de horário internas. O sistema valida horários e bloqueia faixas sobrepostas, fora do intervalo do turno ou duplicadas, permitindo intervalos sem FastPass e restringindo a gestão ao administrador. [PR #7](https://github.com/bielzinmene/UnB_RU/pull/7).

## #14 Inscrição

**Implementação: Gabriel.** O estudante autenticado escolhe uma faixa existente. Só pode ter uma inscrição por dia e turno. Depois da confirmação do resultado, não pode alterar a inscrição. Inscrever-se não desconta saldo. [PR #6](https://github.com/bielzinmene/UnB_RU/pull/6).

## #15 Resultado e notificação

**Implementação: Gabriel.** O administrador marca manualmente os ganhadores e confirma o resultado. Contemplados e não contemplados recebem aviso uma hora antes do turno. Solid Queue guarda o agendamento; `bin/jobs` precisa estar ativo para entregar as notificações. [PR #8](https://github.com/bielzinmene/UnB_RU/pull/8).

## #16 Validação na catraca

**Implementação: Gabriel.** A catraca FastPass libera somente o contemplado na faixa escolhida, com saldo suficiente e sem entrada prévia no mesmo turno. Falhas não debitam saldo. Quem não ganhou pode usar a catraca comum pelas regras normais. [PR #9](https://github.com/bielzinmene/UnB_RU/pull/9).

A história **#13 não foi implementada**. Nesta etapa, o grupo escolheu registrar os resultados manualmente.

## Fluxo para testar

1. Um administrador cria o turno e as faixas em `/admin/turnos_fastpass`.
2. O estudante entra em `/estudante/fastpass/inscricoes` e escolhe uma faixa.
3. O administrador registra os ganhadores e confirma o resultado.
4. Com `bin/jobs` ativo, a notificação é entregue no horário agendado.
5. O terminal em `/operacao/terminal` valida a entrada na catraca FastPass.

Os [cenários BDD](https://github.com/bielzinmene/UnB_RU/tree/sprint-2/features) cobrem caminhos aceitos e recusados.
