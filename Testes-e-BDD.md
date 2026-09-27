# Testes e BDD

Escolha testes de acordo com o comportamento alterado. Testes unitários verificam
regras isoladas; testes de integração verificam a colaboração entre componentes;
especificações BDD descrevem comportamentos observáveis do produto.

Uma alteração deve ter validação suficiente para detectar regressões relevantes.
Não é necessário criar um cenário Gherkin para cada função nem executar serviços
externos para conferir uma correção de texto.

## Especificações compartilhadas e verificações técnicas

| Conteúdo | Local e execução |
|---|---|
| Comportamentos do produto compartilhados entre clientes e backend | `features/` na raiz |
| Implementação dos steps funcionais do backend | `backend/tests/step_definitions/`, alvo `bdd` |
| Cenários técnicos do backend | `backend/tests/features/`, alvo `bdd_infrastructure` |
| Steps dos cenários técnicos | `backend/tests/infrastructure_steps/` |
| World, preparação do banco e hooks do backend | `backend/tests/support/` |
| Testes Flutter existentes | `mobile/test/`, executados com `flutter test` |

Os cenários de negócio usam atores, ações e resultados do domínio. HTTP, SQL e
preparação dos dados ficam nas implementações dos steps. As regras de escrita,
idioma e organização estão no
[guia Gherkin do projeto](https://github.com/Henrique-zoo/CApp/blob/main/README.md#bdd).

Backend e mobile compartilham a especificação, mas implementam seus próprios
steps conforme o comportamento aplicável a cada componente. A existência dos
arquivos compartilhados não significa que o executor BDD mobile já esteja
configurado; o workflow mobile atual executa os testes Flutter existentes.

Os testes de `/ready`, PostgreSQL e isolamento são verificações técnicas. Podem
usar Gherkin técnico na suíte própria e devem continuar protegendo a infraestrutura
quando forem acrescentados cenários de produto.

## Banco de dados nos testes do backend

Cada alvo BDD usa um container PostgreSQL durante sua execução. O suporte prepara
uma base-modelo com migrations e fixture; cenários consultivos compartilham uma
cópia com transações de leitura por padrão.

Aplique `@isolated_database` a cenários que escrevem, inclusive quando a escrita
ocorrer pela API ou na preparação dos dados. A tag também pode ser aplicada à
feature ou à regra. Esses cenários recebem bancos próprios clonados do modelo,
reutilizando o mesmo container da suíte.

Não dependa da ordem de execução nem de dados criados por outro cenário. Prepare
os dados necessários no contexto do cenário e deixe o ciclo de vida dos recursos
com os hooks de `tests/support/`. O container descartável usa porta dinâmica e
não depende do PostgreSQL do Compose ou da `DATABASE_URL` da aplicação.

Consulte o [guia BDD do backend](https://github.com/Henrique-zoo/CApp/blob/main/backend/README.md#bdd)
para detalhes de execução, recursos compartilhados e limpeza.

## Validar o backend

No diretório `backend`, com Docker disponível, execute os mesmos comandos da CI:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo test --all-features --locked --no-fail-fast
```

O último comando executa os testes do backend, incluindo os dois alvos BDD.
`--no-fail-fast` permite executar os outros alvos mesmo quando um deles falha;
o resultado final continua indicando a falha.

Para investigar uma suíte isoladamente, também no diretório `backend`:

```bash
cargo test --test bdd --locked
cargo test --test bdd_infrastructure --locked
```

Falhas de steps, steps ignorados, erros de parsing ou falhas nos hooks devem
reprovar a suíte. Leia o resumo: uma execução com zero cenários não valida
comportamentos. Especificações que ainda contêm apenas escopo precisam receber
cenários durante a implementação da respectiva funcionalidade.

Ao alterar Rustdocs, execute as verificações indicadas na
[seção de documentação do backend](https://github.com/Henrique-zoo/CApp/blob/main/backend/README.md#documentação-rust).

## Validar o aplicativo

No diretório `mobile`, execute os comandos usados na CI:

```bash
flutter pub get --enforce-lockfile
flutter analyze --no-pub
flutter test --no-pub
flutter build apk --debug --no-pub
```

O build valida a geração do APK de desenvolvimento; distribuição e assinatura
de releases fazem parte de uma configuração própria.

Ao alterar Dart, confira também a formatação dos diretórios de código existentes:

```bash
dart format --output=none --set-exit-if-changed lib test
```

Essa verificação de formatação é local; o workflow mobile atual não possui um
step separado para ela.

## Conferir a CI e registrar a validação

Consulte as [execuções do GitHub Actions](https://github.com/Henrique-zoo/CApp/actions).
No **Backend CI**, os resultados ficam em **Format, lint, and test**, especialmente
no step **Run tests**. No **Mobile CI**, ficam em **Analyze, test and build**.

A descrição da PR deve informar os comandos executados e limitações relevantes.
Os logs e resumos dos testes são suficientes para a revisão habitual. Relatórios
extras e falhas artificiais apenas para demonstrar que o pipeline reprova não
são requisitos gerais. Teste caminhos de erro quando fizerem parte do contrato
da funcionalidade alterada.
