# Documentação de Arquitetura do Software: **Synapse**
**Versão:** 1.2  

**Data:** 02/12/2025  

**Autores:** Arthur Parente, Arthur Sismene, Diogo Alves, Gustavo Cintra, Gustavo Silva Rodrigues e Ítalo Alves.  

## 1. Visão Geral  
O objetivo principal deste sistema é ser uma **plataforma de notícias centralizadora e personalizada**, projetada para otimizar o tempo de usuários que precisam acompanhar informações de forma frequente e eficiente, como investidores, estudantes e jornalistas.

A principal finalidade é entregar um fluxo de **notícias e artigos altamente relevantes**, filtrados de acordo com as preferências e o comportamento de cada usuário. Funcionando como uma newsletter inteligente, a plataforma agrega conteúdo de diversas fontes gratuitas e o apresenta em formatos convenientes, como **resumos diários**, criando um ambiente de informação confortável e totalmente adaptado às necessidades individuais.

É crucial entender que a ferramenta atua como um **agregador e filtro**, e não como um substituto para as fontes de notícias originais ou para o jornalismo investigativo aprofundado.  

Este documento tem como finalidade servir como um guia para a equipe de desenvolvimento, garantindo que as decisões técnicas estejam alinhadas com os objetivos do negócio e os requisitos do projeto.  

### 1.2 Escopo da Arquitetura  

A arquitetura aqui descrita abrange os seguintes componentes principais:

- **Aplicação Web (Frontend):** Interface do usuário desenvolvida em React.js, onde as notícias são exibidas e as interações ocorrem. 
- **API de Backend:** Servidor desenvolvido em Flask (Python) que centraliza a lógica de negócio, autenticação e comunicação com outros serviços.
- **Banco de Dados:** Sistema de persistência (PostgreSQL) para armazenar artigos, dados de usuários e suas interações.
- **Sistema de Recomendação:** Módulo que processa os dados de interação para construir um perfil de interesse e personalizar o conteúdo.
- **Módulo de IA:** Componente responsável por integrar com uma API de LLM (Gemini) para gerar resumos e agrupar artigos.  

### 1.3 Estilo Arquitetural
A estrutura do Synapse foi dividida em duas partes principais que trabalham juntas, mas são independentes. A primeira é a interface visual que você vê e usa no navegador (chamada de Frontend). A segunda é o "cérebro" do sistema, que cuida de toda a lógica, dos dados e das recomendações nos bastidores (o Backend). Essa separação ajuda a manter o projeto organizado e facilita futuras atualizações em cada parte sem afetar a outra.

A escolha por essa abordagem se justifica por ser a maneira mais eficiente de desenvolver uma plataforma completa e personalizada como o Synapse. Manter a parte visual e a lógica de negócio separadas permite que as equipes trabalhem em paralelo, agilizando o desenvolvimento. Além disso, começar com um backend único, mas bem organizado internamente em módulos (como recomendaçôes, notícias). 
 

## 2. Estrutura de Pastas
A organização dos arquivos e diretórios do projeto seguirá a estrutura abaixo para garantir consistência e facilitar a localização de código e recursos.

