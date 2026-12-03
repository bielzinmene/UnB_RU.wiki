# Grupo 6 — Sprint 3

[Início](Home) · [Sprint 2](Sprint-2) · [Execução e testes](Execucao-e-testes)

Esta página reúne a refatoração e a documentação da Sprint 3. **A seção da Pessoa 1 está pronta; as partes dos demais integrantes e as métricas da versão integrada ainda serão acrescentadas.** O trabalho de identidade e portal está no [PR #12](https://github.com/bielzinmene/UnB_RU/pull/12), com destino a `integrate/sprint-3`.

## Frentes de trabalho e responsáveis

Na divisão do projeto, “Pessoa 1” a “Pessoa 5” identificam **frentes de funcionalidades**, não necessariamente cinco integrantes diferentes.

| Frente | Funcionalidades implementadas | Integrante responsável |
| --- | --- | --- |
| Pessoa 1 — Identidade e portal | Cadastro e login do estudante, autenticação do funcionário, permissões, portal e cardápio do dia. | Gabriel Menezes de Araújo |
| Pessoa 2 — Saldo do estudante | Recarga, extrato, histórico de refeições e PDF do estudante. | Fernanda Marques Pereira |
| Pessoa 3 — Operação da catraca | Pontos de acesso, validação da entrada, histórico local e PDF da operação. | Erica Tawany Neres dos Anjos |
| Pessoa 4 — Administração | Restaurantes e catracas, turnos e faixas do FastPass e relatório global de acessos. | Danilo Alves Ribeiro |
| Pessoa 5 — FastPass do estudante | Inscrição única, resultado e notificação, e regras da entrada FastPass. | Ian |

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

As features desta parte não foram alteradas: os cenários existentes já cobriam caminhos felizes e tristes, e passaram iguais antes e depois da refatoração. Isso também serviu de verificação de que o comportamento foi preservado.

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

O limite de complexidade ciclomática foi medido com o cop `Metrics/CyclomaticComplexity` do RuboCop. A gem do Saikuro (`metric_fu-Saikuro`) foi adicionada ao projeto, mas não executa no Ruby 3.4, porque depende de `RubyToken` e `RubyLex`, removidos do IRB. O cop do RuboCop usa a mesma definição: um ponto por método, mais um para cada desvio (`if`, `unless`, `&&`, `||`, `case`, `rescue`).

### Uso de IA

Erica usou o Claude (Claude Code) para medir as métricas antes e depois, comparar duas versões da refatoração e combinar o melhor de cada uma, escrever specs de caminho feliz e triste e revisar a documentação RDoc. Conferiu os resultados no RubyMine, no RSpec, no Cucumber, no RubyCritic, no RuboCop e no CI.

## Cobertura de testes

Medição local do **RSpec completo** com SimpleCov, em 1º de dezembro de 2026, na branch `feat/bdds-consolidados`, commit `c85606f` (o commit seguinte, `bded9b4`, alterou somente dependências). Os 116 exemplos passaram. O cálculo de cada frente soma as linhas ou os ramos cobertos de seus arquivos e divide pelo total de linhas ou ramos desses mesmos arquivos; portanto, é uma média ponderada pelo tamanho do código. Cada arquivo foi atribuído à sua frente principal, sem contagem dupla.

| Escopo | Linhas cobertas | Cobertura de linhas | Ramos cobertos | Cobertura de ramos |
| --- | ---: | ---: | ---: | ---: |
| Pessoa 1 — Identidade e portal | 175/177 | **98,87%** | 50/56 | 89,29% |
| Pessoa 2 — Saldo do estudante | 223/243 | **91,77%** | 67/82 | 81,71% |
| Pessoa 3 — Operação da catraca | 118/253 | **46,64%** | 33/69 | 47,83% |
| Pessoa 4 — Administração | 134/162 | **82,72%** | 30/49 | 61,22% |
| Pessoa 5 — FastPass do estudante | 76/81 | **93,83%** | 28/34 | 82,35% |
| **Sistema — arquivos medidos pelo SimpleCov** | **728/918** | **79,30%** | **208/290** | **71,72%** |

O total do sistema inclui também `ApplicationRecord` (2/2 linhas), que é arquivo base do Rails e não foi atribuído a uma frente. `ValidarEntrada`, usado tanto na entrada comum quanto no FastPass, foi contado na Pessoa 3 por fazer parte do fluxo da catraca; a Pessoa 5 também alterou suas regras. A configuração atual do SimpleCov mede `app/controllers`, `app/models` e `app/services`; **jobs e views não entram nesses percentuais**. Arquivos dessas três pastas que não foram carregados pelo RSpec entram com **0%**. Isso indica falta de execução na suíte RSpec, mesmo quando um fluxo também é exercitado pelo Cucumber.

O critério da Sprint 3 é **mais de 90% em cada controller e model**, e não apenas na média da frente. Na medição atual, os arquivos dessas categorias que ainda não atingem esse valor são:

| Frente | Controllers e models com cobertura de linhas de até 90% |
| --- | --- |
| Pessoa 1 | Nenhum. |
| Pessoa 2 | `RecargasController` — 78,12%. |
| Pessoa 3 | `HistoricosLocaisController` — 0%; `OperacoesController` — 77,78%; `PontosAcessoController` — 0%; `RelatoriosOperacaoController` — 0%; `ValidacoesController` — 86,67%; `Acesso` — 88,24%. |
| Pessoa 4 | `CatracasController` — 0%; `FaixasFastpassController` — 87,50%; `RestaurantesController` — 75%; `TurnosFastpassController` — 55,56%. |
| Pessoa 5 | `ResultadosFastpassController` — 85,71%. |

Esses números retratam **a branch da Pessoa 1 antes da integração das refatorações e dos testes das outras frentes**. Depois que os PRs da Sprint 3 forem integrados, o grupo deve executar novamente `bundle exec rspec`, consultar `coverage/index.html` e atualizar esta tabela com os resultados da branch `sprint-3`.

## Partes dos demais integrantes

Esta página será completada pelo grupo com a refatoração, os BDDs revisados, a tabela antes/depois, o ABC, a cobertura por controller/model, os resultados dos testes e o RDoc das demais partes. Após integrar todos os PRs em `integrate/sprint-3`, o grupo deve repetir as medições e atualizar `sprint-3` para o PR final.
