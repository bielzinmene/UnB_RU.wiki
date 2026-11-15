# Sprint 2 — Saldo do estudante

[Início](Home) · [Sprint 2](Sprint-2) · [Estudante e cardápio](Estudante-e-cardapio)

**Responsável pela implementação: Fernanda Marques Pereira.** Esta página documenta as histórias #2 (recarga), #3 (extrato e histórico) e #11 (PDF do estudante).

## O que foi feito

- Área do estudante com saldo e acesso aos serviços.
- Recarga por PIX e cartão em modo de demonstração.
- Extrato de recargas e histórico de refeições.
- Exportação dos registros em PDF.

É preciso entrar como estudante para acessar essas páginas. Cada pessoa vê apenas seus próprios dados.

## Grupos de pagamento

- **Grupo 1:** isento.
- **Grupo 2:** estudante pagante.
- **Grupo 3:** visitante.

O grupo 1 consta dos cenários BDD; os grupos 2 e 3 foram definidos durante a implementação. Novas contas começam no grupo 2. Ainda falta definir como será atribuída a classificação oficial. Cadastro e acesso de visitantes não fazem parte desta entrega.

## Recargas

O valor deve ser positivo e o saldo final não pode ultrapassar **R$ 500,00**. PIX pendentes entram nessa verificação, mas só aumentam o saldo após a confirmação. Estudantes isentos não podem fazer recargas.

No cartão, o sistema valida número, CPF, nome, validade e CVV. Esses dados não são salvos no banco e os parâmetros do cartão são ocultados nos logs.

### Simulação dos pagamentos

Não há cobrança real nem integração bancária. O PIX gera um código fictício e o pagamento é confirmado pelo botão de simulação. No cartão, dados válidos recebem aprovação simulada, sem consulta de limite ou titularidade. A simulação só funciona em desenvolvimento e teste.

### Vencimento do PIX

O PIX vence em **dez minutos**. Depois disso, a confirmação é recusada sem adicionar crédito. Confirmar a mesma recarga duas vezes não duplica o saldo. `CancelarPixExpiradosJob` agenda o cancelamento e chama o serviço `CancelarPixExpirados`. Abrir uma recarga ou solicitar outra também verifica vencimentos.

**Estado da integração:** a versão atual usa Solid Queue persistente em desenvolvimento e produção. Os agendamentos sobrevivem ao reinício do Rails, desde que o banco da fila seja preservado. Para executar os trabalhos agendados, mantenha `bin/jobs` ativo em outro terminal.

## Extrato, histórico e PDF

O extrato mostra recargas confirmadas; o histórico mostra refeições consumidas. As listas vão do registro mais recente para o mais antigo. O PDF usa os mesmos dados, com nome e matrícula do estudante. Ele pode conter só recargas ou só refeições. Sem nenhum registro, o sistema informa isso e não gera arquivo. A exportação exige login e só usa os dados do estudante autenticado.

A fonte usada no PDF e sua licença estão em `app/assets/fonts`.

## Integração com a catraca

A operação da catraca chama `RegistrarConsumo` para registrar a refeição e descontar o saldo:

```ruby
RegistrarConsumo.executar(
  usuario: estudante,
  restaurante: "RU Central",
  valor: "2.50",
  referencia: "acesso-123",
  ocorrido_em: Time.current
)
```

Registro e desconto ocorrem na mesma transação. Não deve haver outro desconto fora desse serviço. A referência identifica a passagem; repetir a operação com a mesma referência evita outra cobrança. Para isentos, o valor deve ser `"0.00"`. Depois do registro, a refeição aparece no histórico e no PDF. Regras de entrada, turno e FastPass são verificadas pela operação da catraca.

O modelo `Refeicao` guarda o cardápio. `Consumo` guarda as refeições realizadas pelos estudantes.

## Como rodar

```bash
bundle install
bin/rails db:prepare
bin/rails db:seed
bin/rails server
```

Abra `http://localhost:3000`. As páginas principais são `/estudante`, `/recargas/new`, `/extrato` e `/extrato.pdf`. Em outro terminal, use `bin/jobs` para os agendamentos do PIX e as notificações FastPass.

## Testes

```bash
RAILS_ENV=test bin/rails db:prepare
bundle exec rspec
bundle exec cucumber features/recarga_de_saldo.feature features/extrato-e-historico.feature features/exportacao_pdf_historico_estudante.feature --publish-quiet
```

São **30 casos BDD**, contando exemplos das tabelas: 20 de recarga, 3 de extrato e histórico e 7 de PDF. Os testes usam um banco separado do desenvolvimento.

## Uso de IA

Fernanda utilizou ChatGPT/Codex para esclarecer dúvidas sobre os BDDs e auxiliar na escrita e revisão do código, dos testes e desta documentação. O desenvolvimento foi feito por etapas no VS Code, acompanhando as explicações e verificando os resultados no console, no navegador, no RSpec e no Cucumber.
