# Documentação de Arquitetura do Software: **NewsHub**
**Versão:** 1.1  

**Data:** 25/10/2025  

**Autores:** Arthur Parente, Arthur Sismene, Diogo Alves, Gustavo Cintra, Gustavo S. Rodrigues e Ítalo Alves.  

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

### 2.1. Estrutura de Pastas
> ```
> newshub/
> │
> ├── backend/ # API em Flask
> │ ├── app/├── routes/ # Definição dos endpoints (controle das requisições)
> │ │ ├── controllers/ # Controla o fluxo de funcionamento do projeto
> │ │ ├── entities/ #Definição de relacionamentos entre as tabelas e configuracoes de banco de dados
> │ │ ├── routes/ # Definição dos endpoints (controle das requisições)
> │ │ ├── models/ # Entidades do banco de dados (SQLAlchemy)
> │ │ ├── services/ # Regras de negócio e lógica principal
> │ │ ├── repositories/ # Acesso e abstração do banco de dados
> │ │ ├── requests/ # Validação dos dados das requisições
> │ │ ├── utils/ # Funções auxiliares e integração de API's
> │ │ ├── config.py # Configurações do Flask e leitura do .env
> │ ├── tests/ # Testes unitários
> │ └── requirements.txt # Dependências (libs) do backend
> │
> ├── frontend/ # Telas de interface e estilização
> │
> ├── ml/ # Algoritmos de Machine Learning
> │
> ├── scripts/ # Scripts auxiliares e crons
> │
> ├── .env # Variáveis de ambiente
> ├── docker-compose.yml
> ├── README.md
> └── Makefile
> ```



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

- Escabilidade:
  - A arquitetura em contêineres (Docker) deve permitir a escalabilidade horizontal do backend, adicionando mais instâncias conforme a demanda de usuários aumenta. 

- Disponibildade: 
  - **Meta**: O sistema deve estar funcionando todos os dias. Interrupções curtas para atualizações ou manutenções são aceitáveis, desde que a plataforma não permaneça fora do ar por um dia inteiro. 

- Segurança:
  - Todas as senhas devem ser armazenadas utilizando um algoritmo(qual?).
  - **Gerenciamento de Segredos:** Configurações sensíveis, como chaves de API, tokens e credenciais de banco de dados, não serão salvas diretamente no código-fonte. Em vez disso, serão armazenadas em um arquivo de ambiente (.env) que fica fora do controle de versão (Git), evitando a exposição acidental de segredos no repositório.

- Manutenibilidade: 
  - O código seguirá os padrões de estilo PEP8 para Python e Prettier/ESLint para React.
  - A lógica de negócio deve ser bem documentada e coberta por testes unitários (cobertura mínima de 75%).


## 5. Contrato da API  

aguardando escolhas da API
- **Agente de IA:** API de LLM (ex: OpenAI GPT, Google Gemini)
- **Fonte de Dados:** API de Notícias (NewsAPI.org ou NewsAPI.ai) 


## 6. Modelo de Dados  

O modelo de dados define a estrutura e o relacionamento entre as principais entidades do sistema.

### 6.1 Entidades Principais

- **Usuário (User):** Representa um usuário do sistema. Contém informações como nome, email e senha ("algoritmo de segurança da senha").
- **Interacao (Interaction):** Registra as ações de um usuário em um artigo (favoritar, salvar, etc.).
- **Artigo (Article):** Armazena as notícias coletadas da API externa

### 6.2 Diagrama Entidade-Relacionamento (DER)  

Arguando estruturação do projeto...  


## 7. Diagrama de C4 
### Nível 01 (context)
<img width="1219" height="757" alt="Image" src="https://github.com/user-attachments/assets/fa26753d-9d13-4a83-bd10-e56fdc00d533" />

### Nível 02 (container)
<img width="1310" height="766" alt="Image" src="https://github.com/user-attachments/assets/1275523e-35a1-4421-adee-2611d691af08" />

### Nível 03 (component)
<img width="1446" height="813" alt="Image" src="https://github.com/user-attachments/assets/532b355e-d543-4859-8ab2-cc24028ee2a9" />
