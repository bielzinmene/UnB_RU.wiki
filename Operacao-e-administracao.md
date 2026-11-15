# Operação e administração

[Início](Home) · [Sprint 2](Sprint-2)

## Funcionário e ponto de acesso — #4 e #5

**Implementação: Gabriel (login) e Erica (operação).** O funcionário entra com SIAPE ou usuário SIGAA e senha. As áreas de operação exigem sessão e papel apropriados. Pontos inativos não liberam entrada.

## Entrada e histórico local — #6 e #7

**Implementação: Erica.** A catraca consulta matrícula, turno e saldo antes de liberar e cobrar a refeição. Saldo insuficiente ou dados inválidos impedem a entrada sem desconto. O operador consulta o histórico da catraca em operação.

## Restaurantes e relatório global — #8 e #9

**Implementação: Danilo.** O administrador gerencia restaurantes e catracas e consulta os acessos com filtros. As operações administrativas não são abertas a estudantes.

## PDF da operação — #12

**Implementação: Erica.** O relatório pode ser exportado em PDF mediante autorização e com os filtros disponíveis. Período sem registros não gera relatório de acessos.

Veja os [cenários BDD](https://github.com/bielzinmene/UnB_RU/tree/sprint-2/features) e as [rotas no README](https://github.com/bielzinmene/UnB_RU/blob/sprint-2/README.md).