### 2.1. Estrutura de Pastas
> ```
> 2025-2-Synapse/
> │
> ├── backend/ # Código da API (Servidor Flask)
> │ ├── app/ # Pacote principal da aplicação
> │ │ ├── controllers/ # Orquestradores: intermediam as Rotas e os Serviços (lógica de fluxo)
> │ │ | ├── news_controller.py
> │ │ | ├── news_source_controller.py
> │ │ | ├── topic_controller.py
> │ │ | └── user_controller.py
> │ │ ├── data/ # Armazenamento para dados locais ou arquivos gerados em tempo de execução
> │ │ | ├── .gitignore
> │ | | └── README.md
> │ │ ├── entities/ # Definições de schemas/DTOs para transporte de dados (desacoplados do banco)
> │ │ | ├── custom_topic_entity.py
> │ │ | ├── news_entity.py
> │ │ | ├── news_source_entity.py
> │ │ | ├── topic_entity.py
> │ │ | ├── user_entity.py
> │ │ | ├── user_preferred_custom_topics.py
> │ │ | ├── user_preferred_news_sources_entity.py
> │ │ | ├── user_providers.py
> │ │ | ├── user_read_history_entity.py
> │ │ | └── user_saved_news_entity.py
> │ │ ├── jobs/ # Scripts de tarefas em segundo plano (ex: coleta de notícias, envio de emails)
> │ │ | ├── __init__.py
> │ │ | ├── collect_news.py
> │ │ | └── send_newsletter.py
> │ │ ├── models/ # Modelos ORM (SQLAlchemy) que refletem as tabelas do banco de dados
> │ │ | ├── custom_topic.py
> │ │ | ├── exceptions.py
> │ │ | ├── news.py
> │ │ | ├── news_source.py
> │ │ | ├── topic.py
> │ │ | └── user.py
> │ │ ├── repositories/ # Camada de acesso a dados: abstrai as queries SQL do restante do código
> │ │ | ├── custom_topic_repository.py
> │ │ | ├── news_repository.py
> │ │ | ├── news_source_repository.py
> │ │ | ├── topic_repository.py
> │ │ | ├── user_news_source_repository.py
> │ │ | ├── user_preferred_custom_topic_repository.py
> │ │ | ├── user_read_history_repository.py
> │ │ | ├── user_repository.py
> │ │ | └── users_topics_repository.py
> │ │ ├── routes/ # Definição dos Endpoints HTTP (URLs) e métodos (GET, POST, etc.)
> │ │ | ├── news_routes.py
> │ │ | ├── news_source_routes.py
> │ │ | ├── topic_routes.py
> │ │ | └── user_routes.py
> │ │ ├── scripts/ # Scripts utilitários de manutenção ou configuração do sistema
> │ │ | └── .gitkeep
> │ │ ├── services/ # Regras de negócio principais (Core da aplicação: IA, Scraping, News)
> │ │ | ├── ai_service.py
> │ │ | ├── google_service.py
> │ │ | ├── keyword_generation_service.py
> │ │ | ├── mail_service.py
> │ │ | ├── news_collect_service.py
> │ │ | ├── news_service.py
> │ │ | ├── news_source_service.py
> │ │ | ├── newsletter_service.py
> │ │ | ├── scrape_service.py
> │ │ | ├── topic_service.py
> │ │ | ├── user_custom_topic_service.py
> │ │ | └── user_service.py
> │ │ ├── static/ # Arquivos estáticos servidos pelo backend (ex: especificações OpenAPI/Swagger)
> │ │ | └── openapi.yaml
> │ │ ├── utils/ # Ferramentas auxiliares e validações (Rate Limiter, validadores)
> │ │ | ├── api_rate_limiter.py
> │ │ | ├── image_url_validator.py
> │ │ | └── scraping_blacklist.py
> │ │ ├── __init__.py 
> │ │ ├── extensions.py 
> │ │ └── main.py 
> │ ├── docs/ # Documentação técnica interna (Manuais e guias de desenvolvimento)
> │ │ └── MANUAL_NEWS_COLLECTION.md
> │ ├── tests/ # Testes automatizados (Unitários e de Integração)
> │ │ ├── __init__.py
> │ │ ├── conftest.py
> │ │ ├── test_ai_service.py
> │ │ ├── test_collect_news.py
> │ │ ├── test_image_url_validator.py
> │ │ ├── test_mail_service.py
> │ │ ├── test_main.py
> │ │ ├── test_news.py
> │ │ ├── test_news_controller.py
> │ │ ├── test_news_models.py
> │ │ ├── test_news_repository.py
> │ │ ├── test_news_routes.py
> │ │ ├── test_news_service.py
> │ │ ├── test_news_source_controller.py
> │ │ ├── test_news_source_integration.py
> │ │ ├── test_news_source_repository.py
> │ │ ├── test_news_source_unit.py
> │ │ ├── test_newsletter_service.py
> │ │ ├── test_send_newsletter_job.py
> │ │ ├── test_topic_controller.py
> │ │ ├── test_topic_repository.py
> │ │ ├── test_topic_routes.py
> │ │ ├── test_topic_service.py
> │ │ ├── test_user.py
> │ │ ├── test_user_controller.py
> │ │ ├── test_user_custom_topic_service.py
> │ │ ├── test_user_news_source_repository.py
> │ │ ├── test_user_read_history_repository.py
> │ │ ├── test_user_repository.py
> │ │ ├── test_user_routes.py
> │ │ ├── test_user_service.py
> │ │ └── test_users_topics_repository.py
> │ ├── .coverage 
> │ ├── .dockerignore 
> │ ├── .crontab 
> │ ├── .dockerfile 
> │ ├── .dockerfile.cron  
> │ └── requirements.txt # Dependências (libs) do backend
> │
> ├── frontend/ # Código da Interface Web (React + Vite)
> │ ├── public/ # Arquivos estáticos públicos acessíveis na raiz (favicon, manifest, robots.txt)
> │ ├── src/    # Código-fonte da aplicação React
> │ │ ├── assets/ # Mídias importadas via código (Imagens, logos, estilos globais)
> │ │ | ├── news-placeholder-2.jpg
> │ │ | ├── news-placeholder-3.jpg
> │ │ | └── news-placeholder.jpg
> │ │ ├── components/ # Componentes visuais reutilizáveis (Botões, Cards, Modais)
> │ │ | ├── FeedPage/
> │ │ | | └── NewsCard.jsx
> │ │ | ├── NewsHistory/
> │ │ | | ├── HistoryNewsItem.jsx
> │ │ | | └── HistoryNewsSkeleton.jsx
> │ │ | ├── NewsPage/
> │ │ | | └── NewsPageSkeleton.jsx
> │ │ | ├── SavedNews/
> │ │ | | ├── RemoveConfirmationModal.jsx
> │ │ | | ├── RemoveSaveIcon.jsx
> │ │ | | ├── SavedNewsCard.jsx
> │ │ | | └── SavedNewsCardSkeleton.jsx
> │ │ | ├── AddSource.jsx/
> │ │ | ├── AnimatedPage.jsx
> │ │ | ├── ConfirmationModal.jsx
> │ │ | ├── DynamicHeader.jsx
> │ │ | ├── FormField.jsx
> │ │ | ├── H2Login.jsx
> │ │ | ├── PreferredTopics.jsx
> │ │ | ├── PrivateRoute.jsx
> │ │ | ├── ProfileCard.jsx
> │ │ | ├── PublicRoute.jsx
> │ │ | ├── ScrollToTop.jsx
> │ │ | └── ScrollToTopButton.jsx
> │ │ ├── hooks/ # Lógica de estado encapsulada e reutilizável (Custom React Hooks)
> │ │ | ├── useAuth.js
> │ │ | └── useInfiniteScroll.js
> │ │ ├── icons/ # Biblioteca de ícones (SVGs) utilizados na interface
> │ │ ├── layouts/ # Estruturas base das páginas (Cabeçalho + Conteúdo + Rodapé)
> │ │ | ├── AccountLayout.jsx
> │ │ | └── RootLayout.jsx
> │ │ ├── pages/ # Telas da aplicação (Roteamento: Login, Feed, Perfil)
> │ │ | ├── AboutPage.jsx
> │ │ | ├── AccountPage.jsx
> │ │ | ├── ChangePassword.jsx
> │ │ | ├── EditAccount.jsx
> │ │ | ├── FeedPage.jsx
> │ │ | ├── LoginPage.jsx
> │ │ | ├── NewsHistoryPage.jsx
> │ │ | ├── NewsPage.jsx
> │ │ | ├── NewsletterPage.jsx
> │ │ | ├── RegisterPage.jsx
> │ │ | └── SavedNewsPage.jsx
> │ │ ├── services/ # Integração com o Backend (Chamadas HTTP/Axios)
> │ │ | └── api.js
> │ │ ├── utils/ # Funções helpers (Formatação de data, validações simples)
> │ │ | └── dateUtils.jsx
> │ │ ├── index.css
> │ │ └── main.jsx
> | ├── .dockerignore
> | ├── .dockerfile
> | ├── index.html
> | ├── package-lock.json
> | ├── package.json
> | ├── postcss.config.js
> │ └──tailwind.config.js
> ├── spikes/poc_news_api/ # Provas de conceito (PoC) e experimentos isolados
> │ ├── README.md
> │ └── main.py
> ├── .env # Variáveis de ambiente
> ├── .env.example # Variáveis de ambiente
> ├── .gitignore
> ├── CHANGELOG.md
> ├── CODE_OF_CONDUCT.md
> ├── CONTRIBUTING.md
> ├── LICENSE
> ├── PULL_REQUEST_TEMPLATE.md
> ├── README.md
> ├── SISTEMA_COLETA_NOTICIAS.md
> ├── docker-compose.yml
> ├── package-lock.json
> └── package.json
> ```

