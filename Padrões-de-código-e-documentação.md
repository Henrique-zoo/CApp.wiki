# Padrões de código e documentação

O código deve expressar as regras do produto com responsabilidades claras.
Use identificadores em inglês e documentação explicativa em português, mantendo
os termos de domínio consistentes com as especificações funcionais.

## Backend Rust

Siga a organização descrita no
[README do backend](https://github.com/Henrique-zoo/CApp/blob/main/backend/README.md#separação-de-responsabilidades):
`domain` concentra regras, `application` coordena casos de uso,
`infrastructure` implementa persistência e integrações, e `api` trata HTTP.
As regras de domínio devem permanecer independentes de Axum e SQLx.

Prefira tipos e funções simples. Introduza traits e abstrações quando houver um
contrato relevante a separar, sem criar camadas apenas para encaminhar chamadas.
O `AppState` atual contém diretamente `PgPool`; não exige um getter nem outro
`Arc` para compartilhar esse pool.

Mantenha consultas parametrizadas junto da implementação de persistência.
Use constraints do PostgreSQL para integridade e transações para operações que
precisam ser atômicas. Regras de negócio ficam no backend; funções no banco devem
ter uma necessidade concreta que justifique sua manutenção.

Trate falhas esperadas com `Result` e propague contexto suficiente para diagnóstico.
Evite `unwrap` e `expect` em fluxos de requisição sujeitos a erros externos.
Nos testes, uma asserção ou `expect` com mensagem pode representar uma precondição
necessária ao cenário. Registre eventos úteis com `tracing`, sem expor senhas ou tokens.

Use rustfmt e Clippy. Módulos reservados devem declarar explicitamente seu estado
na documentação, sem anunciar funcionalidades como implementadas.

## Aplicativo Flutter

Siga as convenções do Dart, a formatação de `dart format` e os lints configurados
em [`analysis_options.yaml`](https://github.com/Henrique-zoo/CApp/blob/main/mobile/analysis_options.yaml).
Separe apresentação, estado e acesso à API conforme as funcionalidades forem
implementadas. Os widgets devem expressar a interface; operações externas e
regras compartilhadas precisam de responsabilidades próprias.

Modele estados de carregamento, sucesso e erro quando uma operação os exigir.
Validações de interface ajudam o usuário, enquanto as regras e permissões
continuam sendo verificadas pelo backend.

## Documentação junto do código

A documentação faz parte da implementação e acompanha mudanças de contrato na
mesma PR, inclusive em utilitários e infraestrutura de testes.

No Rust, documente crates e módulos com `//!`, e itens com `///`. Cubra a API
pública e os itens internos relevantes à manutenção: responsabilidades,
invariantes, erros, efeitos e ciclo de vida dos recursos. Exemplos devem ajudar
a usar o contrato e permanecer compiláveis quando possível. Essa organização
segue o [Rustdoc Book](https://doc.rust-lang.org/rustdoc/how-to-write-documentation.html).

As convenções detalhadas, seções adotadas e comandos para gerar e validar
Rustdocs ficam na
[documentação Rust do backend](https://github.com/Henrique-zoo/CApp/blob/main/backend/README.md#documentação-rust).

No Dart, use `///` para documentar APIs públicas e contratos relevantes de
componentes, estado e serviços. Explique entradas, resultados e restrições quando
não forem evidentes, seguindo o
[Effective Dart](https://dart.dev/effective-dart/documentation).

Comentários comuns explicam decisões e condições que o código sozinho não deixa
claras. Evite narrar instruções ou repetir nomes de parâmetros. Documentação
completa significa contratos compreensíveis e atualizados, inclusive nas partes
internas relevantes.

## Documentação do projeto

Use os READMEs para instalação, configuração e operação; a Wiki para convenções
e processo; as issues para escopo e critérios. Registre decisões arquiteturais
junto da documentação do componente afetado, com contexto e consequências.

Ao alterar configurações, atualize exemplos e instruções correspondentes.
Revise os links e os comandos dos guias modificados. As verificações de código,
documentação e comportamento estão em [Testes e BDD](Testes-e-BDD).
