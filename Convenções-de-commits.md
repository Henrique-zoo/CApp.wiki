# Convenções de commits

O CApp usa [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).
A mensagem começa com um tipo, um escopo opcional e uma descrição curta:

```text
tipo(escopo): descrição
```

Use títulos em inglês, no imperativo e sem ponto final, mantendo o padrão do
histórico. O corpo é opcional: acrescente-o quando for necessário explicar a
motivação, uma restrição ou uma consequência que o título não esclarece.

## Tipos utilizados

| Tipo | Quando usar |
|---|---|
| `feat` | Adicionar uma capacidade da aplicação |
| `fix` | Corrigir comportamento incorreto |
| `docs` | Alterar documentação |
| `test` | Adicionar ou ajustar testes e sua infraestrutura |
| `refactor` | Reorganizar código preservando o comportamento |
| `perf` | Melhorar desempenho mantendo o contrato esperado |
| `build` | Alterar dependências ou o processo de build |
| `ci` | Alterar workflows e automação de integração |
| `chore` | Fazer manutenção que não se enquadra nos tipos anteriores |
| `style` | Alterar somente formatação do código |

Em commits `style`, o termo não representa mudanças visuais do aplicativo.
Escolha o tipo pela finalidade da alteração, não pela extensão dos arquivos.

Use escopos que ajudem a localizar a mudança, como `backend`, `mobile`, `bdd`,
`docker` e `wiki`. O escopo pode ser omitido quando a mudança abrange o projeto.

## Exemplos

```text
feat(backend): add PostgreSQL readiness endpoint
test(bdd): isolate databases for write scenarios
ci(mobile): build Android APK during validation
docs(wiki): define development and contribution guidelines
```

Uma mensagem com contexto e referência à issue pode ser:

```text
test(bdd): isolate databases for write scenarios

Clone the template database for scenarios that modify data while
reusing one PostgreSQL container per suite.

Refs #34
```

`Refs #34` registra a relação com a issue. Centralize os fechamentos na descrição
da PR, conforme o guia de [branches e pull requests](Branches-e-pull-requests).

Para uma alteração incompatível de um contrato existente, sinalize a quebra com
`!` após o tipo ou escopo e explique a migração necessária no corpo ou no rodapé
`BREAKING CHANGE:`. Uma alteração interna sem quebra de contrato não precisa
dessa marcação.

## Como separar alterações

Organize commits por intenção: implementação, infraestrutura de testes,
automação e documentação independente podem formar commits distintos quando
isso facilitar a revisão. Testes e documentação que explicam diretamente uma
mudança de comportamento podem acompanhá-la no mesmo commit.

Prefira commits que mantenham o projeto consistente e possam ser compreendidos
isoladamente. Evite separar arquivos que precisam mudar juntos apenas para
associar cada commit a uma issue. Uma issue pode exigir vários commits, e uma
PR pode concluir várias issues relacionadas.

Antes de commitar, revise o conteúdo preparado:

```bash
git status --short
git diff --cached
```

Inclua somente arquivos relacionados à entrega, conferindo especialmente
arquivos novos, configurações locais e resultados gerados por ferramentas.
