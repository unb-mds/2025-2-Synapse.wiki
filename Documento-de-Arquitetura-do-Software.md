# Documentação de Arquitetura do Software: **NewsHub**
**Versão:** 1.0  

**Data:** 06/09/2025  

**Autores:** Arthur Parente, Arthur Sismene, Gustavo Cintra, Gustavo S. Rodrigues e Ítalo Alves.  

## 1. Visão Geral  
O objetivo principal deste sistema é ser uma **plataforma de notícias centralizadora e personalizada**, projetada para otimizar o tempo de usuários que precisam acompanhar informações de forma frequente e eficiente, como investidores, estudantes e jornalistas.

A principal finalidade é entregar um fluxo de **notícias e artigos altamente relevantes**, filtrados de acordo com as preferências e o comportamento de cada usuário. Funcionando como uma newsletter inteligente, a plataforma agrega conteúdo de diversas fontes gratuitas e o apresenta em formatos convenientes, como **resumos diários**, criando um ambiente de informação confortável e totalmente adaptado às necessidades individuais.

É crucial entender que a ferramenta atua como um **agregador e filtro**, e não como um substituto para as fontes de notícias originais ou para o jornalismo investigativo aprofundado.  

Este documento tem como finalidade servir como um guia para a equipe de desenvolvimento, garantindo que as decisões técnicas estejam alinhadas com os objetivos do negócio e os requisitos do projeto.  

### 1.2 Escopo da Arquitetura  

A arquitetura aqui descrita abrange os seguintes componentes principais:

- **Aplicação Web (Frontend):** Interface do usuário desenvolvida em React.js, onde as notícias são exibidas e as interações ocorrem. 
- **API de Backend:** Servidor desenvolvido em Flask (Python) que centraliza a lógica de negócio, autenticação e comunicação com outros serviços.
- **Banco de Dados:** Sistema de persistência (PostgreSQL ou MySQL) para armazenar artigos, dados de usuários e suas interações.
- **Sistema de Recomendação:** Módulo que processa os dados de interação para construir um perfil de interesse e personalizar o conteúdo.
- **Módulo de IA:** Componente responsável por integrar com uma API de LLM (ex: OpenAI, Gemini) para gerar resumos e agrupar artigos.  

### 1.3 Estilo Arquitetural
A estrutura do NewsHub foi dividida em duas partes principais que trabalham juntas, mas são independentes. A primeira é a interface visual que você vê e usa no navegador (chamada de Frontend). A segunda é o "cérebro" do sistema, que cuida de toda a lógica, dos dados e das recomendações nos bastidores (o Backend). Essa separação ajuda a manter o projeto organizado e facilita futuras atualizações em cada parte sem afetar a outra.

A escolha por essa abordagem se justifica por ser a maneira mais eficiente de desenvolver uma plataforma completa e personalizada como o NewsHub. Manter a parte visual e a lógica de negócio separadas permite que as equipes trabalhem em paralelo, agilizando o desenvolvimento. Além disso, começar com um backend único, mas bem organizado internamente em módulos (como recomendação, notícias. 
 

## 2. Estrutura de Pastas
A organização dos arquivos e diretórios do projeto seguirá a estrutura abaixo para garantir consistência e facilitar a localização de código e recursos.

### 2.1. Estrutura do Backend

/newshub
  * backend
    * app
      * __init__ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Inicializa o diretório 'app' como um pacote Python.
      * main.py &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Arquivo principal da aplicação Flask, contém as rotas e a lógica.

    * .dockerignore &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Especifica os arquivos a serem ignorados na construção da imagem Docker.
    * dockerfile &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Define os passos para construir a imagem Docker do backend.
    * requirements.txt &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; # Lista as dependências Python do projeto.


### 2.2 Estrutura do FontEnd  

/newshub
  * frontend
    * src
      * main.jsx &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Ponto de entrada principal da aplicação React.

    * .dockerignore &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Especifica os arquivos a serem ignorados na construção da imagem Docker.
    * dockerfile &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Define os passos para construir a imagem Docker do backend.
    * entrypoint.sh &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; # Script executado quando o container do frontend é iniciado.
    * index.html &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# O arquivo HTML base onde a aplicação React é renderizada.
    * package-lock.json &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; # Grava a versão exata de cada dependência instalada.
    * package-lock.json &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Grava a versão exata de cada dependência instalada.
    * package.json &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Define as dependências e scripts do projeto (npm/yarn).


### 2.3. Estrutura da Raiz do Projeto

/newshub

    * gitignore             # Arquivos e pastas ignorados pelo controle de versão Git.
    * docker-compose.yml    # Orquestra a inicialização e a rede dos serviços de backend e frontend.
    * LICENSE               # Arquivo de licença do software.
    * README.md             # Documentação inicial e instruções sobre o projeto.

## 3. Stack de Tecnologias

| Categoria | Tecnologia | Justificativa da Escolha |
| :--- | :--- | :--- |
| **Linguagem (Backend)** | Python | Ecossistema robusto para Machine Learning e desenvolvimento web rápido com Flask. |
| **Framework (Backend)** | Flask | Leve, flexível e ideal para a criação de APIs, permitindo um desenvolvimento ágil. |
| **Framework (Frontend)**| React.js | Excelente para criar interfaces de usuário dinâmicas e reativas. |
| **Banco de Dados** | PostgreSQL ou MySQL  | Bancos de dados relacionais poderosos e confiáveis para armazenar artigos e dados de interação. |
| **Machine Learning** | Pandas, Scikit-learn  | Bibliotecas padrão da indústria para manipulação de dados e construção de modelos de recomendação. |
| **Fonte de Dados** | API de Notícias (NewsAPI.org ou NewsAPI.ai)  | Permite coletar artigos de forma estruturada e eficiente. |
| **Serviço de IA** | API de LLM (ex: OpenAI GPT, Google Gemini)  | Utilizada para funcionalidades avançadas como geração de resumos e agrupamento de notícias. |
| **Containerização** | Docker  | Garante a paridade entre os ambientes de desenvolvimento e produção, simplificando o deploy. |



## 4. Requisitos não funcionais (RNFS)  

Os Requisitos Não-Funcionais definem os critérios de qualidade do sistema.  

- Desempenho: 
  - O tempo de resposta da API para exibição de notícias personalizadas deve ser inferior a 300ms, para garantir a fluidez da navegação em tempo real.
  - ?A aplicação deve suportar [?nº de usuários?] usuários concorrentes sem degradação significativa da performance.  ?

- Escabilidade:
  - ?  

- Disponibildade:  
  - ?  

- Segurança:
  - Todas as senhas devem ser armazenadas utilizando um algoritmo(qual?).
  - ?Comunicação com usuários?
  - ?Segurança da API?

- Manutenibilidade: 
  - O código seguirá os padrões de estilo PEP8 para Python e Prettier/ESLint para React.
  - A lógica de negócio deve ser bem documentada e coberta por testes unitários (cobertura mínima de 75%).


## 5. Contrato da API  
?  


## 6. Modelo de Dados  

O modelo de dados define a estrutura e o relacionamento entre as principais entidades do sistema.

### 6.1 Entidades Principais

- **Usuário (User):** Representa um usuário do sistema. Contém informações como nome, email e senha ("algoritmo de segurança da senha").
- **Interacao (Interaction):** Registra as ações de um usuário em um artigo (favoritar, salvar, etc.).
- **Artigo (Article):** Armazena as notícias coletadas da API externa

### 6.2 Diagrama Entidade-Relacionamento (DER)  

???  


## 7. Diagrama de Componentes  

???
