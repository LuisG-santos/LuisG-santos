# Luis Gustavo Nunes | Software Developer

**Fullstack & Backend · APIs REST · Automação com AWS**

Desenvolvo aplicações web, APIs e integrações. Em IT Automation no **BTG Pactual**, trabalhei com interfaces em React e TypeScript, APIs em Python com AWS Lambda e automações integradas a MySQL e SendGrid. No meu TCC, o **GUNP**, defini a arquitetura da aplicação e ajudei a conduzir as decisões técnicas da equipe.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/luisgustavo-nunes)
[![E-mail](https://img.shields.io/badge/E--mail-D14836?style=flat-square&logo=icloud&logoColor=white)](mailto:luisgustavo.nunes@icloud.com)

---

## Experiência

### BTG Pactual | Summer Intern em IT Automation

**09/2026 - 12/2026**

**Atuação no desenvolvimento e evolução de aplicações internas da área Corporate, utilizadas diariamente por
profissionais do Front Office do banco.**

- Desenvolvimento de novas aplicações corporativas e manutenção de sistemas em produção, utilizando Python, React e TypeScript.
- Implementação de automações de comunicação corporativa com AWS Lambda, MySQL e SendGrid, para envio de e-mails a destinatários estratégicos.
- Desenvolvimento de API serverless com Python e AWS Lambda para consulta e disponibilização de dados internos.
- Construção e aprimoramento de dashboards, tabelas e interfaces para visualização e gerenciamento de informações operacionais.
- Participação na análise de requisitos, definição de soluções técnicas e integração entre frontend, backend e serviços AWS.
- Desenvolvimento assistido por IA com GitHub Copilot, envolvendo análise de requisitos, planejamento técnico, interpretação de código e adaptação de soluções existentes.

---

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

| Área | Tecnologias |
| --- | --- |
| Frontend | React, Next.js, TypeScript, Tailwind CSS, shadcn/ui |
| Backend | Python, FastAPI, Node.js, Express, APIs REST |
| Dados | PostgreSQL, MySQL, Prisma |
| Cloud e ferramentas | AWS Lambda, S3, SQS, RDS, EC2, Vercel, Git/Github, GitHub Copilot, Azure DevOps |

---

## Projetos

### [GUNP](https://github.com/MateusGanda/Nivelamento-de-Processos) | Gestão de processos industriais

> Trabalho de Conclusão de Curso em Ciência da Computação na UNIP · Desenvolvido em equipe

O GUNP conecta o planejamento da produção ao registro das execuções no chão de fábrica. O fluxo vai dos cadastros de produtos, postos e roteiros às ordens de produção e ao apontamento na ilha, onde o operador registra início, pausa, retomada e baixa. Esses registros alimentam indicadores de produção, tempos e carga por etapa e posto.

**Minha atuação e decisões técnicas**

- Defini a arquitetura de **monólito modular** e ajudei a coordenar a implementação e as decisões técnicas da equipe. A aplicação e a API REST ficam no mesmo projeto **Next.js**, com módulos separados por domínio.
- A estrutura aplica princípios de **Clean Architecture** para separar regras de negócio e casos de uso da interface e da persistência em **PostgreSQL com Prisma**.
- Implementei recursos compartilhados de paginação e ações em tabelas e contribuí com padrões de identificação e documentação técnica.
- A equipe documentou um fluxo de **Specification-Driven Development (SDD)**, com especificações e orientações para implementação assistida por IA.

**Stack:** Next.js, React, TypeScript, PostgreSQL, Prisma, Tailwind CSS.  
[Documentação de arquitetura e SDD](https://github.com/MateusGanda/Nivelamento-de-Processos/blob/develop/docs/architecture/ARCHITECTURE.md) · [Contribuição: paginação e ações em tabelas](https://github.com/MateusGanda/Nivelamento-de-Processos/pull/90)

---

### [Belivio](https://github.com/LuisG-santos/belivio) | SaaS de agendamentos para barbearias

> Projeto pessoal fullstack · PWA

Aplicação para clientes consultarem serviços e reservarem horários, com uma área separada para a gestão do estabelecimento.

**Decisões técnicas**

- Usei uma arquitetura **multi-tenant por subdomínio** para atender diferentes barbearias com a mesma aplicação, separando os dados por estabelecimento.
- Modelei serviços, disponibilidade e reservas em **PostgreSQL com Prisma**. Os horários disponíveis são calculados conforme a agenda do estabelecimento e as reservas já registradas.
- Separei os acessos de cliente e proprietário, integrei login com Google e configurei a aplicação como **PWA** para instalação pelo navegador.

**Stack:** Next.js, React, TypeScript, PostgreSQL, Prisma, Auth.js, Tailwind CSS, Vercel.

---

### Candidate Processor | Processamento assíncrono na AWS

> Projeto de estudo · Infraestrutura AWS desativada · Código e documentação disponíveis

Aplicação que recebe um CSV com notas, processa os dados em segundo plano e disponibiliza os candidatos que atingem a nota mínima.

**Decisões técnicas**

- A API em **FastAPI** cria um job e gera uma URL pré-assinada para o frontend enviar o CSV diretamente ao **S3**, sem passar o arquivo pelo servidor da API.
- O evento de upload envia uma mensagem ao **SQS**. A fila separa o recebimento do arquivo do processamento feito pela **Lambda**.
- O processamento grava os resultados no **PostgreSQL (RDS)**. O frontend em React consulta o andamento e exibe os resultados quando estão disponíveis.

**Stack:** Python, FastAPI, React, AWS S3, SQS, Lambda, RDS e PostgreSQL.  
[Repositório da API](https://github.com/LuisG-santos/candidate-processor-api) · [Repositório do frontend](https://github.com/LuisG-santos/candidate-processor-web)

---

### [SpoDop](https://github.com/LuisG-santos/spodop-api) | Gestão de propriedades rurais

> Projeto pessoal pausado

API para gestão de propriedades, talhões e aplicações agrícolas. Estruturei o backend em camadas de **controllers, casos de uso e repositórios**, separado do frontend para permitir o reaproveitamento da API por outros clientes. A modelagem usa **PostgreSQL e Prisma**, com autenticação por **JWT**.

**Stack:** Node.js, Express, TypeScript, PostgreSQL, Prisma.

---

## Formação e estudos

- **Ciência da Computação** · Universidade Paulista (UNIP) · 2023–2026.
- **Engenharia de Agentes de IA** · Alura, em andamento. Estudos em integração de agentes, RAG e MCP.
