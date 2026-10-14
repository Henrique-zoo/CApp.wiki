# Wiki do CApp

Esta Wiki reúne as orientações para desenvolver e contribuir com o CApp,
monorepo que contém o backend Rust, o aplicativo Flutter e as especificações
comportamentais compartilhadas.

## Por onde começar

1. Prepare o [ambiente de desenvolvimento](Ambiente-de-desenvolvimento).
2. Consulte as [convenções de commits](Conven%C3%A7%C3%B5es-de-commits) e o fluxo de
   [branches e pull requests](Branches-e-pull-requests).
3. Siga os [padrões de código e documentação](Padr%C3%B5es-de-c%C3%B3digo-e-documenta%C3%A7%C3%A3o).
4. Valide a entrega conforme o guia de [testes e BDD](Testes-e-BDD).

## Onde encontrar cada informação

| Informação | Local de referência |
|---|---|
| Visão geral, componentes e organização do monorepo | [README do projeto](https://github.com/Henrique-zoo/CApp/blob/main/README.md) |
| Arquitetura, configuração e execução do backend | [README do backend](https://github.com/Henrique-zoo/CApp/blob/main/backend/README.md) |
| Processo de contribuição e padrões da equipe | Páginas desta Wiki |
| Contratos de módulos, tipos e funções | Rustdocs e comentários de documentação junto ao código |
| Comportamentos esperados do produto | [Especificações compartilhadas](https://github.com/Henrique-zoo/CApp/tree/main/features) |
| Escopo, critérios de conclusão e planejamento | [Issues](https://github.com/Henrique-zoo/CApp/issues) e [milestones](https://github.com/Henrique-zoo/CApp/milestones) |
| Verificações automatizadas | [Workflows](https://github.com/Henrique-zoo/CApp/tree/main/.github/workflows) e [execuções da CI](https://github.com/Henrique-zoo/CApp/actions) |

Os links para arquivos apontam para `main`. Para consultar uma alteração ainda
em revisão, selecione a branch da respectiva PR no repositório.

## Manutenção da documentação

Atualize os guias quando uma alteração modificar comandos, convenções ou o fluxo
de contribuição. Documente o comportamento disponível e identifique claramente
estruturas reservadas para implementação futura.

Mantenha instruções operacionais próximas do código e use links para consultá-las
na Wiki. As issues representam o escopo completo do projeto; a conclusão da
infraestrutura inicial não significa que as funcionalidades do produto estejam
implementadas.
