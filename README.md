# Briefing do Projeto & Visão do Produto: FreelaTools

## 1. Visão Geral

**Nome do Projeto:** FreelaTools
**Conceito:** Uma plataforma SaaS (Software as a Service) "all-in-one" que utiliza agentes de IA para capacitar freelancers (desenvolvedores, designers, redatores, etc.) a otimizar, automatizar e profissionalizar sua fase de pré-produção e gestão de projetos.
**Elevator Pitch:** "O FreelaTools é o seu 'assistente de pré-produção' com IA. Deixe a IA gerar seus briefings, propostas, contratos e personas, para que você possa focar no que faz de melhor: o trabalho criativo."

## 2. Público-Alvo e Problema

**Público Principal:** Freelancers e pequenas agências nas áreas de tecnologia e criatividade (Desenvolvedores Web/Mobile, Designers UX/UI, Redatores/Copywriters, Social Media Managers, Consultores).

**Problema a Resolver:**

* **Tempo Administrativo:** Freelancers gastam um tempo desproporcional em tarefas administrativas (briefing, propostas, contratos) que não são diretamente faturáveis.
* **Inconsistência:** A qualidade dos briefings e propostas varia, afetando o resultado do projeto.
* **Barreira Legal/Financeira:** Muitos freelancers não têm acesso fácil a contratos sólidos ou não sabem como precificar seus serviços adequadamente.
* **Bloqueio Criativo:** Dificuldade em gerar conteúdo de auto-promoção (ex: LinkedIn) para atrair novos clientes.

## 3. Escopo de Funcionalidades (Core)

A plataforma será organizada em torno de "Projetos". O usuário cria um projeto e, dentro dele, pode usar as diversas ferramentas.

### 3.1. Gestão de Usuários e Perfil (O "Hub" do Freelancer)

**Tecnologias:** django-allauth, Pillow

**Funcionalidades:**

* Cadastro e Login (Email/Senha, Google, LinkedIn).
* Recuperação de Senha.
* Perfil de Usuário: Avatar (Pillow), Nome, Bio/Título (ex: "Desenvolvedor Python & Django"), Especialidade, link do Portfólio.
* Configurações da Conta (ex: dados de faturamento para o SaaS).

### 3.2. Ferramentas de IA (O "Coração" do Produto)

Cada ferramenta será um "agente" treinado para uma tarefa específica.

#### Gerador de Briefing (Briefing Generator)

**Como funciona:** Um chat guiado. A IA faz perguntas-chave ao freelancer (ou ao cliente dele) sobre objetivos, público, concorrentes, escopo, etc.
**Resultado:** Um documento de briefing estruturado.

#### Gerador de Orçamentos/Propostas (Quote Generator)

**Como funciona:** O usuário insere o briefing (ou seleciona um gerado). A IA analisa o escopo, sugere um número de horas/etapas e um intervalo de preço (baseado na especialidade do freelancer).
**Resultado:** Uma proposta comercial formatada, com escopo, cronograma e valores.

#### Assistente de Contratos (Contract Assistant)

**Como funciona:** Baseado na proposta, a IA gera um contrato de prestação de serviços.
**IMPORTANTE:** Deve conter um disclaimer legal muito claro, informando que não substitui aconselhamento jurídico.
**Resultado:** Um texto de contrato (cláusulas de escopo, pagamento, propriedade intelectual, rescisão).

#### Gerador de Personas (Persona Generator)

**Como funciona:** O usuário descreve seu público-alvo em linguagem natural.
**Resultado:** 1 a 3 "cards" de persona detalhados (Nome, Idade, Dores, Necessidades, Comportamentos).

#### Criador de Conteúdo (LinkedIn Content Creator)

**Como funciona:** O usuário informa sobre um projeto finalizado ou uma "pírola de conhecimento".
**Resultado:** Um post formatado para LinkedIn, com hashtags e tom profissional, promovendo o freelancer.

#### Gerador de Diagramas (Diagram Generator)

**Como funciona:** O usuário descreve um fluxo (ex: "O usuário se cadastra, confirma o e-mail, faz login e depois acessa o dashboard").
**Resultado:** A IA gera o código em sintaxe Mermaid.js ou PlantUML que pode ser renderizado visualmente.

### 3.3. Sistema de Notificações

**Tecnologia:** django-notifications-hq

**Funcionalidades:**

* Alertar o usuário sobre novas ferramentas na plataforma.
* Avisar quando uma geração de IA (ex: um contrato longo) estiver pronta.
* Notificações de faturamento (ex: "Seu plano Pro foi renovado").

## 4. Modelo de Monetização (SaaS)

### Plano "Free" (Freemium)

* Acesso a 2-3 ferramentas básicas (ex: Gerador de Persona, Criador de Conteúdo).
* Limite de uso (ex: 5 "gerações" por mês no total).
* Limite de projetos (ex: 2 projetos ativos).

### Plano "Pro" (Assinatura Mensal/Anual)

* Acesso a todas as ferramentas (incluindo as "premium" como Contratos e Orçamentos).
* Uso ilimitado ou um limite muito alto.
* Projetos ilimitados.
* Acesso prioritário a novas ferramentas.

## 5. Arquitetura e Stack (Resumo)

**Backend:** Django
**Autenticação:** django-allauth
**Notificações:** django-notifications-hq
**Imagens/Mídia:** Pillow (para uploads de avatar)
**Banco de Dados:** PostgreSQL (Recomendado para produção)
**Frontend:** A definir (HTMX para simplicidade, ou React/Vue para uma SPA completa).
**APIs de IA:** O Django não executará a IA. Ele atuará como um orquestrador, chamando APIs externas (ex: Google Gemini, OpenAI GPT-4, etc.) e gerenciando os prompts, o histórico de interações e os resultados.