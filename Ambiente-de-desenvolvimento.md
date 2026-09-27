# Ambiente de desenvolvimento

Este guia apresenta os requisitos para começar a trabalhar no CApp. A execução
local do backend e do aplicativo pode ser feita separadamente.

## Ferramentas e versões

| Ferramenta | Referência do projeto |
|---|---|
| Git | Clonagem, branches e commits |
| Rust e Cargo | Canal `stable`, com suporte à edição Rust 2024 |
| rustfmt e Clippy | Componentes do toolchain Rust usados na CI |
| Docker e Compose | Daemon acessível pelo terminal; Compose v2, com `docker compose` |
| PostgreSQL | Imagem `postgres:17-alpine`, obtida pelo Compose e pelo Testcontainers |
| Flutter | `3.47.4`, canal `stable`, conforme o workflow mobile |
| Dart | SDK fornecido pelo Flutter; o manifesto exige `^3.13.3` |
| Java | JDK 17; a CI usa Temurin |
| Android | Android SDK e emulador ou dispositivo, configurados pelo Android Studio |

As referências de versão ficam nos workflows de
[backend](https://github.com/Henrique-zoo/CApp/blob/main/.github/workflows/backend.yml)
e [mobile](https://github.com/Henrique-zoo/CApp/blob/main/.github/workflows/mobile.yml),
nos manifestos e no [Compose](https://github.com/Henrique-zoo/CApp/blob/main/compose.yaml).
O backend acompanha o canal `stable`, sem uma versão exata fixada. Os lockfiles
fixam dependências das aplicações, mas não fixam esse toolchain nem o conteúdo
futuro das tags de imagens.

No Windows, siga a organização descrita no
[README](https://github.com/Henrique-zoo/CApp/blob/main/README.md#desenvolvimento-do-backend):
backend e Docker pelo WSL 2; Flutter e ferramentas Android pelo Windows.
No Linux, use as ferramentas nativas. Compilação e testes nativos de iOS exigem
macOS e Xcode.

Instale as ferramentas pelas instruções oficiais de
[Rust](https://www.rust-lang.org/tools/install),
[Docker](https://docs.docker.com/get-started/get-docker/) e
[Flutter](https://docs.flutter.dev/install), conforme seu sistema operacional.
Para compilar Rust no host, disponibilize também o compilador e o linker exigidos
pela instalação do toolchain no sistema escolhido.

## Obter o projeto

No terminal do ambiente em que desenvolverá o componente:

```bash
git clone https://github.com/Henrique-zoo/CApp.git
cd CApp
```

Use `backend/Cargo.lock` e `mobile/pubspec.lock` versionados. Atualize dependências
intencionalmente, junto dos manifestos e lockfiles afetados.

## Backend e PostgreSQL

Siga o [guia de desenvolvimento do backend](https://github.com/Henrique-zoo/CApp/blob/main/backend/README.md#desenvolvimento).
Ele contém os pré-requisitos, os comandos para iniciar ambos os serviços pelo
Compose e a alternativa de executar o backend com Cargo.

A [seção de configuração](https://github.com/Henrique-zoo/CApp/blob/main/backend/README.md#configuração)
explica o `.env` opcional, as portas e a conexão PostgreSQL. O processo iniciado
com Cargo precisa receber `DATABASE_URL` no ambiente; atualmente ele não carrega
um arquivo `.env` automaticamente.

A preparação está concluída quando o backend inicia, `/health` retorna HTTP 200
e `/ready` retorna HTTP 200 com o PostgreSQL disponível. O guia também contém os
comandos para consultar o banco e encerrar os serviços preservando os dados.

Para desenvolver e testar Rust no host, confira as ferramentas:

```bash
rustc --version
cargo --version
rustup component add rustfmt clippy
docker version
docker compose version
docker info
```

O Compose é o ambiente local. O procedimento de deploy e o fluxo de migrations
precisam de configuração própria; iniciar os containers não substitui essas
entregas.

## Aplicativo Flutter

Instale a versão de Flutter indicada acima e configure Android SDK, JDK e
emulador ou dispositivo. No terminal em que o Flutter está instalado:

```bash
flutter --version
java -version
flutter doctor -v
flutter doctor --android-licenses
flutter devices
```

Resolva os itens de `flutter doctor` relacionados à plataforma que pretende
executar. O comando de licenças é interativo; leia e aceite os termos aplicáveis
para usar o SDK Android.

Na raiz do monorepo, obtenha as dependências e execute o aplicativo:

```bash
cd mobile
flutter pub get --enforce-lockfile
flutter run
```

Com mais de um dispositivo disponível, selecione o destino solicitado pelo
Flutter ou use `flutter run -d ID_DO_DISPOSITIVO`, substituindo o identificador
pelo valor exibido em `flutter devices`.

O pacote Android é `br.com.capp`, definido em
[`android/app/build.gradle.kts`](https://github.com/Henrique-zoo/CApp/blob/main/mobile/android/app/build.gradle.kts).
A entrada atual ainda é o aplicativo inicial do Flutter: não inicializa Firebase
nem consome a API. Essas integrações deverão trazer suas instruções de
configuração quando forem implementadas.

## Validar o ambiente

Execute as verificações do componente em que trabalhará conforme
[Testes e BDD](Testes-e-BDD). O backend precisa de Docker para suas suítes com
PostgreSQL descartável; os testes Flutter existentes não dependem do Compose.

Ao atualizar ferramentas, ajuste este guia e o workflow correspondente na mesma
entrega. Credenciais pessoais e arquivos `.env` locais permanecem fora do Git;
exemplos versionados devem usar valores destinados ao desenvolvimento.