## 3. Stack de Tecnologias

| Categoria | Tecnologia | Justificativa da Escolha |
| :--- | :--- | :--- |
| **Linguagem (Backend)** | Python | Ecossistema robusto para Machine Learning e desenvolvimento web rápido com Flask. |
| **Framework (Backend)** | Flask | Leve, flexível e ideal para a criação de APIs, permitindo um desenvolvimento ágil. |
| **Framework (Frontend)**| React.js | Excelente para criar interfaces de usuário dinâmicas e reativas. |
| **Banco de Dados** | PostgreSQL  | Bancos de dados relacionais poderosos e confiáveis para armazenar artigos e dados de interação. |
| **Fonte de Dados** | API de Notícias (Gnews API)  | Permite coletar artigos de forma estruturada e eficiente. |
| **Serviço de IA** | API de LLM (Google Gemini)  | Utilizada para funcionalidades avançadas como geração de resumos e agrupamento de notícias. |
| **Containerização** | Docker  | Garante a paridade entre os ambientes de desenvolvimento e produção, simplificando o deploy. |



## 4. Requisitos não funcionais (RNFS)  

Os Requisitos Não-Funcionais definem os critérios de qualidade do sistema.  

- Desempenho: 
  - O tempo de resposta da API para exibição de notícias personalizadas deve ser inferior a 300ms, para garantir a fluidez da navegação em tempo real.

