# Operação e administração

[Início](Home) · [Sprint 2](Sprint-2)

## Funcionário e ponto de acesso — #4 e #5

**Implementação: Gabriel (login) e Erica (operação).** O funcionário entra com SIAPE ou usuário SIGAA e senha. As áreas de operação exigem sessão e papel apropriados. Pontos inativos não liberam entrada. Foi desenvolvida a configuração e o início da operação das catracas, permissão de selecionar apenas pontos de acesso ativos, restrição a configuração aos usuários adminstradores.

## Entrada e histórico local — #6 e #7

**Implementação: Erica.** 
• Registrei todas as tentativas realizadas na catraca.
• O histórico mostra matrícula, horário, refeição e valor.
• Também informa se o acesso foi liberado ou bloqueado.
• A consulta fica limitada à catraca atualmente selecionada.
• Implementei a leitura da matrícula do estudante.
• O sistema verifica cadastro, saldo e situação da catraca.
• Quando autorizado, desconta R$ 2,50 automaticamente.
• Entradas inválidas são bloqueadas sem realizar cobrança.

## Restaurantes e relatório global — #8 e #9

**Implementação: Danilo.** O administrador gerencia restaurantes e catracas e consulta os acessos com filtros. As operações administrativas não são abertas a estudantes. Implementei o cadastro e a associação de restaurantes e pontos de acesso (catracas), exigindo que todo restaurante tenha ao menos uma catraca vinculada e impedindo IDs duplicados ou fora da faixa permitida. Desenvolvi a consulta global de acessos e bloqueios, com filtros combináveis pelo nome do restaurante e da catraca e agrupamento por restaurante ou por catraca. Todas as rotas e ações administrativas são restritas a usuários com perfil de administrador, bloqueando estudantes e operadores comuns.

## PDF da operação — #12

**Implementação: Erica.**
• Implementei a exportação do relatório operacional em PDF.
• O documento apresenta acessos, bloqueios e arrecadação.
• Os registros podem ser filtrados por data, turno e campus.
• A geração é restrita ao administrador e exige registros no período.

Veja os [cenários BDD](https://github.com/bielzinmene/UnB_RU/tree/sprint-2/features) e as [rotas no README](https://github.com/bielzinmene/UnB_RU/blob/sprint-2/README.md).
