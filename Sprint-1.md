# Grupo 6 — Sprint 1, primeira etapa

**Entrega:** 16/10/2026 · **Fork:** [bielzinmene/UnB_RU](https://github.com/bielzinmene/UnB_RU) · **Branch:** [`sprint-1`](https://github.com/bielzinmene/UnB_RU/tree/sprint-1)

## Equipe e papéis

| Integrante | Matrícula |
| --- | --- |
| Gabriel Menezes de Araújo | 241020803 |
| Erica Tawany Neres dos Anjos | 241020788 |
| Danilo Alves Ribeiro | 242003754 |
| Ian Pereira Silva | 241024286 |
| Fernanda Marques Pereira | 222024560 |

**Scrum Master:** Erica Tawany Neres dos Anjos. **Product Owner:** Gabriel Menezes de Araújo.

<!-- Completar depois: usuários do GitHub e responsabilidades de cada integrante. -->

## Entrega BDD

Reunimos na `sprint-1` os cenários das histórias [1 a 12](https://github.com/neatzzy/UnB_RU/issues) e das quatro histórias bônus do FastPass (14 a 17). São 16 arquivos `.feature`. Depois de ajustar os cenários para mostrar as regras nos passos `Dado`, `Quando` e `Então`, conferimos todos com o parser Gherkin. A implementação da aplicação e dos passos Cucumber fica para a próxima etapa.

| Issue | Funcionalidade | Regras e comportamentos especificados |
| --- | --- | --- |
| [#1](https://github.com/neatzzy/UnB_RU/issues/1) | Cadastro de estudante | Campos obrigatórios; matrícula numérica de 9 dígitos, ano não futuro e semestre 1 ou 2; senha forte; confirmação; matrícula única. SIAPE fora do escopo. |
| [#2](https://github.com/neatzzy/UnB_RU/issues/2) | Recarga de saldo | PIX e cartão; dados obrigatórios, valor válido, teto de saldo R$500, isenção do grupo 1, autenticação e expiração do PIX em 10 minutos. |
| [#3](https://github.com/neatzzy/UnB_RU/issues/3) | Extrato e histórico | Recargas e refeições do estudante autenticado, com dados e ordem cronológica; mensagens para históricos vazios. |
| [#4](https://github.com/neatzzy/UnB_RU/issues/4) | Autenticação de funcionário | Identificador SIAPE ou SIGAA e senha; acesso protegido só após login; recusa de dados inválidos ou de estudante; logout. |
| [#5](https://github.com/neatzzy/UnB_RU/issues/5) | Configuração de ponto de acesso | Administrador autorizado; campos e identificador únicos; status ativo/inativo; restaurante e campus válidos; ponto inativo bloqueia entrada. |
| [#6](https://github.com/neatzzy/UnB_RU/issues/6) | Validação de entrada | Catraca libera estudante cadastrado com saldo suficiente e debita a refeição; bloqueia saldo insuficiente ou matrícula desconhecida. |
| [#7](https://github.com/neatzzy/UnB_RU/issues/7) | Histórico local da catraca | Consulta dos acessos vinculados à catraca gerenciada. |
| [#8](https://github.com/neatzzy/UnB_RU/issues/8) | Restaurantes e catracas | Gestão de restaurantes e catracas. |
| [#9](https://github.com/neatzzy/UnB_RU/issues/9) | Relatório global de acessos | Histórico completo, filtros e agrupamento por restaurante/catraca; mensagem quando não há acessos. |
| [#10](https://github.com/neatzzy/UnB_RU/issues/10) | Cardápio atual | Consulta do cardápio da refeição vigente. |
| [#11](https://github.com/neatzzy/UnB_RU/issues/11) | PDF do estudante | Exporta apenas recargas e refeições do estudante autenticado; trata seção vazia e recusa ausência total de dados. |
| [#12](https://github.com/neatzzy/UnB_RU/issues/12) | PDF da operação | Administrador exporta relatório pelos filtros de data, turno e campus; recusa acesso não autorizado e período vazio. |
| [#14](https://github.com/neatzzy/UnB_RU/issues/14) | Inscrição FastPass | Uma inscrição por estudante, dia e turno, em faixa existente; exige autenticação. |
| [#15](https://github.com/neatzzy/UnB_RU/issues/15) | Notificação do sorteio | Resultado comunicado uma vez por inscrição, uma hora antes do turno, para contemplados e não contemplados. |
| [#16](https://github.com/neatzzy/UnB_RU/issues/16) | Entrada FastPass | Catraca libera contemplado na faixa escolhida com saldo suficiente; bloqueia segunda entrada no turno. |
| [#17](https://github.com/neatzzy/UnB_RU/issues/17) | Turnos e faixas FastPass | Administrador define turnos e faixas sem sobreposição, dentro do turno; intervalos livres são permitidos. |

<!-- Completar depois: responsável pela especificação, pontos de cada história e velocidade da sprint. -->

## Colaboração e uso de IA

Cada contribuição foi feita em uma branch e reunida na `sprint-1` por pull request. Nos commits, usamos prefixos como `feat:`, `test:`, `fix:` e `docs:`. O [PR #5](https://github.com/bielzinmene/UnB_RU/pull/5) juntou os cenários que ainda estavam separados.

Gabriel usou o ChatGPT/Codex para organizar esta Wiki, discutir exemplos de cenários e conferir a sintaxe Gherkin. As regras de negócio foram decididas pelo grupo.

<!-- Cada integrante deve acrescentar seu próprio uso de IA e como conferiu o resultado, se aplicável. -->
