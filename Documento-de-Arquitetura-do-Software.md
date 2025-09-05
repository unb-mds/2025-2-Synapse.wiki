# Documentação de Arquitetura do Software: **NewsHub**
**Versão:** 1.0  

**Data:** 06/09/2025  

**Autores:** Arthur Parente, Arthur Sismene, Gustavo Cintra, Gustavo S. Rodrigues e Ítalo Alves.  

## 1. Visão Geral  
Este documento descreve a arquitetura de software para o projeto NewsHub. O objetivo principal deste sistema é ser uma **plataforma de notícias centralizadora e personalizada**, projetada para otimizar o tempo de usuários que precisam acompanhar informações de forma frequente e eficiente, como investidores, estudantes e jornalistas.

A principal finalidade é entregar um fluxo de **notícias e artigos altamente relevantes**, filtrados de acordo com as preferências e o comportamento de cada usuário. Funcionando como uma newsletter inteligente, a plataforma agrega conteúdo de diversas fontes gratuitas e o apresenta em formatos convenientes, como **resumos diários**, criando um ambiente de informação confortável e totalmente adaptado às necessidades individuais.

É crucial entender que a ferramenta atua como um **agregador e filtro**, e não como um substituto para as fontes de notícias originais ou para o jornalismo investigativo aprofundado.].  

Este documento tem como finalidade servir como um guia para a equipe de desenvolvimento, garantindo que as decisões técnicas estejam alinhadas com os objetivos do negócio e os requisitos do projeto.  

### 1.2 Escopo da Arquitetura  

A arquitetura aqui descrita abrange os seguintes componentes principais:

- {componentes de alto nível1} 
- {componentes de alto nível2} 
- .
- .
- {componentes de alto níveln}  

### 1.3 Estilo Arquitetural
O NewsHub seguirá uma arquitetura de [...].

[Justificação da escolha de arquitetura ...].  

## 2. Estrutura de Pastas
A organização dos arquivos e diretórios do projeto seguirá a estrutura abaixo para garantir consistência e facilitar a localização de código e recursos.

### 2.1. Estrutura do Backend

{estruturas das pastas...}

### 2.2 Estrutura do FontEnd  


## 3. Stack de Tecnologias

{tabela das tecnologias utiilizadas (Categoria, Tecnologias, Versão/Padrão e Justificativa da Escolha)}  


## 4. Requisitos não funcionais (RNFS)  

Os Requisitos Não-Funcionais definem os critérios de qualidade do sistema.  

- Desempenho: 
  - O tempo de resposta médio das requisições da API deve ser inferior a [?tempo?] sob carga normal.
  - A aplicação deve suportar [?nº de usuários?] usuários concorrentes sem degradação significativa da performance.  

- Escabilidade:
  - ?  

- Disponibildade:  
  - ?  

- Segurança:
  - Todas as senhas devem ser armazenadas utilizando um algoritmo(qual?).
  - Comunicação com usuários?
  - Segurança da API?

- Manutenibilidade: 
  - O código deve seguir os padrões de estilo definidos para a linguagem ?
  - A cobertura de testes unitários deve ser de no mínimo [quantos por cento%].


## 5. Contrato da API  
?  


## 6. Modelo de Dados  

O modelo de dados define a estrutura e o relacionamento entre as principais entidades do sistema.

### 6.1 Entidades Principais

- **Usuário (User):** Representa um usuário do sistema. Contém informações como nome, email e senha ("algoritmo de segurança da senha").
- [entidade e sua descrição]
- [entidade e sua descrição]
- [entidade e sua descrição]

### 6.2 Diagrama Entidade-Relacionamento (DER)  

O diagrama abaixo ilustra o relacionamento entre as entidades do banco de dados.  

[diagrama de Entidade-Relacionamento]  


## 7. Diagrama de Componentes  

O Diagrama de Componentes descreve como os diferentes módulos do sistema estão organizados e como eles interagem entre si.  

[Diagrama de Componentes]

Este diagrama ilustra uma arquitetura web padrão de 3 camadas para o NewsHub

Web (Frontend): Componente responsável pela interface do usuário, construído em [tecnologia]. Ele se comunica com a API Backend.

API (Backend): Componente que contém a lógica de site.

Banco de Dados: Componente responsável pela persistência dos dados.

Serviço de Autenticação: Um serviço externo ou interno que gerencia a autenticação e autorização dos usuários.

