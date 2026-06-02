# Sistema de Agendamento para Barbearia

Sistema web desenvolvido para gerenciamento de agendamentos em barbearias, permitindo que clientes realizem reservas online e que a equipe administre horários, serviços, barbeiros e atendimentos de forma centralizada.

O projeto foi criado com foco no aprendizado de desenvolvimento Full Stack utilizando Node.js, APIs REST, SQL Server e JavaScript.

---

## Objetivo

Desenvolver uma aplicação completa de agendamento online, simulando um cenário real de negócio, com autenticação, painel administrativo, integração entre frontend e backend, banco de dados e futuras integrações externas.

---

## Tecnologias Utilizadas

### Backend

* Node.js
* Express.js
* JWT
* CORS
* Dotenv

### Frontend

* HTML5
* CSS3
* JavaScript

### Banco de Dados

* SQL Server

### Ferramentas

* Git
* GitHub
* VS Code

---

## Estrutura do Projeto

A imagem abaixo apresenta a organização das pastas, responsabilidades dos componentes e tecnologias utilizadas no sistema.

<img width="1536" height="1024" alt="Estrutura" src="https://github.com/user-attachments/assets/2b5ebf4b-5d39-498f-9b48-9d718083376b" />


---

## Fluxo da Aplicação

O fluxo abaixo representa o funcionamento completo do sistema, desde o acesso do cliente até o gerenciamento dos agendamentos pela barbearia.

<img width="3389" height="3255" alt="Diagrama" src="https://github.com/user-attachments/assets/94df8a9c-f46b-4385-a223-879105405b11" />
---

## Principais Funcionalidades

### Cliente

* Realizar agendamentos online
* Escolher serviço
* Escolher barbeiro
* Selecionar data e horário
* Receber confirmação do agendamento

### Administração

* Login administrativo
* Visualização da agenda
* Gerenciamento de clientes
* Gerenciamento de barbeiros
* Controle de horários disponíveis
* Cancelamento de agendamentos
* Conclusão de atendimentos

### Dashboard

* Total de agendamentos
* Serviços mais solicitados
* Barbeiro com mais atendimentos
* Receita estimada
* Indicadores operacionais

---

## Arquitetura

```text
Cliente
   ↓
Frontend
   ↓
API REST (Node.js)
   ↓
SQL Server
   ↓
Painel Administrativo
```

---

## Funcionalidades Planejadas

* Integração com WhatsApp
* Relatórios avançados
* Dashboard financeiro
* Notificações automáticas
* Deploy em nuvem
* Sistema de avaliações
* Controle de fidelidade de clientes

---


Projeto desenvolvido para estudo prático de desenvolvimento Full Stack, arquitetura de APIs REST e construção de sistemas web voltados para negócios reais.
