# Requisitos Não-Funcionais (RNFs) - Synapse

## 1. Introdução
Este documento detalha os Requisitos Não-Funcionais (RNFs) para o sistema Synapse. Os RNFs definem os critérios de qualidade, restrições e atributos operacionais do sistema, garantindo que ele não apenas funcione, mas que funcione bem. Eles se aplicam a todo o sistema, a menos que especificado de outra forma.

## 2. Requisitos de Desempenho
O sistema deve ser rápido e responsivo para proporcionar uma experiência de usuário fluida.

| ID | Requisito | Métrica | Justificativa |
| :--- | :--- | :--- | :--- |
| RNF-01 | **Tempo de Resposta da API** | 95% das requisições `GET` para endpoints de leitura (ex: feed de notícias, perfil) devem ser concluídas em **menos de 500ms**. | Garante que a interface do usuário não fique "travada" esperando por dados, proporcionando uma navegação ágil. |
| RNF-02 | **Carregamento da Página Principal** | O carregamento inicial da página do feed de notícias deve ser concluído em **menos de 3 segundos** em uma conexão de internet de banda larga. | A primeira impressão é crucial. Um carregamento rápido reduz a taxa de rejeição de usuários. |
| RNF-03 | **Execução do Job de Coleta** | O job diário de coleta e scraping de notícias deve ser concluído em **menos de 1 hora** para não sobrecarregar os recursos do servidor. | Garante que a coleta de dados seja eficiente e não impacte o desempenho do sistema para os usuários durante sua execução. |
| RNF-04 | **Chamadas para a IA** | O tempo de resposta para a sumarização de um artigo pela IA (quando implementado) não deve exceder **10 segundos**. | Garante que o usuário não espere muito tempo por um resumo gerado sob demanda. |

## 3. Requisitos de Segurança
O sistema deve proteger os dados dos usuários e garantir a integridade da plataforma.

| ID | Requisito | Métrica | Justificativa |
| :--- | :--- | :--- | :--- |
| RNF-05 | **Armazenamento de Senhas** | Todas as senhas de usuários devem ser armazenadas no banco de dados utilizando um algoritmo de hashing forte e com sal (ex: **bcrypt**). | Protege as credenciais dos usuários mesmo em caso de uma violação de dados. |
| RNF-06 | **Autenticação de API** | Todos os endpoints que acessam ou modificam dados de um usuário devem ser protegidos e exigir um token de autenticação válido (**JWT**). | Impede o acesso não autorizado a informações privadas do usuário. |
| RNF-07 | **Comunicação Segura** | Toda a comunicação entre o cliente (navegador) e o servidor deve ser feita exclusivamente via **HTTPS**. | Criptografa os dados em trânsito, protegendo contra ataques de interceptação (man-in-the-middle). |
| RNF-08 | **Proteção de Chaves de API**| As chaves de serviços externos (GNews API, API de IA) devem ser gerenciadas como variáveis de ambiente e **nunca** devem ser expostas no código do front-end. | Protege o acesso a serviços pagos e evita o uso indevido das chaves do projeto. |

## 4. Requisitos de Usabilidade
A interface deve ser intuitiva, acessível e consistente.

| ID | Requisito | Métrica | Justificativa |
| :--- | :--- | :--- | :--- |
| RNF-09 | **Responsividade** | A interface do usuário deve ser totalmente responsiva, adaptando-se a três tamanhos de tela principais: **Desktop, Tablet e Smartphone**. | Garante uma boa experiência de usuário, independentemente do dispositivo utilizado para acessar a plataforma. |
| RNF-10 | **Compatibilidade com Navegadores** | O sistema deve ser totalmente funcional nas **duas últimas versões estáveis** dos navegadores Google Chrome, Mozilla Firefox e Safari. | Garante que a grande maioria dos usuários consiga utilizar o sistema sem problemas de compatibilidade. |
| RNF-11 | **Feedback Visual** | Ações demoradas (como chamadas de API) devem exibir um indicador de carregamento (loading spinner) para informar ao usuário que o sistema está processando sua solicitação. | Melhora a experiência do usuário, reduzindo a incerteza e a percepção de lentidão. |

## 5. Requisitos de Manutenibilidade e Escalabilidade
O sistema deve ser fácil de manter, modificar e escalar no futuro.

| ID | Requisito | Métrica | Justificativa |
| :--- | :--- | :--- | :--- |
| RNF-12 | **Containerização** | Todos os serviços da aplicação (back-end, front-end, banco de dados, scheduler) devem ser totalmente containerizados com **Docker e Docker Compose**. | Facilita a configuração do ambiente de desenvolvimento, garante a consistência entre ambientes e simplifica o processo de deploy. |
| RNF-13 | **Padrões de Código** | O código Python deve seguir as convenções da **PEP 8**. O código JavaScript/React deve seguir um padrão de formatação definido (ex: Prettier). | Garante a legibilidade e a consistência do código, facilitando a manutenção e a colaboração em equipe. |
| RNF-14 | **Separação de Camadas** | A arquitetura do back-end deve manter uma separação clara entre as camadas de **Controller, Service e Repository**. | Promove um baixo acoplamento e alta coesão, tornando o sistema mais fácil de testar, modificar e estender. |
| RNF-15 | **Logging** | O job de coleta de notícias deve registrar sua atividade (sucessos e falhas) em um arquivo de log dedicado. Erros críticos na API devem ser logados. | Essencial para a depuração e monitoramento do sistema em produção. |