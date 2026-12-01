# Grupo 6 — Sprint 3

[Início](Home) · [Sprint 2](Sprint-2) · [Execução e testes](Execucao-e-testes)

Esta página reúne a refatoração e a documentação da Sprint 3. **A seção da Pessoa 1 está pronta; as partes dos demais integrantes e as métricas da versão integrada ainda serão acrescentadas.** O trabalho de identidade e portal está no [PR #12](https://github.com/bielzinmene/UnB_RU/pull/12), com destino a `integrate/sprint-3`.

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

O concern `GerenciaSessao` e o serviço `CardapioSemanal` tiveram 100% de cobertura de linhas. A cobertura **geral** da aplicação foi 79,30% de linhas e 71,72% de ramos, pois inclui código dos outros módulos; não representa a cobertura individual exigida para esta parte.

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

## Partes dos demais integrantes

Esta página será completada pelo grupo com a refatoração, os BDDs revisados, a tabela antes/depois, o ABC, a cobertura por controller/model, os resultados dos testes e o RDoc das demais partes. Após integrar todos os PRs em `integrate/sprint-3`, o grupo deve repetir as medições e atualizar `sprint-3` para o PR final.
