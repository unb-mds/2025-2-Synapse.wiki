### Modelo Padrão de História de Usuário

A seguir, um exemplo que servirá como nosso padrão ouro para a escrita de HUs.

> ### HU001.1 - Visualização e Filtragem de Notícias
>
> **Épico:** 001 - Consumo de Notícias
>
> #### 1. Entendendo o Problema
>
> **Persona**
> Ana, uma profissional de marketing ocupada.
>
> **Cenário do Usuário (Dor)**
> Ana precisa se manter atualizada sobre tecnologia e negócios para o seu trabalho. Todas as manhãs, ela perde tempo abrindo várias abas de diferentes portais de notícias, se distraindo com anúncios e artigos irrelevantes. Ela gostaria de ter um único lugar onde pudesse ver rapidamente apenas as notícias que importam para suas áreas de interesse, de forma limpa e organizada.
>
> #### 2. História de Usuário
>
> **Como uma** usuária logada,
> **Quero** visualizar e filtrar uma lista de notícias baseada nas minhas preferências,
> **Para** me manter informada de forma rápida e focada, sem precisar visitar múltiplos sites.
>
> #### 3. Critérios de Aceitação
>
> * **Dado que** a usuária está na tela principal de notícias ("Meu Feed"),
>     **Quando** a página carrega,
>     **Então** o sistema deve exibir uma lista de notícias relevantes, ordenadas da mais recente para a mais antiga.
>
> * **Dado que** a usuária está visualizando o feed de notícias,
>     **Quando** ela observa a lista,
>     **Então** cada item da lista deve exibir no mínimo uma imagem, o título, a fonte e a data de publicação da notícia.
>
> * **Dado que** a usuária deseja focar em um tópico específico,
>     **Quando** ela utiliza o filtro de categorias (ex: seleciona "Tecnologia"),
>     **Então** a lista de notícias deve ser atualizada em tempo real, exibindo apenas os artigos daquela categoria.
>
> * **Dado que** a usuária está buscando por um termo,
>     **Quando** ela digita na barra de busca e confirma a pesquisa,
>     **Então** a lista deve ser atualizada para mostrar apenas as notícias que contêm o termo pesquisado no título ou na descrição.
>
> * **Dado que** a lista de notícias está sendo atualizada (após um filtro ou busca),
>     **Quando** o sistema está processando a requisição,
>     **Então** um indicador de carregamento (loading spinner) deve ser visível para a usuária.
>
> * **Dado que** um filtro ou busca não retorna nenhum resultado,
>     **Quando** a lista de notícias é atualizada,
>     **Então** o sistema deve exibir uma mensagem amigável, como "Nenhuma notícia encontrada para os seus critérios."
