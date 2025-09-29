# Requisitos Funcionais - Synapse

## Introdução
Este documento detalha os Requisitos Funcionais (RFs) para o sistema Synapse, organizados por épicos.

---

## Épico 001: Autenticação & Cadastro
*Foco: Permitir que os usuários criem e acessem suas contas de forma segura.*

| ID | Requisito Funcional |
| :--- | :--- |
| **HU001.1** | Cadastro de Usuário com E-mail e Senha |
| **HU001.2** | Autenticação de Usuário com E-mail e Senha |
| **HU001.4** | Autenticação com Google (Login Social) |
| **HU001.5** | Login sem senha (Magic Login) |

---

## Épico 002: Consumo de Notícias
*Foco: A experiência principal do usuário ao visualizar e interagir com o conteúdo.*

| ID | Requisito Funcional |
| :--- | :--- |
| **TT002.1** | (Técnico) Coleta Automatizada de Notícias via Job |
| **HU002.1** | Visualização do Feed Principal de Notícias |
| **HU002.10**| Ler o conteúdo completo de uma notícia dentro da plataforma |
| **HU002.8** | Favoritar / Salvar uma Notícia para ler depois |
| **HU002.3** | Filtros Avançados no Feed (por data, etc.) |
| **HU002.2** | Aba "Recomendados" com base no comportamento do usuário |
| **TT002.2**| (Técnico) Salvar comportamento do usuário para o sistema de recomendação |
| **HU002.9** | Interação "Não Tenho Interesse" em uma Notícia |
| **HU002.5** | Resumo do Dia com IA (por tópico) |
| **HU002.6** | Visualizar Notícias Agrupadas por Fonte |
| **HU002.4** | Seção de Notícias "Quentes" (Hot News) |
| **HU002.7** | Notícias por Localização |

---

## Épico 003: Perfil e Preferências
*Foco: Permitir que o usuário visualize e gerencie suas informações e personalize sua experiência.*

| ID | Requisito Funcional |
| :--- | :--- |
| **HU003.1** | Visualizar a Página de Perfil ("Minha Conta") |
| **HU003.5** | Seleção Inicial de Interesses (Tópicos) no Onboarding |
| **HU003.6** | Editar Informações da Conta (Nome, Data de Nascimento) |
| **HU003.7** | Alterar Senha |
| **HU003.8** | Gerenciar Tópicos Preferidos (Adicionar/Remover) |
| **HU003.9** | Gerenciar Fontes de Notícias Preferidas (Adicionar/Remover) |
| **HU003.4** | Logout de Usuário |
| **HU003.2** | Visualizar Página de Notícias Favoritas |
| **HU003.3** | Histórico de Notícias Lidas |

---

## Épico 004: Newsletter
*Foco: A funcionalidade de envio de e-mails personalizados para o usuário.*

| ID | Requisito Funcional |
| :--- | :--- |
| **HU004.1** | Envio da Newsletter Diária com base nos interesses |
| **HU004.5** | Habilitar/Desabilitar Recebimento da Newsletter |
| **HU004.2** | Seleção de Interesses específica para a Newsletter |
| **HU004.3** | Sistema de Feedback sobre Notícias da Newsletter |
| **HU004.4** | Personalização do Prompt de Resumo da IA para a Newsletter |