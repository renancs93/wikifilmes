# WikiFilmes

Aplicativo Android em Kotlin para pesquisar filmes usando a OMDb API. A busca retorna uma lista de resultados e a tela inicial permite buscar um filme pelo título para exibir seus detalhes.

## Stack

- Kotlin 1.3.30
- Android (compileSdk/targetSdk 28, minSdk 19)
- Retrofit 2.5.0 + Gson para consumo da OMDb API
- OkHttp com interceptador que adiciona a chave da API às requisições
- Picasso para carregamento das imagens de pôster
- Anko e AndroidX/Support (appcompat 28.0.0)

## Estrutura

- `app/src/main/java/br/edu/ifsp/scl/wikifilmessdm/`
  - `MainActivity.kt` — atividade principal e navegação por drawer
  - `Fragments/` — `HomeFragment` (detalhe por título), `SearchFragment` (lista de resultados) e `DetailsFragment`
  - `Service/` — cliente Retrofit (`Omdb`) e endpoints da OMDb API (`EndpointsApi`)
  - `Models/` — modelos de filme e avaliação
  - `Adapter/` — adapter da lista de filmes
  - `Constants.kt` — URL base da OMDb API e configuração da chave de acesso

## Como rodar

Pré-requisitos: Android Studio/JDK compatíveis com o Android Gradle Plugin 3.4.0 usado pelo projeto, Android SDK 28 e conexão com a internet para consultar a OMDb API.

1. Abra o projeto na raiz do repositório no Android Studio.
2. Ajuste a chave da OMDb API em `Constants.kt` (`API_KEY_OMDB`), sem versionar valores reais além dos já existentes no projeto.
3. Execute o módulo `app` em um emulador/dispositivo ou rode:

```bash
./gradlew assembleDebug
```

Os repositórios Maven usados pelo build são `google()` e `jcenter()`, conforme os arquivos Gradle do projeto.
