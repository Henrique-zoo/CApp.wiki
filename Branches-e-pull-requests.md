# Branches e pull requests

A `main` é a referência de código integrado. Desenvolva novas entregas em
branches curtas e integre-as por pull request, com escopo que permita revisão.

## Criar uma branch

Com o diretório de trabalho limpo, parta da `main` atualizada:

```bash
git switch main
git pull --ff-only
git switch -c feat/identity-authentication
```

Use um prefixo que descreva a intenção, como `feat/`, `fix/`, `docs/`, `refactor/`
ou `chore/`, seguido de um nome curto em inglês e separado por hífens. Exemplos:
`feat/backend-foundation`, `docs/development-guidelines` e `fix/readiness-timeout`.
A numeração da issue no nome é opcional.

Se a entrega já possui uma branch, continue nela enquanto as alterações fizerem
parte do mesmo escopo. Não é necessário criar uma branch para cada commit nem
aguardar uma milestone inteira para abrir a PR.

## Organizar a entrega

Uma PR reúne uma mudança coerente e pode conter vários commits. Abra outra PR
quando a alteração tiver objetivo independente ou tornar a revisão grande demais.
Os [commits](Convencoes-de-commits) devem tornar as partes da entrega compreensíveis.

Atualize a documentação afetada junto da implementação. Se houver mudanças na
Wiki, apresente as páginas revisadas na entrega e publique sua versão aprovada.
Não é necessário produzir relatórios ou anexos extras quando a descrição e os
resultados dos testes já permitem avaliar o trabalho.

## Descrever a PR

Use um título que apresente o resultado. Na descrição, explique o problema,
o comportamento entregue, as validações realizadas e eventuais pendências.
Use português para facilitar a revisão da equipe; títulos de commits continuam
seguindo a convenção própria.

Exemplo de uma entrega que efetivamente conclui as duas issues citadas:

```markdown
Configura a infraestrutura Cucumber do backend e executa as suítes
funcional e técnica no pipeline, com bancos isolados para cenários de escrita.

Validação: formatação, Clippy e testes do backend aprovados.
A suíte funcional ainda não possui cenários; os cenários técnicos foram executados.

Closes #34
Closes #36
```

O GitHub fecha as issues referenciadas com `Closes` quando a PR é integrada à
branch padrão. Repita a expressão para cada issue concluída. Consulte a
[documentação de vínculos entre PRs e issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue).

Use `Refs #número` para trabalho parcial ou apenas relacionado. Feche uma issue
somente quando seu escopo e critérios estiverem atendidos; uma issue principal
continua aberta enquanto houver trabalho necessário em suas subissues.

## Revisar e integrar

Antes do merge, confira:

- se o comportamento e os critérios das issues foram atendidos;
- se os testes pertinentes passaram e verificam o resultado da alteração;
- se a documentação descreve o que está implementado;
- se não há mudanças independentes ou arquivos locais incluídos por engano;
- se as verificações de CI aplicáveis estão aprovadas.

Os workflows atuais filtram caminhos: uma mudança somente na Wiki pode não
iniciar pipelines de backend ou mobile. Diferencie uma verificação aprovada de
uma verificação que não foi executada.

Quando houver outro colaborador disponível, solicite revisão. Em trabalho
individual, faça a revisão do diff e dos critérios antes de integrar. Este guia
estabelece o processo esperado; configurações de proteção de branch e aprovações
obrigatórias são configurações separadas do GitHub.

Preserve commits que já contem uma sequência lógica. Se a branch tiver commits
intermediários de ajustes, um squash pode consolidar a entrega; nesse caso, a
mensagem resultante deve seguir Conventional Commits e a descrição da PR deve
manter os vínculos com as issues. Use os métodos de merge habilitados no repositório.

Depois da integração, inicie a próxima entrega a partir da `main` atualizada.
