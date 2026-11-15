# Execução e testes

[Início](Home) · [Sprint 2](Sprint-2)

## Rodar localmente

Requisitos: Ruby 3.4, Bundler e SQLite. Na raiz do repositório:

```bash
bundle install
bin/rails db:prepare
bin/rails db:seed
bin/rails server
```

A aplicação abre em `http://localhost:3000`. Em outro terminal, execute `bin/jobs` para processar as notificações FastPass agendadas. Solid Queue persiste esses trabalhos em banco próprio.

## Testar

```bash
bin/rails db:test:prepare
bundle exec rspec
bundle exec cucumber features/*.feature --publish-quiet
bin/rubocop
bundle exec brakeman --no-pager
```

O [GitHub Actions](https://github.com/bielzinmene/UnB_RU/actions) executa Cucumber, RSpec, RuboCop e verificações de segurança nos pull requests. A instalação resumida está no [README](https://github.com/bielzinmene/UnB_RU/blob/sprint-2/README.md).
