# 👋 Olá, eu sou Deividi Tiago Luccas

### AI Builder | React, Next.js, TypeScript, Node.js e Python | APIs REST, PostgreSQL, Microsserviços e IA | Do código à produção, sem atalhos.

Desenvolvedor Full-Stack com experiência em aplicações web ponta a ponta, APIs REST, integração entre serviços, automação de processos e deploy.

Atuo com **React, Next.js, TypeScript e Supabase** em portais web e com **Node.js, Python/FastAPI e Java/Spring Boot** no backend. Trabalho com **PostgreSQL e MySQL**, além de **Docker, CI/CD, JWT, API Gateway e microsserviços**.

Desenvolvo **robôs com Node.js, TypeScript e Playwright** e **integrações em Python** para processar PDFs e imagens com OCR e gerar relatórios. Também integro **modelos de linguagem e visão** a aplicações por meio da API da Groq, compatível com a OpenAI.

🎓 Cursando **Análise e Desenvolvimento de Sistemas — Faculdade Anhanguera**  
📍 Araraquara — SP, Brasil

---

## 🔗 Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deividi_Luccas-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deividi-luccas-0ab589227/)
[![Portfolio](https://img.shields.io/badge/Portfólio-Acessar-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-deividi.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-DeividiLuccasdev-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DeividiLuccasdev)
[![Email](https://img.shields.io/badge/Email-Contato-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:deividiluccas@outlook.com)

---

## 🚀 Projetos em destaque

> ⏳ As demos usam o plano gratuito do Render: o primeiro acesso pode levar de 30 a 60 segundos enquanto o servidor acorda.

### ⚙️ AutoFlow RPA — Automação Financeira e Integrações

Automação financeira de ponta a ponta: **extração de notas em PDF, conciliação, revisão humana e auditoria**. O foco está no que costuma quebrar em automações reais: duplicidade, divergência de valores, falhas no meio do processo e rastreabilidade.

<a href="https://github.com/DeividiLuccasdev/autoflow-rpa"><img src="https://raw.githubusercontent.com/DeividiLuccasdev/autoflow-rpa/main/docs/img/dashboard.png" alt="Centro de operações do AutoFlow RPA" width="720"></a>

**Destaques técnicos:**

- Automação entre um ERP de origem e um de destino, etapa por etapa, com bloqueio de lançamento duplicado
- Divergências param o fluxo antes do lançamento: aprovação exige correção e justificativa registrada na auditoria
- Conciliação em lote de PDFs com extrato CSV, com relatórios CSV/JSON
- Robô Playwright que preenche um ERP fictício pelo navegador, salva e confirma a persistência após recarregar
- Fila durável com Celery e Redis: reserva atômica no banco, backoff exponencial e efeito único mesmo com entrega duplicada
- Contas por convite, sessões revogáveis, CSRF, CSP, rate limit e dados financeiros separados por usuário
- **Mais de 200 testes** com PostgreSQL, Redis, Celery e Chromium reais
- CI com lint (ruff), cobertura, auditoria de dependências e smoke test da imagem Docker; publicação no Render só após os checks

**Stack:** Python · FastAPI · PostgreSQL · SQLAlchemy · Alembic · Redis · Celery · Playwright · Pytest · Docker · GitHub Actions

A demonstração pública usa adaptadores de ERP simulados e dados fictícios. O robô Playwright executa localmente e no CI; a fila assíncrona permanece desativada no Render gratuito. Não há pagamentos reais.

🌐 **Demo:** https://autoflow-rpa-api.onrender.com/

🎬 **Vídeo:** https://portfolio-deividi.vercel.app/projects/autoflow-rpa/apresentacao.mp4

💻 **Repositório público:** https://github.com/DeividiLuccasdev/autoflow-rpa

---

### 🧾 RPA de Conciliação e Faturamento — Python + Playwright

Robô de back-office financeiro que lê faturas de fornecedores em PDF, **valida o CNPJ na Receita Federal** e lança cada fatura no módulo Contas a Pagar do [ERP Full-Stack](https://github.com/DeividiLuccasdev/erp-fullstack), com relatório Excel e resumo por e-mail ou Slack/Teams no final.

**E-mail (IMAP) ou pasta → PDF → Regex → BrasilAPI / ReceitaWS → ERP (Playwright) → Excel + notificação**

<a href="https://github.com/DeividiLuccasdev/rpa-conciliacao-faturamento/blob/main/docs/demo-robo-rpa.mp4"><img src="https://raw.githubusercontent.com/DeividiLuccasdev/rpa-conciliacao-faturamento/main/docs/demo-capa.jpg" alt="Robô lançando faturas no Contas a Pagar do ERP Full-Stack" width="720"></a>

**Destaques técnicos:**

- Arquitetura em etapas no estilo REFramework: inicialização, obtenção de dados, processamento por transação e encerramento
- Extração de CNPJ, valor, vencimento e número da nota com Regex; validação dos dígitos verificadores e da situação cadastral, com ReceitaWS de reserva da BrasilAPI
- Exceção de negócio (registra e segue) separada de exceção de sistema (retry com espera progressiva e navegador reiniciado)
- **Uma fatura nunca é lançada duas vezes**: trava de instância, reserva atômica dos PDFs, diário de lançamentos gravado antes de mover o arquivo e conciliação quando a resposta do ERP se perde por timeout
- Os testes de concorrência encontraram e corrigiram uma corrida real do Windows (dois `rename` simultâneos do mesmo arquivo "davam certo")
- Configuração externa (JSON + `.env`), logs estruturados em `.txt` e `.csv` e vídeo da execução como evidência
- 27 testes com pytest, incluindo processos e threads disputando os mesmos arquivos

**Stack:** `Python` `Playwright` `pypdf` `Regex` `requests` `openpyxl` `IMAP/SMTP` `Pytest`

🎬 **Vídeo:**  
https://github.com/DeividiLuccasdev/rpa-conciliacao-faturamento/blob/main/docs/demo-robo-rpa.mp4

💻 **Repositório:**  
https://github.com/DeividiLuccasdev/rpa-conciliacao-faturamento

---

### 📸 Controle de Gastos com IA — Full Stack + Inteligência Artificial

Aplicação Full Stack para controle de gastos que utiliza um **modelo de visão (Qwen, via Groq)** para analisar fotos de comprovantes e transformar as informações em dados estruturados.

**Destaques técnicos:**

- Análise de comprovantes com IA de visão (Qwen via Groq)
- Processamento de imagens com Sharp
- Extração estruturada em JSON
- Autenticação JWT
- Persistência com Prisma ORM e PostgreSQL
- Frontend responsivo em Next.js/React
- Imagens servidas só para o dono, com validação contra path traversal
- Testes automatizados e CI com GitHub Actions
- Integração entre frontend, backend, IA e banco de dados

**Stack:** `Next.js` `React` `TypeScript` `Node.js` `Express` `Prisma` `PostgreSQL` `JWT` `Sharp` `Groq` `GitHub Actions`

🌐 **Demo:**  
https://controle-gastos-ia.onrender.com

💻 **Repositório:**  
https://github.com/DeividiLuccasdev/Controle-de-Gastos-com-IA

---

### 🤖 SmartFlow AI — Microsserviços + Inteligência Artificial

Plataforma empresarial baseada em **arquitetura de microsserviços**, composta por serviços independentes de Autenticação, CRM, ERP, Financeiro e Inteligência Artificial, integrados por API Gateway.

Fluxo automatizado entre os módulos:

**CRM → ERP → Financeiro**

Uma oportunidade marcada como ganha no CRM gera um pedido no ERP e inicia o fluxo financeiro correspondente, demonstrando integração real entre diferentes serviços.

**Destaques técnicos:**

- Arquitetura de microsserviços
- API Gateway
- Autenticação JWT
- Controle de acesso por perfis
- Integração entre CRM, ERP e Financeiro
- Assistente de IA com LLM via Groq (API compatível com OpenAI)
- Serviços acessíveis só pelo Gateway (chave interna entre serviços)
- PostgreSQL com Prisma ORM
- Deploy em produção com Render e Neon

**Stack:** `React` `TypeScript` `Node.js` `Express` `PostgreSQL` `Prisma` `JWT` `Docker` `Groq` `API Gateway` `Render` `Neon`

🌐 **Demo:**  
https://smartflow-ai-frontend.onrender.com

💻 **Repositório:**  
https://github.com/DeividiLuccasdev/smartflow-ai

---

### 🧾 ERP Full-Stack — Sistema de Gestão Comercial

Sistema completo de gestão comercial para gerenciamento de clientes, produtos, estoque, pedidos, vendas e contas a pagar.

Possui autenticação JWT, controle de acesso por perfis e controle transacional de estoque no banco de dados.

**Destaques técnicos:**

- API REST
- Autenticação JWT
- Controle de usuários e perfis
- Gestão de estoque
- Gestão de pedidos e vendas
- Contas a pagar com CNPJ validado, bloqueio de nota duplicada pelo índice único e `Idempotency-Key`; é onde o [RPA de Conciliação](https://github.com/DeividiLuccasdev/rpa-conciliacao-faturamento) lança as faturas
- PostgreSQL com Prisma
- Containerização com Docker
- Pipeline CI/CD com GitHub Actions

**Stack:** `React` `TypeScript` `Node.js` `Express` `PostgreSQL` `Prisma` `JWT` `Docker` `GitHub Actions`

🌐 **Demo:**  
https://erp-fullstack-frontend.onrender.com

💻 **Repositório:**  
https://github.com/DeividiLuccasdev/erp-fullstack

---

### 🎫 Central de Chamados — Python + FastAPI

API REST para gerenciamento de chamados, desenvolvida com Python e FastAPI.

Possui API REST com JWT, interface web com sessão, dashboard, filtros de busca, persistência em PostgreSQL e 48 testes automatizados com CI.

**Stack:** `Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `JWT` `Pytest` `Docker` `GitHub Actions`

🌐 **Demo:**  
https://central-chamados-fastapi.onrender.com/login-web

💻 **Repositório:**  
https://github.com/DeividiLuccasdev/central-chamados-fastapi

---

### 👥 Sistema de Gerenciamento de Clientes

Aplicação CRUD para gerenciamento de clientes com cadastro, edição, exclusão, pesquisa, validações, dashboard e histórico de exclusões. Conta com proteção CSRF, limite de tentativas de login, redefinição de senha e testes automatizados.

**Stack:** `Python` `Flask` `MySQL` `HTML` `CSS` `JavaScript` `Pytest` `GitHub Actions`

🌐 **Demo:**  
https://sistema-clientes-flask-ev90.onrender.com

💻 **Repositório:**  
https://github.com/DeividiLuccasdev/sistema-clientes-flask

---

## 🛠️ Stack técnica

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

### Backend

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)

### Banco de Dados & ORM

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)

### DevOps & Cloud

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)

### Inteligência Artificial

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)

### Arquitetura & Engenharia

`APIs REST` `Microsserviços` `API Gateway` `JWT` `Autenticação` `Integração entre serviços` `POO` `CI/CD`

---

## 💼 Experiência profissional

### Automação, integrações e portal web

- **Robôs de automação:** Node.js, TypeScript e tsx, com Playwright 1.63 para automatizar fluxos no navegador. Processamento de documentos com pdf-lib, pdfjs-dist e Tesseract OCR, configuração com dotenv e execução agendada no Windows.
- **Integração com o sistema de conferência:** scripts em Python 3.11 que consultam a API e geram relatórios usados pelos robôs. Leitura de PDFs e imagens com pdfplumber, Pillow, Poppler e Tesseract OCR. Testes com unittest e auditoria de dependências com pip-audit.
- **Portal web:** Next.js 16, React 19 e TypeScript, com Supabase para banco de dados e autenticação e Vercel para publicação.
- **Integração contínua:** testes automatizados no GitHub Actions a cada pull request.

---

### Desenvolvedor Full-Stack — Teccon
**Abril de 2024 – Junho de 2026**

- Desenvolvimento e evolução de aplicações web full-stack
- Desenvolvimento de APIs REST, dashboards e autenticação JWT
- Atuação com arquitetura de microsserviços e API Gateway
- Integração entre frontend, backend e banco de dados
- Testes de API e troubleshooting
- Containerização com Docker
- Automação de build e deploy com GitHub Actions (CI/CD)
- Deploy e monitoramento de aplicações em nuvem

**Tecnologias:** React, TypeScript, JavaScript, Node.js, Express, Python, FastAPI, Flask, PostgreSQL, MySQL, Prisma, SQLAlchemy, JWT, Docker, Git, GitHub, GitHub Actions, Render e Neon.

---

### Desenvolvedor Full-Stack — Arablock
**Agosto de 2022 – Março de 2024**

- Desenvolvimento e manutenção de aplicações web e mobile
- Desenvolvimento com React, Next.js, TypeScript e React Native
- Backend utilizando Node.js e Go
- Desenvolvimento e consumo de APIs REST
- Integração entre frontend, backend e PostgreSQL
- Participação no desenvolvimento do aplicativo Doc+
- Versionamento com Git e trabalho sob metodologia Scrum

**Tecnologias:** React, Next.js, TypeScript, React Native, Node.js, Go, PostgreSQL, Git e Scrum.

---

## 🎓 Formação

**Análise e Desenvolvimento de Sistemas — Faculdade Anhanguera**  
Em andamento • conclusão prevista para 2028

---

## 📚 Formação complementar

- **Spring Boot Expert:** JPA, REST, JWT, OAuth2 com Docker e AWS — 58h
- **Spring Boot + ReactJS:** Fullstack do Zero ao Deploy no Docker — 16h
- **JavaScript e TypeScript do Básico ao Avançado** — 146h
- **Projeto Completo NodeJS, React, React Native, TypeScript** — 29h
- **Full Stack Web com Node, JavaScript e TypeScript** — 106h
- **Algoritmos e Lógica de Programação** — 31h
- **Formação em Programação:** Python, HTML, CSS e Lógica — Microway

---

## 🎯 Foco profissional

Desenvolvimento **Full-Stack, Backend e Frontend**, com interesse especial em soluções envolvendo:

`APIs REST` • `Microsserviços` • `Integrações` • `Cloud` • `Inteligência Artificial` • `Sistemas Web`

---

## 📫 Vamos conversar?

Estou aberto a oportunidades em desenvolvimento de software e a conexões com profissionais da área de tecnologia.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deividi_Luccas-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deividi-luccas-0ab589227/)
[![Portfolio](https://img.shields.io/badge/Portfólio-Meus_Projetos-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-deividi.vercel.app)
[![Email](https://img.shields.io/badge/Email-deividiluccas%40outlook.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:deividiluccas@outlook.com)