- Escabilidade:
  - A arquitetura em contêineres (Docker) deve permitir a escalabilidade horizontal do backend, adicionando mais instâncias conforme a demanda de usuários aumenta. 

- Disponibildade: 
  - **Meta**: O sistema deve estar funcionando todos os dias. Interrupções curtas para atualizações ou manutenções são aceitáveis, desde que a plataforma não permaneça fora do ar por um dia inteiro. 

- Segurança:
  - **Gerenciamento de Segredos:** Configurações sensíveis, como chaves de API, tokens e credenciais de banco de dados, não serão salvas diretamente no código-fonte. Em vez disso, serão armazenadas em um arquivo de ambiente (.env) que fica fora do controle de versão (Git), evitando a exposição acidental de segredos no repositório.

- Manutenibilidade: 
  - O código seguirá os padrões de estilo PEP8 para Python e Prettier/ESLint para React.
  - A lógica de negócio deve ser bem documentada e coberta por testes unitários (cobertura mínima de 75%).


## 5. Contrato da API  

- **Agente de IA:** API de LLM (Google Gemini)
- **Fonte de Dados:** API de Notícias (GNews API) 


## 6. Modelo de Dados  

O modelo de dados define a estrutura e o relacionamento entre as principais entidades do sistema.

### 6.1 Entidades Principais

- **Usuário (User):** Representa um usuário do sistema. Contém informações como nome, email e senha.
- **Interacao (Interaction):** Registra as ações de um usuário em um artigo (favoritar, salvar, etc.).
- **Artigo (Article):** Armazena as notícias coletadas da API externa

## 7. Diagrama de C4 
### Nível 01 (context)
<img width="1300" height="725" alt="Image" src="https://github.com/user-attachments/assets/fa26753d-9d13-4a83-bd10-e56fdc00d533" />

### Nível 02 (container)
<img width="1300" height="725" alt="Image" src="https://github.com/user-attachments/assets/1275523e-35a1-4421-adee-2611d691af08" />

### Nível 03 (component)
<img width="1300" height="725" alt="Image" src="https://github.com/user-attachments/assets/532b355e-d543-4859-8ab2-cc24028ee2a9" />