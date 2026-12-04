# Grupo 6 — Sprint 3

[Início](Home) · [Sprint 2](Sprint-2) · [Execução e testes](Execucao-e-testes)

Esta página reúne a refatoração e a documentação da Sprint 3, por frente de trabalho. As cinco frentes foram integradas em `integrate/sprint-3`; as métricas da versão integrada estão em [Versão integrada](#versão-integrada) e em [Cobertura de testes](#cobertura-de-testes).

## Revisão dos BDDs pedida pela professora

> **Na apresentação da Sprint 3, a professora pediu explicitamente que o grupo revisasse os BDDs para melhorar os caminhos felizes e tristes.** O enunciado escrito diz que as features já definidas não devem ser alteradas; as alterações nas features foram feitas **por causa dessa orientação dada pela professora na apresentação**, que é posterior ao enunciado.

As revisões mantiveram as histórias e as regras de cada funcionalidade. Elas deixaram os cenários mais claros, separaram caminhos felizes e tristes (com as tags `@feliz` e `@triste` onde foram revisados) e fizeram os passos verificarem o sistema pela tela. Cada frente explica abaixo o que mudou e por quê. Antes e depois das revisões, toda a suíte do Cucumber continuou passando.

## Frentes de trabalho e responsáveis

Na divisão do projeto, “Pessoa 1” a “Pessoa 5” identificam **frentes de funcionalidades**, não necessariamente cinco integrantes diferentes.

| Frente | Funcionalidades implementadas | Integrante responsável |
| --- | --- | --- |
| Pessoa 1 — Identidade e portal | Cadastro e login do estudante, autenticação do funcionário, permissões, portal e cardápio do dia. | Gabriel Menezes de Araújo |
| Pessoa 2 — Saldo do estudante | Recarga, extrato, histórico de refeições e PDF do estudante. | Fernanda Marques Pereira |
| Pessoa 3 — Operação da catraca | Pontos de acesso, validação da entrada, histórico local e PDF da operação. | Erica Tawany Neres dos Anjos |
| Pessoa 4 — Administração | Restaurantes e catracas, turnos e faixas do FastPass e relatório global de acessos. | Danilo Alves Ribeiro |
| Pessoa 5 — FastPass do estudante | Inscrição única, resultado e notificação, e regras da entrada FastPass. | Ian Pereira Silva|

## Pessoa 1 — Gabriel: identidade e portal

### Escopo e fluxo

Esta parte cobre cadastro e autenticação do estudante, autenticação do funcionário, permissões, portal público e cardápio do dia. A rota recebe a requisição e escolhe o controlador. O controlador valida os parâmetros e usa `User`, `Refeicao` ou `CardapioSemanal`; depois responde com uma página ou redirecionamento. A sessão guarda apenas o `user_id`, e `ApplicationController#usuario_atual` recupera a conta para verificar o acesso. `GerenciaSessao` reúne as operações compartilhadas de entrada e saída. A senha é conferida por `has_secure_password` usando `password_digest`; não é guardada em texto puro.

No cardápio, as refeições cadastradas para hoje no banco têm prioridade. Tipos ausentes são completados pelo JSON semanal, sem gravar esse JSON no banco. Se a consulta ao banco falhar, a página usa o JSON e mostra um aviso. Se nenhuma das duas fontes estiver disponível, informa que não há cardápio.

Os arquivos centrais são `app/models/user.rb`, `app/models/refeicao.rb`, `app/services/cardapio_semanal.rb`, `app/controllers/application_controller.rb`, `app/controllers/concerns/gerencia_sessao.rb`, `app/controllers/cadastros_controller.rb`, `app/controllers/sessoes_estudantes_controller.rb`, `app/controllers/sessoes_controller.rb`, `app/controllers/funcionarios_controller.rb`, `app/controllers/area_estudante_controller.rb`, `app/controllers/portal_controller.rb` e `app/controllers/cardapios_controller.rb`. O [PR #12](https://github.com/bielzinmene/UnB_RU/pull/12/files) mostra as mudanças e os testes correspondentes.

### O que foi refatorado

| Ponto | Antes | Depois |
| --- | --- | --- |
| Sessão | Controladores repetiam abertura, encerramento e erro de login | `GerenciaSessao` reúne essas operações; os destinos de cada fluxo foram preservados. |
| Matrícula | Formato, semestre e ano eram verificados em um método maior | As regras foram separadas em métodos menores, mantendo a ordem das mensagens. |
| Senha do estudante | Regras de força estavam concentradas em um método | As regras ficaram em uma tabela avaliada por um método dedicado. |
| Cardápio semanal | Leitura do JSON e montagem das refeições estavam misturadas | Leitura e construção de cada `Refeicao` foram separadas. |
| Documentação | Métodos sem descrição de entrada, retorno ou efeitos | Comentários RDoc explicam esses pontos nos arquivos desta parte. |

Duas mudanças de comportamento foram tratadas separadamente da refatoração: a mensagem de falha no login institucional passou a ser genérica para não afirmar que a conta inexiste quando a senha está errada; e uma falha na consulta ao banco do cardápio agora permite usar o JSON semanal com aviso. Ambas têm testes.

### Revisão dos BDDs

Na apresentação, a professora pediu a revisão dos BDDs para melhorar os caminhos felizes e tristes. O enunciado escrito da Sprint 3 dizia para preservar as features já definidas; essa orientação posterior foi a razão de atualizar os arquivos originais. Os cenários complementares de cadastro, funcionário e cardápio foram reunidos neles, junto com os respectivos passos, para facilitar a leitura e evitar arquivos paralelos com a mesma história. `autenticacao_estudante.feature` e `portal_publico.feature` especificam fluxos adicionais desta parte.

| Feature | Caminho feliz ou comportamento esperado | Caminho triste ou proteção |
| --- | --- | --- |
| `cadastro_estudante.feature` | Criar conta válida e entrar automaticamente após o cadastro. | Recusar dados vazios, matrícula ou senha inválida, confirmação diferente, matrícula repetida e tentativa de criar perfil de administrador pelo cadastro público. |
| `autenticacao_estudante.feature` | Entrar com matrícula e senha válidas; encerrar a sessão. | Recusar credenciais e campos vazios; impedir acesso à área do estudante após sair e à área do funcionário com sessão estudantil. |
| `autenticacao_funcionario.feature` | Entrar por SIAPE ou SIGAA; administrador autenticado acessa a gestão. | Recusar senha e identificador inválidos, campos vazios, conta de estudante, identificador antigo ambíguo e acesso administrativo por funcionário comum. |
| `cardapio-refeicao-atual.feature` | Mostrar o cardápio do dia fora do horário da refeição, priorizar o banco e completar refeições com o JSON. | Usar JSON com aviso quando o banco falha; informar indisponibilidade quando banco e JSON não fornecem dados. |
| `portal_publico.feature` | Abrir portal e cardápio sem login. | Exigir autenticação para entrar na área do estudante. |

Os cenários verificam o resultado visível ou a restrição de acesso, e os passos estão em `features/step_definitions`. A revisão conservou **160 cenários** no projeto depois da consolidação.

### Medidas antes e depois

Medições locais feitas sobre os arquivos da Pessoa 1, comparando a base anterior com a branch do [PR #12](https://github.com/bielzinmene/UnB_RU/pull/12):

| Medida | Antes | Depois |
| --- | ---: | ---: |
| Maior ABC dos métodos analisados (RuboCop) | 26,19 | 15,81 |
| Pontuação RubyCritic dos 12 arquivos desta parte | 92,77 | 94,65 |
| RSpec completo | 110 exemplos, 0 falhas | 116 exemplos, 0 falhas |
| Cobertura de linhas de `CardapiosController` | 72,73% | 100% |
| Cobertura de linhas de `SessoesController` | 84,21% | 100% |
| Cobertura de linhas de `User` | 89,47% | 100% |

O maior ABC após a refatoração ficou abaixo de 20. A cobertura medida pelo SimpleCov em cada controller e model desta parte ficou acima de 90%:

| Arquivo | Linhas cobertas |
| --- | ---: |
| `ApplicationController` | 100% |
| `AreaEstudanteController` | 100% |
| `CadastrosController` | 91,67% |
| `CardapiosController` | 100% |
| `FuncionariosController` | 100% |
| `PortalController` | 100% |
| `SessoesController` | 100% |
| `SessoesEstudantesController` | 100% |
| `User` | 100% |
| `Refeicao` | 93,33% |

O concern `GerenciaSessao` e o serviço `CardapioSemanal` tiveram 100% de cobertura de linhas. A medição de todas as frentes aparece na seção [Cobertura de testes](#cobertura-de-testes).

### Verificação e documentação

```bash
bundle exec rspec
bundle exec cucumber --publish-quiet
bin/bundler-audit
```

Na branch do PR, passaram **116 exemplos RSpec** e **160 cenários / 1094 passos Cucumber**. Os 12 arquivos foram analisados com RubyCritic e RuboCop; o RDoc foi gerado para conferir a documentação dos métodos. O CI do [PR #12](https://github.com/bielzinmene/UnB_RU/actions/runs/46715195435) passou em auditoria de segurança, lint e testes. Para corrigir a auditoria, `Gemfile.lock` recebeu Puma 8.1.4, websocket-driver 0.9.1 e sua dependência websocket-extensions 0.3.0 em um commit separado.

A recuperação do cardápio cobre falha na consulta feita por esse fluxo. Uma indisponibilidade total do banco pode atingir também sessões e outras páginas, fora do escopo desta mudança. O login automático logo após o cadastro continua sendo a decisão atual do produto.

### Uso de IA

Gabriel usou ChatGPT/Codex para discutir os novos cenários, apoiar a refatoração, revisar testes, analisar métricas e preparar esta documentação. Conferiu os resultados no código, no RSpec, no Cucumber, no RubyCritic, no RuboCop e no CI; as decisões sobre os fluxos foram discutidas antes da implementação.

## Pessoa 2 — Fernanda: saldo do estudante

### Escopo e fluxo

Esta parte cobre recarga por PIX e cartão, extrato de recargas, histórico de refeições e exportação do PDF do estudante.

`RecargasController` recebe os dados do formulário e chama `SolicitarRecarga`. O serviço confere o valor, a forma de pagamento, os dados do cartão, o perfil do estudante e o limite de saldo. A criação da recarga e a alteração do saldo ficam dentro de `usuario.with_lock`, na mesma transação.

No PIX, a recarga começa pendente, com código de demonstração e prazo de dez minutos. `Recarga` agenda `CancelarPixExpiradosJob`, que chama o serviço de cancelamento. `ConfirmarRecargaPix` também verifica o vencimento antes de creditar o saldo e impede que uma confirmação repetida adicione créditos novamente. No cartão, a aprovação é simulada. `DadosDoCartao` valida número, CPF, nome, validade e CVV em um objeto temporário, sem gravar esses dados no banco. Não há cobrança real nem consulta ao limite bancário.

`ExtratoDoEstudante` consulta as recargas confirmadas e os consumos do estudante, dos mais recentes aos mais antigos. Os consumos são registrados pelo fluxo da catraca usando `RegistrarConsumo`; ao abrir novamente o extrato, esses registros são consultados. `ExtratosController` apresenta os dados em HTML ou chama `GerarPdfDoExtrato`, que usa a fonte compartilhada `FontePdf`.

Os arquivos centrais são `app/controllers/recargas_controller.rb`, `app/controllers/extratos_controller.rb`, `app/models/dados_do_cartao.rb`, `app/models/recarga.rb`, `app/services/solicitar_recarga.rb`, `app/services/confirmar_recarga_pix.rb`, `app/services/extrato_do_estudante.rb`, `app/services/gerar_pdf_do_extrato.rb`, `app/services/valor_da_recarga.rb`, `app/services/cancelar_pix_expirados.rb` e `app/jobs/cancelar_pix_expirados_job.rb`. O [PR #15](https://github.com/bielzinmene/UnB_RU/pull/15/files), com destino a `integrate/sprint-3`, reúne as alterações e as evidências.

### O que foi refatorado

| Ponto | Antes | Depois |
| --- | --- | --- |
| Solicitação de recarga | `SolicitarRecarga.executar` reunia validações, limite, criação do PIX e crédito do cartão. | Separação das validações, da preparação dos atributos e da criação da recarga. |
| Confirmação do PIX | Um método verificava o pagamento, o vencimento e o saldo, além de confirmar ou cancelar. | Separação em processamento, validações, cancelamento e confirmação. |
| Validação do cartão | Os métodos de número e CPF misturavam formato, cálculo e mensagem de erro. | Extração dos métodos de formato, cálculo de Luhn e dígitos verificadores do CPF. |
| Controller de recargas | `create` selecionava os campos, chamava o serviço e escolhia a mensagem. | Extração de `parametros_recarga`, `parametros_cartao` e `mensagem_da_recarga`. |
| Controller do extrato | `show` verificava a matrícula, consultava os registros e enviava o PDF. | Extração de `outra_matricula?`, `recusar_outra_matricula` e `enviar_pdf`. |
| PDF do estudante | Um método montava todo o documento e repetia a estrutura das seções. | Separação de cabeçalho, identificação, seções, linhas e numeração. Um método comum escreve as seções de recargas e refeições. |
| Documentação | Métodos sem descrição de argumentos, retorno ou efeitos. | Comentários RDoc acrescentados aos métodos dos arquivos revisados. |

As regras foram mantidas: recarga positiva, saldo máximo de R$500, bloqueio de recarga para isentos, prazo do PIX e acesso somente aos dados do estudante autenticado. Chegar exatamente a R$500 é permitido; ultrapassar esse valor é recusado.

No PIX vencido, o cancelamento continua sendo salvo antes de lançar a recusa fora da transação, evitando desfazer o cancelamento. As alterações da operação da catraca em `RegistrarConsumo`, `Consumo` e `FontePdf` foram preservadas.

### Revisão dos BDDs

Na apresentação, a professora pediu a revisão dos caminhos felizes e tristes. Embora o enunciado original pedisse preservar as features, essa orientação posterior foi a razão dos ajustes.

Os cenários receberam as tags `@feliz` e `@triste`. Na recarga, foi retirada a afirmação de consulta ao limite bancário, “cadastro do cartão” passou a ser “solicitação de recarga” e o vencimento passou a descrever explicitamente o relógio chegando às 10:10. Também foram acrescentadas verificações de manutenção do saldo nas recusas e enquanto o PIX está pendente. Os passos foram ajustados, retirando a preparação duplicada do formulário do cartão.

Nos arquivos de extrato e PDF, foram acrescentadas somente as tags.

| Feature | Caminho feliz ou comportamento esperado | Caminho triste ou proteção |
| --- | --- | --- |
| `recarga_de_saldo.feature` | Confirmar PIX; aprovar cartão em demonstração; aceitar saldo final exatamente em R$500. | Recusar valor inválido, cartão inválido ou incompleto, acesso sem autenticação e recarga de isento; cancelar PIX vencido. |
| `extrato-e-historico.feature` | Mostrar registros em ordem; informar ausência de movimentações. | Recusar consulta sem autenticação. |
| `exportacao_pdf_historico_estudante.feature` | Exportar os dados do estudante; gerar PDF com somente recargas ou somente refeições. | Recusar exportação sem registros, sem autenticação ou de dados de outro estudante. |

Passaram os **30 cenários desta parte**: 20 de recarga, 3 de extrato e 7 de PDF.

Foram acrescentados cinco testes HTTP em `spec/requests/recargas_fluxos_spec.rb`:

| Caminho feliz ou comportamento esperado | Caminho triste ou proteção |
| --- | --- |
| Abrir o formulário; consultar a própria recarga; confirmar PIX; aprovar cartão em demonstração. | Cancelar PIX vencido ao abrir as páginas; recusar confirmação vencida; impedir crédito duplicado ao confirmar novamente. |

### Medidas antes e depois

Medições locais sobre os arquivos da Pessoa 2, comparando o commit `a0e68fa`, base da branch, com os arquivos refatorados do [PR #15](https://github.com/bielzinmene/UnB_RU/pull/15).

O ABC foi calculado com a mesma ferramenta nas duas versões. A tabela mostra o maior ABC por método de cada arquivo, incluindo métodos privados e os métodos extraídos.

| Arquivo | ABC antes | ABC depois |
| --- | ---: | ---: |
| `AreaEstudanteController` | 4,47 | 4,47 |
| `RecargasController` | 22,05 | 14,59 |
| `ExtratosController` | 20,78 | 11,58 |
| `DadosDoCartao` | 29,27 | 11,87 |
| `Recarga` | 5,83 | 5,83 |
| `Consumo` | 6,40 | 6,40 |
| `SolicitarRecarga` | 49,86 | 13,49 |
| `ConfirmarRecargaPix` | 31,84 | 8,25 |
| `RegistrarConsumo` | 11,09 | 11,09 |
| `CancelarPixExpirados` | 5,00 | 5,00 |
| `ValorDaRecarga` | 15,94 | 15,94 |
| `ExtratoDoEstudante` | 7,62 | 7,62 |
| `GerarPdfDoExtrato` | 49,99 | 10,00 |
| `CancelarPixExpiradosJob` | 1,00 | 1,00 |

Os seis arquivos com métodos que atingiam ou ultrapassavam 20 foram refatorados. Todos os métodos medidos ficaram abaixo do limite. Os arquivos que já atendiam ao critério foram mantidos; alguns receberam somente documentação.

| Medida | Antes | Depois |
| --- | ---: | ---: |
| Arquivos com métodos de ABC ≥ 20 | 6 | 0 |
| Maior ABC do escopo | 49,99 | 15,94 |
| RSpec completo | 172 exemplos, 0 falhas | 177 exemplos, 0 falhas |
| Cobertura do `RecargasController`, antes e depois dos testes adicionais | 80,56% | 100% |

A cobertura de linhas por controller/model conferido ficou acima de 90%:

| Arquivo | Cobertura final |
| --- | ---: |
| `AreaEstudanteController` | 100% |
| `RecargasController` | 100% |
| `ExtratosController` | 100% |
| `DadosDoCartao` | 100% |
| `Recarga` | 100% |
| `Consumo` | 100% |
| `User`, compartilhado com outras partes | 100% |

Na execução completa local, a cobertura geral foi de **991/1038 linhas (95,47%)** e **233/282 ramos (82,62%)**. Esses valores correspondem à versão testada da branch da Pessoa 2, não a uma nova medição da integração final do grupo.

O SimpleCov passou a usar somente `cover`, removendo a chamada descontinuada e repetida de `track_files`. A pasta `jobs` foi incluída. Como a configuração e o código mudaram, o percentual geral anterior de 94,27% não foi usado como comparação direta de melhora.

### Verificação e documentação

```bash
bundle exec rspec
bundle exec cucumber --publish-quiet --format progress
bundle exec ruby script/medir_abc_saldo.rb
bundle exec ruby script/comparar_abc_saldo.rb
bundle exec rubocop
bin/rails zeitwerk:check
git diff --check
```

Na versão local enviada ao PR, passaram **177 exemplos RSpec** e **160 cenários / 1108 passos Cucumber**. O RuboCop analisou **142 arquivos sem apontamentos**, e o Zeitwerk passou. Esses resultados são locais; não representam confirmação de aprovação do CI ou de merge do PR.

O RubyCritic analisou os 14 arquivos do escopo, com nota **90,77**: 9 arquivos com A, 4 com B e 1 com C. A nota e a complexidade agregada do RubyCritic não são o ABC por método; o ABC foi medido separadamente com o calculador do RuboCop.

`DadosDoCartao` recebeu C, com nove apontamentos e nenhuma duplicação detectada:

| Apontamento | Análise |
| --- | --- |
| Cinco `Attribute` | Mantidos os campos que recebem os dados no objeto ActiveModel, sem persistência no banco. |
| Três `UtilityFunction` | Mantidos os cálculos como métodos privados junto das validações que os utilizam. |
| Um `TooManyStatements` | Mantido o cálculo de Luhn, com aproximadamente seis instruções, separado da validação do formato. |

As regras da ferramenta não foram desativadas. O maior ABC por método de `DadosDoCartao` ficou em **11,87**.

O RDoc foi gerado com `--all`, incluindo métodos privados: **14 arquivos, 82 métodos e 115 elementos documentáveis, nenhum sem documentação**. Os comentários descrevem o funcionamento, os argumentos, o retorno e os efeitos dos métodos, como alterações no banco, redirecionamentos e agendamento de tarefas.

As medições individuais estão em `docs/sprint-3-saldo-evidencias/abc-saldo.json` e `docs/sprint-3-saldo-evidencias/comparacao-abc-saldo.json`. O relatório completo desta parte está em [docs/sprint-3-saldo-estudante.md](https://github.com/bielzinmene/UnB_RU/blob/d8d8b9d/docs/sprint-3-saldo-estudante.md).

### Uso de IA

Fernanda usou ChatGPT/Codex como apoio na revisão dos cenários, refatoração, comentários, testes e interpretação das métricas. As alterações foram aplicadas por etapas e verificadas no ambiente local com RSpec, Cucumber, RubyCritic, RuboCop, SimpleCov e RDoc.

## Pessoa 3 — Erica: operação da catraca

### Escopo e fluxo

Esta parte cobre a configuração dos pontos de acesso, a validação da entrada no terminal, o histórico local da catraca e o relatório de operação em HTML e PDF. O administrador cadastra um ponto de acesso em `PontosAcessoController` e o funcionário inicia a operação por `OperacoesController#iniciar`, que guarda o ponto escolhido na sessão. O concern `PontoEmOperacao` recupera esse ponto antes de abrir o terminal ou o histórico; sem ponto selecionado, o funcionário volta para a área do funcionário com um alerta.

No terminal, `ValidacoesController#create` repassa a matrícula para `ValidarEntrada`. O serviço decide entre liberar e bloquear: confere se o ponto está ativo, se o estudante existe, se já entrou na mesma refeição e, na catraca FastPass, se tem inscrição sorteada dentro da faixa de horário. A decisão roda dentro de `estudante.with_lock`, que bloqueia o registro do estudante e abre uma transação. Ao liberar, grava o `Acesso` e chama `RegistrarConsumo`, que debita a refeição. Acesso e débito ficam na mesma transação: se o débito falhar, nada é gravado, e duas leituras simultâneas da mesma matrícula não debitam duas vezes. O relatório de operação usa `RelatorioOperacao` para filtrar os acessos por data, turno e campus, e `GerarPdfRelatorioOperacao` para gerar o PDF.

Os arquivos centrais são `app/services/validar_entrada.rb`, `app/services/registrar_consumo.rb`, `app/services/relatorio_operacao.rb`, `app/services/gerar_pdf_relatorio_operacao.rb`, `app/services/fonte_pdf.rb`, `app/controllers/concerns/ponto_em_operacao.rb`, `app/controllers/validacoes_controller.rb`, `app/controllers/operacoes_controller.rb`, `app/controllers/pontos_acesso_controller.rb`, `app/controllers/historicos_locais_controller.rb`, `app/controllers/relatorios_operacao_controller.rb`, `app/models/acesso.rb` e `app/models/ponto_acesso.rb`. O [PR #14](https://github.com/bielzinmene/UnB_RU/pull/14/files) mostra as mudanças e os testes correspondentes.

### O que foi refatorado

| Ponto | Antes | Depois |
| --- | --- | --- |
| Débito da refeição | `RegistrarConsumo.executar` validava valor, referência, perfil e isenção, tratava passagem repetida e debitava em um único método. | O serviço virou um objeto com etapas nomeadas: `converter_valor`, `validar_referencia!`, `validar_usuario!`, `consumo_repetido` e `debitar`. |
| Validação da entrada | `ValidarEntrada#executar` misturava busca do estudante, regras de bloqueio e débito, com `return` dentro da transação. | Separado em `decidir`, `valor_para`, `impedimento` e `liberar`; a transação devolve o resultado do bloco, sem saída antecipada. |
| Regra do FastPass | `impedimento_fastpass` buscava turno e inscrição e calculava a faixa no mesmo método. | Extraídos `turno_fastpass` e `dentro_da_faixa?`; saiu um `if turno` que não alterava o resultado. |
| Saldo e passagem repetida | Os serviços liam campos dos models por fora para decidir. | As regras foram para os models donos dos dados: `User#saldo_suficiente?`, `User#debitar!` e `Consumo#corresponde_a?`. |
| Ponto em operação | `ValidacoesController` e `HistoricosLocaisController` repetiam o mesmo `carregar_ponto`, mudando só o alerta. | Concern `PontoEmOperacao`, com a macro `exigir_ponto_em_operacao "<ação>"`. |
| Fonte dos PDFs | Os dois geradores de PDF configuravam a fonte DejaVu com código duplicado. | Módulo `FontePdf`, usado pelo relatório de operação e pelo extrato do estudante. |
| Relatório de operação | `RelatoriosOperacaoController#show` lia filtros, montava o relatório e enviava o PDF no mesmo método. | Extraídos `carregar_relatorio`, `filtros`, `enviar_pdf` e `data_param`. |
| Histórico local | `HistoricosLocaisController#show` verificava a catraca e montava os totais juntos. | Extraídos `outra_catraca?` e `negar_outra_catraca`. |
| Documentação | Métodos sem descrição de entrada, retorno ou efeitos. | Comentários RDoc explicam esses pontos em todos os métodos dos arquivos desta parte. |

Nenhuma mudança de comportamento foi feita nesta parte: mensagens, status HTTP, redirecionamentos e gravações no banco continuam iguais. Houve só uma correção nos testes. Um `travel_to` usado em um cenário do Cucumber continuava valendo nos cenários seguintes; agora `features/support/tempo.rb` faz `travel_back` depois de cada cenário.

Uma mudança encosta na frente da Pessoa 2: `GerarPdfDoExtrato` passou a usar o `FontePdf`, sem alteração no PDF gerado.

### BDDs da operação da catraca

As features desta parte não foram alteradas na refatoração: os cenários existentes já cobriam caminhos felizes e tristes, e passaram iguais antes e depois. Isso também serviu de verificação de que o comportamento foi preservado. Na integração, `validacao_de_entrada.feature` recebeu a revisão de textos e o esquema de saldo feitos na frente da Pessoa 5, sem mudar o comportamento verificado.

| Feature | Caminho feliz ou comportamento esperado | Caminho triste ou proteção |
| --- | --- | --- |
| `configuracao_ponto_acesso.feature` | Cadastrar ponto de acesso com dados válidos; desativar um ponto existente. | Recusar campo obrigatório vazio, campus inválido, identificador repetido, status diferente de ativo/inativo, restaurante inexistente, ponto fora de um RU da UnB e configuração sem administrador; impedir entrada por ponto inativo. |
| `validacao_de_entrada.feature` | Liberar a catraca com saldo suficiente ou exatamente igual ao preço da refeição. | Recusar saldo insuficiente e estudante não cadastrado. |
| `historico-local-catraca.feature` | Visualizar o histórico da catraca em operação. | Proibir o histórico de outra catraca; informar quando não há acessos. |
| `exportacao_pdf.feature` | Exportar o PDF do período filtrado ou de um único turno. | Recusar exportação sem sessão de administrador e sem operação no período. |

No RSpec, cada spec novo desta parte separa os exemplos em `happy path` e `sad path`:

| Spec | Caminho feliz | Caminho triste |
| --- | --- | --- |
| `spec/services/registrar_consumo_spec.rb` | Debita o saldo; devolve o mesmo consumo quando a referência se repete; aceita consumo zero de isento. | Valor inválido; referência vazia; usuário que não é estudante; isento cobrado; referência usada com outros dados; saldo insuficiente. |
| `spec/services/validar_entrada_bloqueios_spec.rb` | Matrícula digitada com espaços; nova entrada em outra refeição do dia. | Ponto inativo; matrícula inexistente; segunda entrada na mesma refeição; FastPass sem sorteio concluído. |
| `spec/requests/operacao_catraca_spec.rb` | Inicia a operação; abre o terminal; libera com saldo; abre o histórico. | Ponto inativo; sem login; matrícula inexistente (422); sem ponto selecionado; histórico de outra catraca. |
| `spec/requests/pontos_acesso_spec.rb` | Lista, cadastra, edita e atualiza pontos. | Identificador vazio; status inválido; funcionário comum sem permissão. |
| `spec/requests/relatorio_operacao_spec.rb` | Relatório em HTML; PDF com resumo e registros. | Período sem operação; data inválida; funcionário comum sem permissão. |
| `spec/requests/ponto_em_operacao_spec.rb` | Abre terminal e histórico com ponto selecionado. | Sem ponto selecionado; sem login de funcionário. |
| `spec/models/acesso_e_ponto_acesso_spec.rb` | Autoriza a entrada; filtra por data, turno e campus; monta o resumo do relatório. | Restaurante ou ponto inativo; campus desconhecido; dados de acesso inválidos; turno desconhecido; período vazio. |
| `spec/models/consumo_spec.rb` | Consumo corresponde aos mesmos dados. | Restaurante, valor ou estudante diferentes. |
| `spec/models/user_spec.rb` (bloco de saldo) | Saldo suficiente; débito persistido. | Saldo insuficiente; débito que deixaria o saldo negativo. |

### Medidas antes e depois

Medições locais feitas sobre os arquivos da Pessoa 3, comparando `integrate/sprint-3` antes da refatoração (commit `00ca848`) com a branch do [PR #14](https://github.com/bielzinmene/UnB_RU/pull/14):

| Medida | Antes | Depois |
| --- | ---: | ---: |
| Maior complexidade ciclomática (RuboCop) | 11 | 6 |
| Métodos com complexidade ciclomática ≥ 10 | 1 | 0 |
| Maior ABC dos métodos analisados (RuboCop) | 31,70 | 15,00 |
| Métodos com ABC ≥ 20 | 3 | 0 |
| Pontuação RubyCritic dos 11 arquivos já existentes desta parte | 89,85 | 91,33 |
| RSpec completo | 116 exemplos, 0 falhas | 172 exemplos, 0 falhas |
| Cucumber completo | 160 cenários, 1094 passos | 160 cenários, 1094 passos |

Métodos que estavam no limite ou acima dele:

| Método original | CC antes | CC depois | ABC antes | ABC depois |
| --- | ---: | ---: | ---: | ---: |
| `RegistrarConsumo.executar` | 11 | 4 | 31,70 | 11,09 |
| `ValidarEntrada#executar` | 8 | 5 | 27,50 | 8,31 |
| `ValidarEntrada#impedimento_fastpass` | 8 | 6 | 21,21 | 9,06 |
| `RelatoriosOperacaoController#show` | 4 | 3 | 18,63 | 10,05 |
| `HistoricosLocaisController#show` | 5 | 4 | 14,25 | 8,19 |
| `GerarPdfRelatorioOperacao.tabela` | 2 | 2 | 16,06 | 10,00 |

Quando um método foi dividido, a coluna "depois" mostra o maior valor entre os métodos resultantes. `RelatoriosOperacaoController#show` estava abaixo de 20, mas próximo do limite, e também foi refatorado.

A cobertura medida pelo SimpleCov em cada controller e model desta parte ficou acima de 90%:

| Arquivo | Antes | Depois |
| --- | ---: | ---: |
| `HistoricosLocaisController` | 0% | 100% |
| `OperacoesController` | 77,78% | 100% |
| `PontosAcessoController` | 0% | 100% |
| `RelatoriosOperacaoController` | 0% | 100% |
| `ValidacoesController` | 86,67% | 100% |
| `Acesso` | 88,24% | 100% |
| `PontoAcesso` | 91,67% | 100% |

O concern `PontoEmOperacao` e os serviços `ValidarEntrada`, `RegistrarConsumo`, `RelatorioOperacao`, `GerarPdfRelatorioOperacao` e `FontePdf` também tiveram 100% de cobertura de linhas. Somando os 13 arquivos desta parte, a cobertura ficou em **290/290 linhas (100%)** e **62/65 ramos (95,38%)**.

Para que arquivos sem teste deixem de sumir do relatório, `spec/spec_helper.rb` passou a usar `track_files "app/{controllers,models,services}/**/*.rb"`. Com isso, um arquivo que o RSpec não carrega aparece com 0%, em vez de ficar fora da conta.

### Verificação e documentação

```bash
bundle exec rspec
bundle exec cucumber --publish-quiet
bundle exec rubycritic app --no-browser
bundle exec rdoc app
```

Na branch do PR, passaram **172 exemplos RSpec** e **160 cenários / 1094 passos Cucumber**, e o RuboCop não apontou ofensas. Os arquivos foram analisados com RubyCritic e RuboCop, e o RDoc foi gerado para conferir a documentação dos métodos: todos os métodos dos 13 arquivos desta parte têm descrição, argumentos, retorno e efeitos colaterais. No CI do [PR #14](https://github.com/bielzinmene/UnB_RU/pull/14/checks), lint, testes e testes de sistema passaram. A auditoria de segurança (`bin/bundler-audit`) falhou por alertas publicados em 3 de dezembro de 2026 para `image_processing` 1.14.0 e `rack` 3.2.8, dependências que esta parte não alterou; o Brakeman não encontrou avisos.

O limite de complexidade ciclomática foi medido com o cop `Metrics/CyclomaticComplexity` do RuboCop. O cop conta um ponto por método, mais um para cada desvio (`if`, `unless`, `&&`, `||`, `case`, `rescue`).

### Uso de IA

Erica usou o Claude para medir as métricas antes e depois, comparar duas versões da refatoração e combinar o melhor de cada uma, escrever specs de caminho feliz e triste e revisar a documentação RDoc e no auxílio para escrever a Wiki.

## Pessoa 4 — Danilo: administração

A frente foi implementada por Danilo na Sprint 2. A refatoração, os testes e a revisão dos BDDs da Sprint 3 foram feitos por Gabriel Menezes de Araújo, que assumiu esta parte.

### Escopo e fluxo

Esta parte cobre o cadastro de restaurantes e catracas, a configuração dos turnos e das faixas do FastPass e o relatório global de acessos. Todas as rotas ficam em `/admin` e passam por `ApplicationController#exigir_administrador`; estudantes e funcionários comuns voltam ao login de funcionário com um alerta.

Em `/admin/restaurantes`, o administrador cadastra um restaurante já com a sua catraca inicial. `RestaurantesController#create` chama `GerenciarRestauranteCatraca.cadastrar_com_catraca_inicial`, que grava restaurante e catraca na mesma transação: se o ID estiver fora de 1 a 6, se já existir ou se a catraca pertencer a outro restaurante, nada fica gravado e a regra violada aparece na tela. `CatracasController` cadastra outras catracas em um restaurante existente. O concern `RecusaOperacaoDeRestaurante` transforma o erro de regra em alerta e recusa a remoção de um registro que ainda tenha dependentes.

Em `/admin/turnos_fastpass`, `TurnosFastpassController` define o horário de um turno por data e tipo de refeição, e `FaixasFastpassController` divide o turno em faixas. As validações ficam nos models: `TurnoFastpass` não aceita o mesmo tipo de refeição duas vezes na mesma data, e `FaixaFastpass` exige duração positiva, faixa dentro do turno e nenhuma sobreposição com outra faixa. O concern `HorarioEmMinutos` converte os horários "HH:MM" e compara os intervalos para os dois models. O concern `GravaERedireciona` responde aos dois formulários.

Em `/admin/relatorio_acessos`, `RelatorioAcessosController` usa `ConsultarRelatorioGlobalAcessos` para listar os acessos do mais recente para o mais antigo, com filtro pelo nome do restaurante e da catraca e agrupamento opcional por restaurante ou por catraca.

Os arquivos centrais são `app/controllers/restaurantes_controller.rb`, `app/controllers/catracas_controller.rb`, `app/controllers/turnos_fastpass_controller.rb`, `app/controllers/faixas_fastpass_controller.rb`, `app/controllers/relatorio_acessos_controller.rb`, `app/controllers/concerns/recusa_operacao_de_restaurante.rb`, `app/controllers/concerns/grava_e_redireciona.rb`, `app/models/restaurante.rb`, `app/models/turno_fastpass.rb`, `app/models/faixa_fastpass.rb`, `app/models/concerns/horario_em_minutos.rb`, `app/services/gerenciar_restaurante_catraca.rb` e `app/services/consultar_relatorio_global_acessos.rb`. As mudanças estão na branch [`refactor/administracao`](https://github.com/bielzinmene/UnB_RU/compare/integrate/sprint-3...refactor/administracao), com destino a `integrate/sprint-3`.

### O que foi refatorado

| Ponto | Antes | Depois |
| --- | --- | --- |
| Cadastro de restaurante | `RestaurantesController#create` abria a transação, buscava ou criava a catraca inicial, validava o restaurante e tratava o erro no mesmo método. | O fluxo foi para `GerenciarRestauranteCatraca.cadastrar_com_catraca_inicial` e `vincular_catraca_inicial`; o controller só chama o serviço e responde. |
| Sobreposição de faixas | `FaixaFastpass#sem_sobreposicao_no_turno` verificava os dados, convertia horários e comparava cada faixa no mesmo método. | Extraídos `comparavel_com_turno?` e `outras_faixas_do_turno`; a comparação usa `sobrepoe?`. |
| Horários de turno e faixa | `TurnoFastpass` e `FaixaFastpass` repetiam `inicio_minutos`, `fim_minutos` e a conversão de "HH:MM". | Concern `HorarioEmMinutos`, com `horario_crescente?`, `abrange?` e `sobrepoe?`, usado pelos dois models. |
| Respostas dos controllers | Turnos e faixas repetiam o `if save … notice … else … alert`; restaurantes e catracas repetiam o tratamento do erro de regra. | Concerns `GravaERedireciona` e `RecusaOperacaoDeRestaurante`. |
| Validação de ID | `GerenciarRestauranteCatraca.validar_id!` lançava o mesmo erro em dois pontos. | Uma única condição para formato e intervalo, com a mesma mensagem. |
| Documentação | Nenhum comentário nos arquivos desta parte. | Comentários RDoc em todas as classes, módulos, constantes e métodos, com argumentos, retorno e efeitos. |

### Mudanças de comportamento

A refatoração manteve mensagens, redirecionamentos e gravações no banco; o commit de refatoração passou sozinho nas suítes anteriores (177 exemplos RSpec e 160 cenários Cucumber). Três correções foram feitas em commits separados da refatoração:

| Problema | Correção |
| --- | --- |
| "Remover Restaurante" respondia **500** sempre que o restaurante tinha catracas, o que, pela regra, acontecia com todos. | A remoção é recusada com a mensagem "Não é possível remover um restaurante com catracas associadas."; restaurantes sem catracas continuam sendo removidos. |
| Remover uma catraca com acessos registrados respondia **500**. | A remoção é recusada com a mensagem "Não é possível remover uma catraca com acessos registrados.", preservando o histórico usado pelos relatórios. |
| Os formulários de restaurantes e de faixas repetiam os IDs HTML `codigo`, `nome`, `inicio` e `fim`; o rótulo "ID da Catraca" apontava para o campo do restaurante. | Cada campo recebeu um ID único. Os nomes dos parâmetros enviados não mudaram. |

### Revisão dos BDDs

Na apresentação, a professora pediu a revisão dos BDDs para melhorar os caminhos felizes e tristes. Os passos desta parte chamavam o serviço ou o model diretamente, então o login de administrador no início dos cenários não influenciava o resultado. Agora as ações passam pelas telas da administração; somente a preparação dos dados grava direto no banco. Os cenários receberam as tags `@feliz` e `@triste`.

- `restaurantes-catracas.feature` foi reescrito. A descrição prometia editar e remover, mas não havia edição; um mesmo esquema misturava IDs de restaurante e de catraca; três cenários não faziam login; e a mensagem "o cadastro do restaurante ou catraca deve ser recusado" não dizia o que tinha sido recusado.
- Em `gestao_turnos_timeframes_fastpass.feature`, o cenário "Recusar configuração por quem não é administrador" verificava a permissão dentro do próprio passo e passaria mesmo sem proteção no controller. Ele foi substituído por um estudante tentando abrir a gestão de turnos. Ao retirar temporariamente a proteção do controller, esse cenário falha.
- Em `relatorio_global_acessos.feature`, foi acrescentado o caminho triste do funcionário comum.

| Feature | Caminho feliz ou comportamento esperado | Caminho triste ou proteção |
| --- | --- | --- |
| `restaurantes-catracas.feature` | Cadastrar restaurante com a catraca inicial; cadastrar outra catraca em restaurante existente. | Recusar ID repetido de restaurante e de catraca, ID fora de 1 a 6 para restaurante e para catraca, catraca de outro restaurante, restaurante sem catraca, remoção de restaurante com catracas e acesso de funcionário comum. |
| `gestao_turnos_timeframes_fastpass.feature` | Definir turno e faixas; permitir intervalos sem FastPass; configurar outro turno com faixas de durações diferentes. | Recusar faixa sobreposta, fora do turno ou sem duração positiva; turno sem duração positiva; mesmo turno duas vezes na data; acesso de estudante. |
| `relatorio_global_acessos.feature` | Ver todos os acessos; filtrar por restaurante e por catraca; agrupar por restaurante e por catraca. | Informar catraca sem acessos; recusar o relatório para funcionário comum. |

As três features passaram com **31 cenários e 178 passos**.

No RSpec, cada spec desta parte separa os exemplos em `happy path` e `sad path`:

| Spec | Caminho feliz | Caminho triste |
| --- | --- | --- |
| `spec/requests/restaurantes_catracas_spec.rb` | Lista; cadastra restaurante com catraca inicial; usa o campus padrão; cadastra catraca; associa; remove catraca e restaurante sem dependentes. | ID inválido ou repetido; restaurante sem catraca; catraca de outro restaurante sem deixar restaurante gravado; catraca inexistente; remoção de restaurante com catracas e de catraca com acessos; restaurante inexistente (404); visitante e funcionário comum. |
| `spec/requests/turnos_fastpass_spec.rb` | Lista turnos; define turno; adiciona faixa. | Turno com horário inválido; turno repetido na data; faixa sobreposta; turno inexistente (404); estudante. |
| `spec/services/gerenciar_restaurante_catraca_spec.rb` | Cria restaurante e catraca juntos; aceita código com espaços; mantém a catraca no próprio restaurante. | Desfaz o restaurante sem catraca ou com catraca inválida; catraca inexistente; IDs não numéricos ou fora de 1 a 6. |
| `spec/services/consultar_relatorio_global_acessos_spec.rb` | Ordena; ignora filtros vazios; filtra; agrupa por restaurante e por catraca. | Catraca sem acessos; restaurante desconhecido; agrupamento desconhecido. |
| `spec/models/turno_e_faixa_fastpass_spec.rb` | Converte horários; aceita faixas com intervalo livre, encostadas e nos limites do turno; atualiza faixa sem acusar sobreposição consigo mesma. | Turno e faixa sem duração positiva; faixa sobreposta, fora do turno ou que contém outra; turno e horários ausentes. |

### Medidas antes e depois

Medições locais feitas sobre os arquivos da Pessoa 4, comparando `integrate/sprint-3` depois da integração das Pessoas 2 e 3 (commit `6553c6b`) com a branch `refactor/administracao`:

| Medida | Antes | Depois |
| --- | ---: | ---: |
| Maior ABC dos métodos analisados (RuboCop) | 29,58 | 11,22 |
| Métodos com ABC ≥ 20 | 2 | 0 |
| Métodos com complexidade ciclomática ≥ 10 | 0 | 0 |
| Pontuação RubyCritic | 85,15 | 92,53 |
| Arquivos com nota C no RubyCritic | 2 | 0 |
| RSpec completo | 177 exemplos, 0 falhas | 226 exemplos, 0 falhas |
| Cucumber completo | 160 cenários, 1108 passos | 165 cenários, 1133 passos |

A pontuação "antes" considera os 10 arquivos existentes; a pontuação "depois" inclui também os três concerns criados.

| Método | ABC antes | ABC depois |
| --- | ---: | ---: |
| `RestaurantesController#create` | 29,58 | 4,00 |
| `FaixaFastpass#sem_sobreposicao_no_turno` | 21,56 | 7,00 |
| `FaixaFastpass#dentro_do_horario_do_turno` | 17,49 | 5,39 |
| `FaixasFastpassController#create` | 17,23 | 11,18 |
| `TurnosFastpassController#create` | 17,15 | 11,05 |

Quando um método foi dividido, a coluna "depois" mostra o valor do método original. Os métodos extraídos ficaram abaixo de 8. `FaixaFastpass#dentro_do_horario_do_turno` e os dois `create` de turnos e faixas estavam abaixo de 20, mas próximos do limite, e também foram simplificados.

A cobertura de linhas medida pelo SimpleCov ficou acima de 90% em cada controller e model desta parte:

| Arquivo | Antes | Depois |
| --- | ---: | ---: |
| `CatracasController` | 0% | 100% |
| `FaixasFastpassController` | 87,50% | 100% |
| `RelatorioAcessosController` | 100% | 100% |
| `RestaurantesController` | 75% | 100% |
| `TurnosFastpassController` | 55,56% | 100% |
| `FaixaFastpass` | 100% | 100% |
| `Restaurante` | 100% | 100% |
| `TurnoFastpass` | 100% | 100% |

Os serviços `GerenciarRestauranteCatraca` (antes 86,21%) e `ConsultarRelatorioGlobalAcessos` (antes 83,33%) e os três concerns também ficaram com 100% de linhas e de ramos.

### Verificação e documentação

```bash
bundle exec rspec
bundle exec cucumber --publish-quiet
bundle exec rubocop
bundle exec rubycritic app/controllers/restaurantes_controller.rb app/controllers/catracas_controller.rb ... --no-browser
bundle exec rdoc --all app/controllers/restaurantes_controller.rb ...
```

Na branch, passaram **226 exemplos RSpec** e **165 cenários / 1133 passos Cucumber**, e o RuboCop não apontou ofensas em 148 arquivos. O RDoc foi gerado com `--all`, incluindo métodos privados: **13 arquivos, 54 elementos documentáveis, nenhum sem documentação**.

No RubyCritic, `GerenciarRestauranteCatraca` e `RestaurantesController` ficaram com B e os demais arquivos com A. Os apontamentos restantes de `GerenciarRestauranteCatraca` são duas listas de quatro parâmetros nomeados, mantidas para preservar a interface usada pelos controllers e pelos testes, e `associar_catraca!` com aproximadamente sete instruções.

`ConfirmarResultadoFastpass.executar` (ABC 28,11) é chamado pela tela de turnos, mas pertence à história #15, Resultado e notificação, da frente da Pessoa 5; por isso não entrou nesta refatoração.

### Uso de IA

Gabriel usou o Claude (Claude Code) para medir as métricas antes e depois, refatorar os métodos, escrever os specs de caminho feliz e triste, revisar os BDDs, escrever a documentação RDoc e redigir esta seção. Cada etapa foi revisada e aprovada antes do commit, e os resultados foram conferidos com RSpec, Cucumber, RuboCop, RubyCritic, SimpleCov e RDoc.

## Cobertura de testes

Medição local do **RSpec completo** com SimpleCov na branch `integrate/sprint-3`, commit `d0d7f05`, com as cinco frentes integradas (o commit seguinte, `554c996`, altera somente features do Cucumber). Os 238 exemplos passaram. O cálculo de cada frente soma as linhas ou os ramos cobertos de seus arquivos e divide pelo total desses mesmos arquivos; portanto, é uma média ponderada pelo tamanho do código. Cada arquivo foi atribuído à sua frente principal, sem contagem dupla.

| Escopo | Linhas cobertas | Cobertura de linhas | Ramos cobertos | Cobertura de ramos |
| --- | ---: | ---: | ---: | ---: |
| Pessoa 1 — Identidade e portal | 179/181 | **98,90%** | 50/56 | 89,29% |
| Pessoa 2 — Saldo do estudante | 307/315 | **97,46%** | 63/74 | 85,14% |
| Pessoa 3 — Operação da catraca | 293/293 | **100%** | 62/65 | 95,38% |
| Pessoa 4 — Administração | 190/190 | **100%** | 43/43 | 100% |
| Pessoa 5 — FastPass do estudante | 100/101 | **99,01%** | 34/36 | 94,44% |
| **Sistema — arquivos medidos pelo SimpleCov** | **1072/1083** | **98,98%** | **252/274** | **91,97%** |

O total do sistema inclui também `ApplicationRecord` e `ApplicationJob`, arquivos base do Rails não atribuídos a uma frente. `ValidarEntrada`, usado na entrada comum e no FastPass, foi contado na Pessoa 3. A configuração do SimpleCov mede `app/controllers`, `app/models`, `app/services` e `app/jobs`; arquivos dessas pastas que o RSpec não carrega entram com 0%, e nenhum ficou nessa situação.

O critério da Sprint 3 é **mais de 90% em cada controller e model**, e não apenas na média da frente. Na versão integrada, **todos os controllers e models passam de 90%**. Os menores valores são `CadastrosController` (91,67%), `Refeicao` (93,33%) e `InscricoesFastpassController` (96,30%); os demais têm 100%.

## Pessoa 5 — Ian: FastPass do estudante

A refatoração inicial desta frente foi feita por Ian na branch `refactor/fast-pass`. Na integração da Sprint 3, Gabriel Menezes de Araújo completou a frente com o Claude (Claude Code), como descrito em [Integração na Sprint 3](#integração-na-sprint-3).

### Escopo e fluxo

Esta parte cobre a consulta ao extrato de recargas e ao histórico de refeições, a validação na catraca comum e a refatoração do FastPass do estudante.

No extrato, `ExtratosController` exige autenticação e usa `ExtratoDoEstudante` para consultar os registros da conta da sessão. A tela mostra recargas e refeições em listas separadas, da mais recente para a mais antiga, com uma mensagem própria quando cada lista está vazia.

No terminal, `ValidacoesController` usa o ponto de acesso selecionado pelo funcionário e encaminha a matrícula para `ValidarEntrada`. Quando a passagem é autorizada, o sistema registra o acesso e usa `RegistrarConsumo` para registrar a refeição e debitar o valor devido. Na catraca FastPass, a liberação também depende do resultado do sorteio e do horário da faixa atribuída.

### O que foi refatorado

| Ponto | Antes | Depois |
| --- | --- | --- |
| Inscrição no FastPass | A ação do controller concentrava a verificação da faixa e a gravação da inscrição. | A validação do turno e a gravação foram organizadas em métodos próprios. A inscrição usa o mesmo bloqueio do turno que a confirmação do sorteio. |
| Notificação do sorteio | A seleção das inscrições, a montagem da mensagem e sua gravação estavam no mesmo método. | O serviço seleciona sorteios concluídos e delega a montagem e a gravação da mensagem. Reprocessar o resultado mantém uma notificação por inscrição. |
| Validação na catraca | As verificações de bloqueio, a liberação e o débito estavam concentrados em `ValidarEntrada#executar`. | O serviço identifica o motivo do bloqueio antes de liberar a passagem. A verificação do horário da faixa FastPass ficou em um método próprio. |
| Documentação | Os métodos envolvidos concentravam várias responsabilidades. | Os comentários RDoc descrevem os argumentos, os retornos e os efeitos dos métodos extraídos. |

### Revisão dos BDDs

| Feature | Caminho feliz ou comportamento esperado | Caminho triste ou proteção |
| --- | --- | --- |
| `extrato-e-historico.feature` | Exibe recargas e refeições da mais recente para a mais antiga. Os registros são inseridos em ordem cronológica para verificar a ordenação da tela. Listas vazias mostram mensagens próprias. | Bloqueia a consulta sem autenticação e impede a exibição dos dados. |
| `validacao_de_entrada.feature` | Libera a catraca e debita a refeição. A tabela de exemplos cobre saldo acima do preço e saldo exatamente igual ao preço. | Mantém a catraca bloqueada e informa o motivo quando o saldo é insuficiente ou a matrícula é desconhecida. Os dois casos verificam a ausência de cobrança. |

Os dois arquivos revisados passaram com **7 cenários e 40 passos**. As três features do FastPass, que cobrem inscrição única, notificação do sorteio e validação na catraca, passaram em uma execução separada com **25 cenários e 258 passos**.

### Medidas antes e depois

| Método | Complexidade antes → depois | ABC antes → depois |
| --- | ---: | ---: |
| `InscricoesFastpassController#create` | 6 → 5 | 26,13 → 17,03 |
| `NotificarResultadosFastpass.executar` | 7 → 3 | 32,77 → 14,87 |
| `ValidarEntrada#executar` | 8 → 4 | 27,50 → 10,63 |
| `ValidarEntrada#impedimento_fastpass` | 8 → 7 | 21,21 → 13,38 |

O RuboCop confirmou complexidade abaixo de **10** e ABC abaixo de **20** nos três arquivos refatorados.

| Cobertura de linhas | Antes dos novos testes | Depois dos novos testes |
| --- | ---: | ---: |
| `ValidacoesController` | 86,67% (13/15) | **100% (15/15)** |
| Projeto completo | 77,81% | 78,02% |

Os dois novos testes de requisição cobrem a abertura do terminal com um ponto selecionado, incluindo a exibição das últimas validações, e o redirecionamento com aviso quando nenhum ponto foi selecionado. Eles foram adicionados em `spec/requests/validacoes_spec.rb`, no commit `7436df1`. O `ExtratosController` atingiu **100%** e o `InscricoesFastpassController` atingiu **96,30%** na medição anterior.

### Verificação e documentação

O RSpec completo passou com **113 exemplos e zero falhas**. O RubyCritic concluiu a análise dos três arquivos refatorados com nota **85,22**, e o RDoc gerou a documentação. A complexidade foi medida pelo RuboCop. Os testes foram executados em uma cópia local com banco de teste próprio e ajustes temporários de inicialização.

### Uso de IA

Ian usou o ChatGPT/Codex como apoio na revisão dos cenários e na verificação dos testes e das métricas.

Gabriel completou esta frente com o Claude (Claude Code): integrou a branch de Ian, refatorou `ConfirmarResultadoFastpass`, restaurou o tratamento de notificação concorrente, escreveu os testes e o RDoc e atualizou esta seção. Cada etapa foi revisada e aprovada antes do commit, e os resultados foram conferidos com RSpec, Cucumber, RuboCop, RubyCritic, SimpleCov e RDoc.

### Integração na Sprint 3

A branch `refactor/fast-pass` foi integrada em `integrate/sprint-3` por Gabriel. Os commits trazidos dela mantêm Ian como autor: a refatoração de `InscricoesFastpassController#create` e de `NotificarResultadosFastpass.executar`, os testes de `validacoes_spec` e `resultado_fastpass_spec` e a revisão de `extrato-e-historico.feature` e `validacao_de_entrada.feature`. A refatoração de `ValidarEntrada` dessa branch não foi trazida, porque o arquivo já tinha sido refatorado na frente da Pessoa 3 ([PR #14](https://github.com/bielzinmene/UnB_RU/pull/14)), com os mesmos limites atendidos. O Saikuro e a segunda inicialização do SimpleCov em `rails_helper.rb` também ficaram de fora.

Na integração, Gabriel completou o que faltava nesta frente:

| Ponto | Antes | Depois |
| --- | --- | --- |
| Confirmação do resultado | `ConfirmarResultadoFastpass.executar` convertia os IDs, validava, gravava o resultado e agendava a notificação no mesmo método (ABC 28,11). | Separado em `converter_ids`, `registrar_resultado` e `agendar_notificacao`; o maior ABC passou a 14,70. |
| Notificação concorrente | A versão refatorada de `NotificarResultadosFastpass` deixou de tratar o erro de unicidade quando dois processos gravam a mesma notificação. | `notificar` voltou a ignorar esse erro quando a notificação já existe, como antes da refatoração. |
| Testes | `ResultadosFastpassController` tinha 85,71% de cobertura; o job de notificação, 33,33%. | Caminhos tristes do resultado (já confirmado, ID inválido, inscrição de outro turno), agendamento, concorrência e job; os dois ficaram com 100%. |
| Documentação | Métodos sem descrição nos arquivos desta frente. | RDoc em todos os métodos dos controllers, services, models e job do FastPass do estudante: 7 arquivos, 25 elementos, nenhum sem documentação. |

| Método na versão integrada | ABC |
| --- | ---: |
| `InscricoesFastpassController#create` | 17,03 |
| `NotificarResultadosFastpass.executar` | 14,87 |
| `ConfirmarResultadoFastpass.executar` | 4,12 (antes 28,11) |
| `ResultadosFastpassController#create` | 11,22 |

Os 7 arquivos desta frente tiveram nota **93,86** no RubyCritic.

Gabriel usou o Claude (Claude Code) para integrar a branch, refatorar `ConfirmarResultadoFastpass`, escrever os testes e o RDoc e atualizar esta seção, revisando cada etapa antes do commit.

## Versão integrada

Resultado da branch `sprint-3` com as cinco frentes (commit `f845a07`, tag `Sprint_3`):

| Medida | Resultado |
| --- | --- |
| RSpec completo | 238 exemplos, 0 falhas |
| Cucumber completo | 166 cenários, 1133 passos, 0 falhas |
| RuboCop | nenhuma ofensa |
| Maior pontuação por método no RubyCritic (Flog) | 16,9 — nenhum método com 17 ou mais |
| Maior ABC por método (RuboCop `Metrics/AbcSize`) | 14,63 |
| Métodos com complexidade ciclomática ≥ 10 | nenhum |
| Pontuação RubyCritic de `app` | 93,17 |
| Cobertura de linhas (SimpleCov) | 99,10%, com todos os controllers e models acima de 90% (o menor é `CadastrosController`, com 91,67%) |
| RDoc (`--all`) | 358 elementos documentáveis, nenhum sem documentação |

O enunciado mede o ABC pelo RubyCritic, que calcula a pontuação de cada método com o Flog; ela é um pouco maior que o ABC do RuboCop usado nas medições de cada frente. Na conferência final, todos os métodos com Flog a partir de 17 foram refatorados: os que passavam de 20 e também os próximos do limite, como pede o enunciado.

| Método | Flog antes | Flog depois |
| --- | ---: | ---: |
| `NotificarResultadosFastpass.executar` | 22,7 | abaixo de 17 |
| `InscricoesFastpassController#create` | 22,7 | abaixo de 17 |
| `SolicitarRecarga#executar` | 18,9 | abaixo de 17 |
| `User#identificadores_nao_pertencem_a_outra_conta` | 18,3 | abaixo de 17 |
| `ConfirmarResultadoFastpass.registrar_resultado` | 18,0 | abaixo de 17 |
| `SessoesEstudantesController#create` | 17,9 | 16,9 |
| `CardapioSemanal.para` | 17,8 | abaixo de 17 |
| `DadosDoCartao#luhn_valido?` | 17,7 | abaixo de 17 |
| `DadosDoCartao#digitos_cpf_validos?` | 17,5 | abaixo de 17 |
| `InscricaoFastpass#estudante_e_faixa_do_turno` | 17,5 | abaixo de 17 |
| `GerarPdfRelatorioOperacao.cabecalho` | 17,5 | abaixo de 17 |
| `ConsultarRelatorioGlobalAcessos#agrupado` | 17,4 | abaixo de 17 |
| `RecargasController#create` | 17,3 | abaixo de 17 |
| `ValorDaRecarga.converter` | 17,2 | abaixo de 17 |
| `GerarPdfRelatorioOperacao.resumo` | 17,0 | abaixo de 17 |

Nessa etapa também foram documentadas as classes base do Rails e três constantes, e `portal_publico.feature` passou a separar o caminho feliz do triste. Mensagens, validações e gravações no banco continuaram iguais.

As seções de cada frente mostram as medidas da branch de cada integrante no momento da refatoração; os números desta seção são os da versão final. A tabela por frente em [Cobertura de testes](#cobertura-de-testes) foi medida logo após a integração das cinco frentes (commit `d0d7f05`).

```bash
bundle exec rspec
bundle exec cucumber --publish-quiet
bundle exec rubocop
bundle exec rubycritic app --no-browser
bundle exec rdoc --all -C app
```
