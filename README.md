<div align="center">

# Movie Database

**Um catálogo de séries de TV no bolso: mais de 65 mil títulos, com temporadas e episódios.**

🇧🇷 Português · [🇺🇸 English](README.en.md)

[Portfólio](https://kiwizitos.vercel.app)

![Tipo](https://img.shields.io/badge/projeto-de%20estudo-9B9B9B?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Android-3DDC84?style=flat-square)
![Status](https://img.shields.io/badge/status-concluído%20(2022)-6FCF97?style=flat-square)

<img src="images/Home.png" width="220" alt="Tela inicial com a lista de séries">
<img src="images/Showpage.png" width="220" alt="Página de uma série com temporadas">
<img src="images/Episodepage.png" width="220" alt="Página de um episódio">

</div>

> [!NOTE]
> **Projeto de estudo.** Feito em 2022 durante um programa de estágio, para praticar a arquitetura de um app Android. Não é um produto em uso e não recebe atualizações.

## O que é

Um aplicativo Android para explorar séries de TV. Ele mostra uma lista com mais de 65 mil séries, e você pode abrir qualquer uma para ver as temporadas, a lista de episódios e os detalhes de cada episódio. Os dados vêm do [TVMaze](https://www.tvmaze.com/api), uma base pública e gratuita de informações sobre TV.

O projeto foi feito durante um programa de estágio, em 2022, para praticar a organização de um app Android profissional.

## O que dá pra fazer

- **Navegar** pela lista de séries na tela inicial.
- **Buscar** uma série pelo nome.
- **Abrir uma série** e ver as temporadas e os episódios.
- **Abrir um episódio** e ler o resumo.

## Status

Concluído. É um projeto de estudo de 2022 e não recebe mais atualizações.

## Como foi feito

O app é nativo, em **Kotlin**, com telas montadas em XML (o padrão antes do Jetpack Compose). O código é dividido por funcionalidade (`home`, `detail`, `episodeDetail`), e cada uma separa dados, regras e telas.

| Parte | Tecnologia |
| --- | --- |
| Linguagem | Kotlin |
| Organização do código | Clean Architecture + MVVM |
| Telas | XML com View Binding, Jetpack Navigation (Safe Args) |
| Comunicação com a API | Retrofit + Moshi, Coroutines e Flow |
| Imagens | Coil |

### Endpoints do TVMaze usados

| Endpoint | Para quê |
| --- | --- |
| `/shows?page=:num` | Lista da tela inicial (249 séries por página) |
| `/search/shows?q=:query` | Busca |
| `/shows/:id` | Dados de uma série |
| `/shows/:id/seasons` | Temporadas |
| `/seasons/:id/episodes` | Episódios de uma temporada |

## Rodar no seu computador

Abra o projeto no Android Studio e rode num emulador ou aparelho com Android 6.0 ou mais recente. Não precisa de chave de API.

## Licença

Código sob a [licença MIT](LICENSE): pode ser estudado, copiado e reaproveitado, desde que o aviso de autoria seja mantido.

---

<sub>Feito por **Matheus Pinheiro** ([@kiwizitos](https://github.com/kiwizitos)) · [Portfólio](https://kiwizitos.vercel.app) · [LinkedIn](https://linkedin.com/in/kiwizitos)</sub>
