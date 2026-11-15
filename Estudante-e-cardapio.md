# Estudante e cardápio

[Início](Home) · [Sprint 2](Sprint-2)

## Cadastro e acesso — #1

**Implementação: Gabriel.** O estudante cria uma conta com nome, matrícula e senha confirmada. A matrícula deve ser válida e única. O cadastro inicia uma sessão; em outra visita, o estudante pode entrar por `/estudante/login` e sair da conta. O grupo ainda deve rever a decisão de iniciar a sessão automaticamente após o cadastro.

## Saldo, recarga e histórico — #2, #3 e #11

**Implementação: Fernanda.** O estudante autenticado consulta saldo, recarrega por PIX ou cartão, acompanha recargas e refeições no extrato e exporta seus próprios registros em PDF. Valores, dados de pagamento e limite de saldo são validados. Uma conta não pode consultar dados de outra.

Veja as [regras completas do saldo do estudante](Saldo-do-estudante), incluindo grupos de pagamento, simulação de recarga, vencimento do PIX e integração com a catraca.

## Cardápio — #10

**Implementação: Gabriel.** `/cardapio` mostra as refeições do dia inteiro, mesmo fora do horário de uma refeição. Se não houver cardápio cadastrado para o dia, a aplicação usa a programação semanal. O seed cria cardápios para os próximos 30 dias a partir de `cardapio.json`; depois, a programação semanal continua disponível.

Veja os [cenários BDD](https://github.com/bielzinmene/UnB_RU/tree/sprint-2/features) e as [rotas no README](https://github.com/bielzinmene/UnB_RU/blob/sprint-2/README.md).
