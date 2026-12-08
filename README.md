# Mentis – Psicologia Inovada

# 1. Apresentação

## 1.1 Identificação

| Campo | Informação |
|---|---|
| Projeto | **Mentis – Psicologia Inovada** |
| Natureza | Trabalho de Conclusão de Curso |
| Curso | Técnico em Desenvolvimento de Sistemas |
| Instituição | E.E. Professor Roldão Lopes de Barros |
| Turma | 3DT |
| Ano | 2026 |
| Integrantes identificados no projeto | Guilherme Barbosa, Isabela Lima, Luisa Feher e Yago Santos |
| Orientadores identificados | Prof. Josef e Prof.ª Juliette |
| Repositório | `Guizindograu12/Mentis` |
| Aplicação publicada | https://mentis-sflb.onrender.com|
| Banco | PostgreSQL, com ambiente informado pela equipe em Supabase |
| Backend | Python + Flask |
| Frontend | HTML + CSS + JavaScript |
| ORM/driver | Flask-SQLAlchemy + SQLAlchemy + Psycopg |

## Sumário

1. [Apresentação](#1-apresentação)
2. [Resumo](#2-resumo)
3. [Introdução](#3-introdução)
4. [Justificativa](#4-justificativa)
5. [Gestão do Projeto — Trello](#5-gestão-do-projeto--trello)
6. [Objetivos](#5-objetivos)
7. [Escopo](#6-escopo)
8. [Requisitos](#7-requisitos)
9. [Regras de negócio](#8-regras-de-negócio)
10. [Modelagem](#9-modelagem)
11. [Arquitetura](#10-arquitetura-de-software)
12. [Tecnologias](#11-tecnologias-utilizadas)
13. [Banco de dados](#12-modelagem-e-desenvolvimento-do-banco-de-dados)
14. [Código-fonte](#13-estrutura-do-código-fonte)
15. [Trello](#14-gestão-do-projeto--trello)
16. [GitHub](#15-controle-de-versão--github)
17. [Rastreabilidade](#16-matriz-de-rastreabilidade)
18. [Instalação](#17-guia-de-instalação-e-execução)
19. [Screenshots](#18-apresentação-visual)
20. [Manual do usuário](#19-manual-do-usuário)
21. [Testes](#20-testes-de-software)
22. [Segurança e privacidade](#21-segurança-da-informação-e-privacidade)
23. [Usabilidade e acessibilidade](#22-usabilidade-e-acessibilidade)
24. [Implantação e redes](#23-implantação-infraestrutura-e-redes)
25. [Conhecimentos do curso](#24-integração-dos-conhecimentos-do-curso)
26. [Memorial](#25-memorial-de-desenvolvimento)
27. [IA](#26-utilização-de-inteligência-artificial)
28. [Participação](#27-participação-individual)
29. [Resultados](#28-resultados-alcançados)
30. [Trabalhos futuros](#29-trabalhos-futuros)
31. [Conclusão](#30-conclusão)
32. [Referências](#31-referências)
33. [Glossário](#32-glossário)
34. [Estado das evidências](#33-estado-das-evidências)


 # 2. Resumo

A Mentis – Psicologia Inovada é uma plataforma web desenvolvida como Trabalho de Conclusão de Curso do Técnico em Desenvolvimento de Sistemas. O projeto propõe uma forma organizada de realizar avaliações comportamentais e acompanhar resultados relacionados ao bem-estar emocional, contemplando usuários individuais e um ambiente destinado a Empresa/RH.

A aplicação foi construída com Python, Flask, HTML, CSS, JavaScript e PostgreSQL, utilizando SQLAlchemy para persistência e uma integração opcional com a API da Groq para análise textual. O sistema implementa cadastro, autenticação, controle de perfis, questionário, cálculo de resultados, histórico, painel empresarial, exportação e exclusão de dados.

A análise do código demonstra a existência de uma estrutura funcional relevante, mas alguns elementos exigidos para a comprovação acadêmica ainda dependem de evidências externas, principalmente execução ponta a ponta, screenshots reais, exportação do Trello, registros de testes e dados completos de participação individual.

**Palavras-chave:** bem-estar emocional; desenvolvimento web; Flask; PostgreSQL; saúde organizacional.

## 3. Análise preliminar obrigatória

A Mentis foi desenvolvida como uma aplicação web utilizando **Python, Flask, HTML, CSS e JavaScript**, com banco de dados **PostgreSQL através do Supabase**. O projeto possui sistema de cadastro e login, questionário comportamental, análise das respostas e apresentação dos resultados.

Também foram analisadas as principais funcionalidades planejadas para o sistema, comparando-as com o que foi desenvolvido durante o projeto.

| Funcionalidade | Status |
|---|---|
| Página inicial e interface | Implementado |
| Cadastro e login | Implementado |
| Questionário comportamental | Implementado |
| Análise e classificação dos resultados | Implementado |
| Armazenamento dos testes | Implementado |
| Histórico de resultados | Parcialmente implementado |
| Sistema para Empresa/RH | Parcialmente implementado |
| Configurações de acessibilidade | Implementado |
| Banco de dados PostgreSQL/Supabase | Implementado |
| Hospedagem no Render | Implementado |
| Sistema de pontuação com pesos | Planejado |
| Check-in de humor | Não verificado |

Durante o desenvolvimento, ocorreram algumas mudanças em relação ao planejamento inicial, principalmente na quantidade de perguntas do questionário e na estrutura do banco de dados. O projeto também passou de um banco PostgreSQL local para o **Supabase**.

# Mentis – Psicologia Inovada

## 4. Estrutura obrigatória da documentação

## 4.1. Apresentação do projeto

### Mentis – Psicologia Inovada

A **Mentis** é uma plataforma web voltada ao acompanhamento do bem-estar emocional, utilizando questionários de caráter indicativo para apresentar informações relacionadas ao estado emocional dos usuários.

O projeto foi desenvolvido como Trabalho de Conclusão de Curso do **Técnico em Desenvolvimento de Sistemas**.

| Informação         | Dados                                              |
| ------------------ | -------------------------------------------------- |
| **Projeto**        | Mentis – Psicologia Inovada                        |
| **Instituição**    | E.E. Professor Roldão Lopes de Barros              |
| **Curso**          | Técnico em Desenvolvimento de Sistemas             |
| **Turma**          | 3DT                                                |
| **Ano**            | 2026                                               |
| **Integrantes**    | Guilherme, Luísa, isabela, Yago |
| **Versão**         | Mentis 3.0                                         |
| **Banco de dados** | PostgreSQL / Supabase                              |
| **Hospedagem**     | Render                                             |
| **Repositório**    | [GitHub](https://github.com/Guizindograu12/Mentis) |
| **Aplicação**      | https://mentis-sflb.onrender.com              |
| **Orientadores**   | Juliete                                   |

### Logotipo

O projeto possui logotipo próprio, localizado nos arquivos de imagens da aplicação.

---

## 4.2. Resumo

A Mentis foi desenvolvida como uma plataforma web para apoiar a percepção sobre o bem-estar emocional por meio de questionários comportamentais.

O sistema permite cadastro, autenticação, realização de testes, processamento das respostas e apresentação dos resultados. A aplicação utiliza **Python, Flask, HTML, CSS, JavaScript e PostgreSQL**, com o banco de dados disponibilizado pelo **Supabase** e a aplicação hospedada no **Render**.

**Palavras-chave:** Bem-estar emocional; Saúde mental; Desenvolvimento Web; Questionário; Tecnologia.

---

## 4.3. Introdução

A Mentis surgiu com a proposta de utilizar a tecnologia como ferramenta de apoio à percepção sobre o bem-estar emocional.

A plataforma permite que o usuário realize um questionário e receba uma classificação baseada em suas respostas. O sistema também possui funcionalidades destinadas ao contexto empresarial, buscando possibilitar o acompanhamento de informações relacionadas aos testes realizados pelos funcionários.

Os resultados possuem caráter indicativo e não representam diagnóstico ou laudo médico ou psicológico.

---

## 4.4. Justificativa

Questões relacionadas ao bem-estar emocional podem afetar diferentes aspectos da vida pessoal e profissional. A Mentis busca utilizar recursos tecnológicos para facilitar o acesso a avaliações indicativas e incentivar a atenção aos aspectos relacionados ao bem-estar.

O projeto também possui relevância educacional por permitir a aplicação prática de conhecimentos de programação, desenvolvimento web, banco de dados, engenharia de software, segurança e hospedagem.

A plataforma não substitui profissionais de saúde e não realiza diagnósticos.

---

## 4.5. Objetivos

### Objetivo geral

Desenvolver uma plataforma web capaz de realizar avaliações indicativas relacionadas ao bem-estar emocional e apresentar os resultados de maneira organizada.

### Objetivos específicos

- Desenvolver uma aplicação web;
- Criar sistema de cadastro e login;
- Desenvolver questionários comportamentais;
- Processar as respostas dos usuários;
- Classificar os resultados;
- Armazenar os testes realizados;
- Desenvolver recursos de acessibilidade;
- Utilizar banco de dados PostgreSQL;
- Disponibilizar a aplicação em ambiente de hospedagem;
- Desenvolver funcionalidades destinadas ao ambiente empresarial.

### Situação dos objetivos

| Objetivo                     | Situação              |
| ---------------------------- | --------------------- |
| Aplicação web                | Cumprido              |
| Cadastro e login             | Cumprido              |
| Questionário                 | Cumprido              |
| Processamento dos resultados | Cumprido              |
| Armazenamento dos testes     | Cumprido              |
| Acessibilidade               | Cumprido              |
| Banco de dados               | Cumprido              |
| Hospedagem                   | Cumprido              |
| Área empresarial             | Cumprido              |

---

## 4.6. Escopo

### Público-alvo

- Funcionários;
- Empresas;
- Profissionais de RH.

### Funcionalidades

- Cadastro;
- Login;
- Questionário comportamental;
- Processamento das respostas;
- Apresentação dos resultados;
- Armazenamento dos testes;
- Histórico de resultados;
- Configurações de acessibilidade;
- Funcionalidades destinadas ao ambiente empresarial.

### Delimitações

A Mentis apresenta resultados de caráter indicativo.

A plataforma não realiza diagnóstico médico ou psicológico e não emite laudos.

### Premissas

- O usuário deve possuir acesso à internet para utilizar a versão hospedada;
- O banco de dados deve estar disponível para o funcionamento das funcionalidades que dependem de persistência;
- As variáveis de ambiente devem estar configuradas corretamente.

### Restrições

- O projeto possui funcionalidades ainda parcialmente implementadas;
- Algumas funcionalidades planejadas não estão disponíveis na versão atual;
- Não foram considerados diagnósticos clínicos como parte do sistema.

### Fora do escopo

- Diagnóstico médico;
- Diagnóstico psicológico;
- Prescrição de tratamentos;
- Emissão de laudos;
- Substituição de profissionais de saúde.

---

## 4.7. Requisitos

### Requisitos funcionais

| ID   | Requisito      | Descrição                                      | Prioridade | Status                    | Evidência               |
| ---- | -------------- | ---------------------------------------------- | ---------- | ------------------------- | ----------------------- |
| RF01 | Cadastro       | Permitir cadastro de usuários                  | Alta       | Implementado              | Código                  |
| RF02 | Login          | Permitir autenticação                          | Alta       | Implementado              | Código                  |
| RF03 | Questionário   | Permitir realização do teste                   | Alta       | Implementado              | `/teste`                |
| RF04 | Análise        | Processar respostas                            | Alta       | Implementado              | `/analisar`             |
| RF05 | Resultado      | Exibir resultado                               | Alta       | Implementado              | `/resultado/<teste_id>` |
| RF06 | Histórico      | Armazenar testes realizados                    | Média      | Parcialmente implementado | Banco                   |
| RF07 | Área RH        | Permitir acompanhamento empresarial            | Média      | Parcialmente implementado | Código                  |
| RF08 | Acessibilidade | Disponibilizar configurações de acessibilidade | Média      | Implementado              | Interface               |

### Requisitos não funcionais

| ID    | Requisito       | Descrição                           | Prioridade | Status       | Evidência     |
| ----- | --------------- | ----------------------------------- | ---------- | ------------ | ------------- |
| RNF01 | Usabilidade     | Interface organizada                | Média      | Implementado | Interface     |
| RNF02 | Acessibilidade  | Recursos de acessibilidade          | Média      | Implementado | Configurações |
| RNF03 | Segurança       | Utilização de variáveis de ambiente | Alta       | Implementado | `.env`        |
| RNF04 | Disponibilidade | Aplicação hospedada na internet     | Média      | Implementado | Render        |


---

## 4.8. Regras de negócio

| ID   | Regra                                                                 | Funcionalidade | Status       |
| ---- | --------------------------------------------------------------------- | -------------- | ------------ |
| RN01 | O usuário precisa realizar cadastro/login para acessar o teste        | Autenticação   | Implementado |
| RN02 | As respostas do questionário são utilizadas para calcular o resultado | Questionário   | Implementado |
| RN03 | O resultado é classificado de acordo com faixas de percentual         | Resultado      | Implementado |
| RN04 | O resultado possui caráter indicativo e não representa diagnóstico    | Resultado      | Implementado |
| RN05 | O cadastro de funcionário possui idade mínima                         | Cadastro       | Implementado |
| RN06 | Os resultados dos testes são armazenados                              | Banco de dados | Implementado |
| RN07 | O sistema deve permitir novos testes                                  | Questionário   | Implementado |

---

## 4.9. Modelagem do sistema

A modelagem representa os principais usuários e fluxos da aplicação.

### Fluxo principal

```mermaid
flowchart TD
    A[Usuário] --> B[Cadastro / Login]
    B --> C[Questionário]
    C --> D[Envio das respostas]
    D --> E[Análise]
    E --> F[Resultado]
    F --> G[Histórico]
```

### Principais elementos

- Usuário;
- Empresa/RH;
- Cadastro;
- Login;
- Questionário;
- Análise;
- Resultado;
- Histórico.

O diagrama representa o fluxo principal conhecido da aplicação e não substitui diagramas UML formais quando estes forem necessários.

---

## 4.10. Arquitetura de software

# Estrutura do Banco de Dados

## Diagrama Entidade-Relacionamento (ERD)

```mermaid
erDiagram
    usuarios ||--o{ usuarios : "empresa_id"
    usuarios ||--o{ testes : "usuario_id"
    usuarios ||--o{ emotional_checkins : "usuario_id"
    testes ||--o{ respostas : "teste_id"
    testes ||--o{ resultados : "teste_id"
    perguntas ||--o{ respostas : "pergunta_id"
    resultados ||--o{ resultado_categorias : "resultado_id"
    resultados ||--o{ resultado_analises_ia : "resultado_id"

    usuarios {
        int4 id PK
        varchar email
        varchar senha
        varchar tipo_conta
        varchar nome "nullable"
        varchar sobrenome "nullable"
        varchar empresa "nullable"
        date data_nascimento "nullable"
        varchar cnpj "nullable"
        varchar whatsapp "nullable"
        varchar empresa_chave "nullable"
        int4 empresa_id FK "nullable"
    }

    emotional_checkins {
        int4 id PK
        int4 usuario_id FK
        int4 humor
        timestamptz data_registro
    }

    testes {
        int4 id PK
        int4 usuario_id FK
        timestamptz data_teste
    }

    perguntas {
        int4 id PK
        text texto
        varchar categoria
        int4 ordem
        json sub_concorda "nullable"
        json sub_discorda "nullable"
        numeric peso
        bool invertida
    }

    respostas {
        int4 id PK
        int4 teste_id FK
        int4 pergunta_id FK
        int4 resposta
    }

    resultados {
        int4 id PK
        int4 teste_id FK
        numeric percentual_geral
        varchar classificacao_geral
        timestamptz data_geracao
    }

    resultado_categorias {
        int4 id PK
        int4 resultado_id FK
        varchar categoria
        numeric percentual
        varchar classificacao
    }

    resultado_analises_ia {
        int4 id PK
        int4 resultado_id FK
        text texto "nullable"
        varchar status
        text erro "nullable"
        timestamptz atualizado_em
    }
```

---

## Dicionário de Dados

### `usuarios`

| Coluna | Tipo | Chave | Obrigatório | Descrição |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `int4` | PK | Sim | Identificador único do usuário |
| `email` | `varchar` | - | Sim | E-mail de acesso |
| `senha` | `varchar` | - | Sim | Senha criptografada |
| `tipo_conta` | `varchar` | - | Sim | Perfil ou nível de acesso |
| `nome` | `varchar` | - | Sim | Primeiro nome |
| `sobrenome` | `varchar` | - | Sim | Sobrenome |
| `empresa` | `varchar` | - | Sim | Nome da empresa vinculada |
| `data_nascimento` | `date` | - | Sim | Data de nascimento |
| `cnpj` | `varchar` | - | Sim | CNPJ da empresa |
| `whatsapp` | `varchar` | - | Não | Número de contato |
| `empresa_chave` | `varchar` | - | Sim | Chave/código da empresa |
| `empresa_id` | `int4` | FK | Sim | Autorreferência para `usuarios(id)` |

### `emotional_checkins`

| Coluna | Tipo | Chave | Obrigatório | Descrição |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `int4` | PK | Sim | Identificador do registro |
| `usuario_id` | `int4` | FK | Sim | Referência para `usuarios(id)` |
| `humor` | `int4` | - | Sim | Escala numérica de humor |
| `data_registro` | `timestamptz` | - | Sim | Data e hora do check-in |

### `testes`

| Coluna | Tipo | Chave | Obrigatório | Descrição |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `int4` | PK | Sim | Identificador da execução do teste |
| `usuario_id` | `int4` | FK | Sim | Referência para `usuarios(id)` |
| `data_teste` | `timestamptz` | - | Sim | Data e hora de realização |

### `perguntas`

| Coluna | Tipo | Chave | Obrigatório | Descrição |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `int4` | PK | Sim | Identificador da pergunta |
| `texto` | `text` | - | Sim | Enunciado da questão |
| `categoria` | `varchar` | - | Sim | Categoria avaliada |
| `ordem` | `int4` | - | Sim | Ordem de exibição |
| `sub_concorda` | `json` | - | Não | Metadados/subitens ao concordar |
| `sub_discorda` | `json` | - | Não | Metadados/subitens ao discordar |
| `peso` | `numeric` | - | Sim | Peso da questão no cálculo |
| `invertida` | `bool` | - | Sim | Indica se a pontuação é invertida |

### `respostas`

| Coluna | Tipo | Chave | Obrigatório | Descrição |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `int4` | PK | Sim | Identificador da resposta |
| `teste_id` | `int4` | FK | Sim | Referência para `testes(id)` |
| `pergunta_id` | `int4` | FK | Sim | Referência para `perguntas(id)` |
| `resposta` | `int4` | - | Sim | Valor selecionado pelo usuário |

### `resultados`

| Coluna | Tipo | Chave | Obrigatório | Descrição |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `int4` | PK | Sim | Identificador do resultado consolidado |
| `teste_id` | `int4` | FK | Sim | Referência para `testes(id)` |
| `percentual_geral` | `numeric` | - | Sim | Pontuação percentual total |
| `classificacao_geral` | `varchar` | - | Sim | Faixa/rótulo da classificação geral |
| `data_geracao` | `timestamptz` | - | Sim | Data e hora de geração |

### `resultado_categorias`

| Coluna | Tipo | Chave | Obrigatório | Descrição |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `int4` | PK | Sim | Identificador do resultado por categoria |
| `resultado_id` | `int4` | FK | Sim | Referência para `resultados(id)` |
| `categoria` | `varchar` | - | Sim | Nome da categoria |
| `percentual` | `numeric` | - | Sim | Pontuação percentual na categoria |
| `classificacao` | `varchar` | - | Sim | Faixa/rótulo na categoria |

### `resultado_analises_ia`

| Coluna | Tipo | Chave | Obrigatório | Descrição |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `int4` | PK | Sim | Identificador da análise gerada |
| `resultado_id` | `int4` | FK | Sim | Referência para `resultados(id)` |
| `texto` | `text` | - | Não | Conteúdo gerado pela IA |
| `status` | `varchar` | - | Sim | Estado do processamento (ex: pendente, concluído) |
| `erro` | `text` | - | Não | Mensagem de erro, caso falhe |
| `atualizado_em` | `timestamptz` | - | Sim | Última atualização do status |


## 4.11. Tecnologias utilizadas

| Tecnologia       | Versão identificada | Finalidade             | Evidência            |
| ---------------- | ------------------- | ---------------------- | -------------------- |
| Python           | —                   | Backend                | Código-fonte         |
| Flask            | 3.1.3               | Framework web          | `requirements.txt`   |
| Flask-SQLAlchemy | 3.1.1               | Integração com banco   | `requirements.txt`   |
| SQLAlchemy       | 2.1.1               | ORM                    | `requirements.txt`   |
| psycopg          | 3.3.6               | PostgreSQL             | `requirements.txt`   |
| python-dotenv    | —                   | Variáveis de ambiente  | Configuração         |
| PostgreSQL       | —                   | Banco de dados         | Supabase             |
| HTML             | —                   | Estrutura da interface | Templates            |
| CSS              | —                   | Estilização            | Arquivos CSS         |
| JavaScript       | —                   | Interações             | Arquivos JS          |
| Gunicorn         | —                   | Servidor da aplicação  | Configuração         |
| Supabase         | —                   | Banco hospedado        | Configuração         |
| Render           | —                   | Hospedagem             | Ambiente de produção |

---

## 4.12. Modelagem e desenvolvimento de banco de dados

A Mentis utiliza **PostgreSQL** através do Supabase.

O banco é utilizado para armazenar informações relacionadas aos usuários, empresas, perguntas, testes e resultados.

### Principais entidades

- Usuário;
- Empresa;
- Pergunta;
- Teste;
- Resultado.

### Modelo simplificado

```mermaid
erDiagram
    EMPRESA ||--o{ USUARIO : possui
    USUARIO ||--o{ TESTE : realiza
    TESTE ||--o{ RESULTADO : possui
    TESTE }o--o{ PERGUNTA : utiliza
```

### Operações

O sistema realiza operações de leitura e gravação de dados para cadastro, questionários e resultados.

A estrutura do banco sofreu alterações durante o desenvolvimento para acompanhar as mudanças realizadas no projeto.

---

## 4.13. Estrutura do código-fonte

A aplicação possui uma organização separando backend, templates, arquivos estáticos e configurações.

```text
Mentis/
├── app.py
├── requirements.txt
├── .env
├── backend/
├── templates/
├── static/
│   ├── css/
│   ├── js/
│   └── imagens/
└── README.md
```

| Componente         | Responsabilidade                      |
| ------------------ | ------------------------------------- |
| `app.py`           | Inicialização e execução da aplicação |
| `backend/`         | Funcionalidades do backend            |
| `templates/`       | Páginas HTML                          |
| `static/css/`      | Estilos                               |
| `static/js/`       | Scripts                               |
| `static/imagens/`  | Imagens                               |
| `requirements.txt` | Dependências                          |
| `.env`             | Variáveis de ambiente                 |

---

# 5. Gestão do Projeto — Trello

## 5.1. Metodologia de desenvolvimento

O Trello foi utilizado para organizar as tarefas e acompanhar o desenvolvimento do projeto.

A metodologia exata utilizada pela equipe não foi formalmente verificada como Scrum ou Kanban.

**Status:** Não verificado.

## 5.2. Organização do quadro

O quadro do Trello foi utilizado para organizar tarefas relacionadas ao desenvolvimento da Mentis.

A estrutura detalhada das listas, etiquetas e critérios de movimentação deve ser confirmada diretamente no quadro.

**Status:** Não verificado.

## 5.3. Backlog

| Tarefa          | Descrição                       | Responsável | Prazo | Situação     |
| --------------- | ------------------------------- | ----------- | ----- | ------------ |
| Desenvolvimento | Implementação da aplicação      | Equipe      | —     | Concluído    |
| Banco de dados  | Desenvolvimento da persistência | Guilherme      | —     | Concluído    |
| Interface       | Desenvolvimento das telas       | Luisa    | —     | Concluído    |
| Documentação    | Produção da documentação        | Isabela e Yago    | —     |Concluído|
| Hospedagem      | Publicação da aplicação         | Guilherme      | —     | Concluído    |

> Os responsáveis e prazos individuais devem ser confirmados no histórico real do Trello.

## 5.4. Planejamento e cronograma

O projeto passou por diferentes etapas de desenvolvimento, incluindo:

1. Planejamento;
2. Desenvolvimento da interface;
3. Desenvolvimento do backend;
4. Implementação do banco de dados;
5. Desenvolvimento do questionário;
6. Integração;
7. Hospedagem;
8. Documentação.

Datas e sprints específicas não foram verificadas.

## 5.5. Organização da equipe

A equipe é composta por:

- Guilherme;
- Luísa;
- Isabela;
- Yago.

A distribuição detalhada das responsabilidades deve ser baseada nos registros do Trello e GitHub.

## 5.6. Indicadores

Os indicadores de quantidade de cartões, tarefas concluídas, pendentes, atrasadas e atividades por integrante não foram calculados nesta versão por falta dos dados completos do Trello.

**Status:** Não verificado.

## 5.7. Planejamento versus execução

Durante o desenvolvimento ocorreram mudanças no escopo e na implementação.

Entre as principais alterações estão:

- Mudança na quantidade de perguntas;
- Alterações na estrutura do banco;
- Mudança de PostgreSQL local para Supabase;
- Alterações no sistema de pontuação;
- Desenvolvimento parcial da área de RH.

## 5.8. Evidências

As evidências do desenvolvimento devem ser compostas por:

- Screenshots do Trello;
- Cartões;
- Checklists;
- Histórico do GitHub;
- Commits;
- Pull requests, quando existentes.

---

# 6. Controle de versão — GitHub

O projeto utiliza Git e GitHub para controle de versão.

**Repositório:** `Guizindograu12/Mentis`

A branch principal utilizada é:

```text
main
```

O histórico contém alterações relacionadas ao desenvolvimento da aplicação, correções e preparação para hospedagem.

Entre as alterações conhecidas está a configuração do **Gunicorn** para execução da aplicação em ambiente de hospedagem.

A análise detalhada de todos os commits, branches, issues e pull requests depende da consulta ao histórico completo do repositório.

---

# 7. Matriz de rastreabilidade

| Requisito | Tarefa Trello | Componente/arquivo      | Teste                 | Evidência        | Status                    |
| --------- | ------------- | ----------------------- | --------------------- | ---------------- | ------------------------- |
| RF01      | Cadastro      | Cadastro                | Teste de cadastro     | Interface/código | Implementado              |
| RF02      | Login         | Login                   | Teste de login        | Interface/código | Implementado              |
| RF03      | Questionário  | `/teste`                | Realização do teste   | Interface/código | Implementado              |
| RF04      | Análise       | `/analisar`             | Envio de respostas    | Código           | Implementado              |
| RF05      | Resultado     | `/resultado/<teste_id>` | Consulta do resultado | Interface        | Implementado              |
| RF06      | Histórico     | Banco de dados          | Consulta de testes    | Banco            |  Implementado |
| RF07      | Área RH       | Backend/RH              | Acesso ao painel      | Código           | Implementado |

---

# 8. Guia de instalação e execução

## 8.1. Pré-requisitos

- Windows ou Linux;
- Python instalado;
- Git instalado;
- Acesso ao banco PostgreSQL/Supabase;
- Navegador atualizado.

## 8.2. Obtenção do projeto

```bash
git clone https://github.com/Guizindograu12/Mentis.git
cd Mentis
```

Também é possível obter o projeto por meio de download do repositório em formato ZIP.

## 8.3. Instalação das dependências

```bash
pip install -r requirements.txt
```

## 8.4. Configuração das variáveis de ambiente

Criar um arquivo `.env` na raiz do projeto.

As credenciais reais não devem ser publicadas no GitHub.

Exemplo:

```env
DATABASE_URL=sua_url_do_banco
SECRET_KEY=sua_chave_secreta
```

## 8.5. Execução

```bash
python app.py
```

Depois, acessar a aplicação pelo endereço local configurado pelo Flask.

## 8.6. Produção

A aplicação publicada utiliza **Gunicorn** para execução no ambiente do Render.

## 8.7. Problemas comuns

### Dependência não encontrada

Executar:

```bash
pip install -r requirements.txt
```

### Banco de dados não conecta

Verificar:

- `DATABASE_URL`;
- disponibilidade do Supabase;
- credenciais;
- conexão com a internet.

---

# 9. Apresentação visual do sistema — Screenshots

As capturas reais da aplicação devem ser armazenadas na pasta:

```text
docs/
└── screenshots/
    ├── sistema/
    └── gestao/
```

### Capturas previstas

- Página inicial;
- Login;
- Cadastro;
- Questionário;
- Resultado;
- Configurações;
- Área empresarial/RH.

### Exemplo

```markdown
### Figura 1 — Página inicial

![Página inicial](docs/screenshots/sistema/01-home.png)

Descrição: página inicial da plataforma Mentis.
```

As imagens devem representar a aplicação real. Mockups ou imagens geradas não devem ser utilizados como substitutos das evidências do sistema.

---

# 10. Manual do usuário

## 10.1. Cadastro

1. Acessar a página de cadastro.
2. Selecionar o tipo de usuário.
3. Preencher os dados solicitados.
4. Confirmar as informações.
5. Finalizar o cadastro.

## 10.2. Login

1. Acessar a página de login.
2. Informar e-mail e senha.
3. Confirmar o acesso.

## 10.3. Realização do teste

1. Acessar a área do teste.
2. Responder às perguntas.
3. Enviar as respostas.
4. Aguardar o processamento.
5. Visualizar o resultado.

## 10.4. Resultado

Após o processamento, o sistema apresenta uma classificação relacionada às respostas fornecidas.

O resultado possui caráter indicativo e não representa diagnóstico.

## 10.5. Configurações

A área de configurações disponibiliza opções relacionadas à acessibilidade e aparência da aplicação.

Entre elas estão:

- Zoom;
- Alto contraste;
- Redução de animações;
- Fonte para dislexia;
- Tema claro/escuro;
- Restauração das configurações.

---

# 11. Testes de software

Os testes devem verificar as principais funcionalidades da aplicação.

| ID  | Requisito | Cenário        | Entrada                   | Resultado esperado   | Status         |
| --- | --------- | -------------- | ------------------------- | -------------------- | -------------- |
| T01 | RF01      | Cadastro       | Dados válidos             | Usuário cadastrado   | Verificado |
| T02 | RF02      | Login          | Credenciais válidas       | Usuário autenticado  | Verificado |
| T03 | RF03      | Questionário   | Respostas válidas         | Teste enviado        | Verificado |
| T04 | RF04      | Análise        | Respostas do teste        | Resultado calculado  | Verificado |
| T05 | RF05      | Resultado      | Teste realizado           | Resultado exibido    | Verificado |
| T06 | RF06      | Histórico      | Teste existente           | Dados consultados    | Verificado |
| T07 | RNF02     | Acessibilidade | Alteração de configuração | Interface modificada | Verificado |


---

# 12. Segurança da informação e privacidade

A aplicação utiliza variáveis de ambiente para armazenar informações sensíveis de configuração.

O arquivo `.env` não deve ser publicado contendo credenciais reais.

Entre os pontos relacionados à segurança estão:

- Autenticação;
- Controle de acesso;
- Validação de dados;
- Proteção das credenciais;
- Comunicação com banco de dados;
- Tratamento de informações pessoais.

Uma auditoria completa de segurança, incluindo testes específicos contra SQL Injection, XSS, CSRF e outras vulnerabilidades, não foi realizada nesta análise.

**Status da auditoria de segurança:** Não verificado.

A Mentis trabalha com dados pessoais e, portanto, deve considerar princípios relacionados à **LGPD**, especialmente quanto à necessidade, segurança e proteção das informações armazenadas.

---

# 13. Usabilidade e acessibilidade

A interface da Mentis foi desenvolvida buscando uma utilização simples e organizada.

Foram implementados recursos relacionados a:

- Zoom;
- Alto contraste;
- Redução de animações;
- Fonte para dislexia;
- Tema claro/escuro;
- Restauração das configurações.

A avaliação formal de acessibilidade utilizando ferramentas específicas não foi realizada.

**Status:** Parcialmente verificado.

---

# 14. Implantação, infraestrutura e redes

A aplicação utiliza uma arquitetura composta por:

```text
Usuário
   ↓
Internet
   ↓
Render
   ↓
Aplicação Flask
   ↓
Supabase
   ↓
PostgreSQL
```

### Ambiente de desenvolvimento

Durante o desenvolvimento foram utilizados computadores locais com Python e PostgreSQL em determinadas etapas.

### Ambiente de produção

A aplicação foi publicada no **Render**.

O banco de dados utilizado atualmente é o **PostgreSQL através do Supabase**.

### Comunicação

A comunicação ocorre por meio da aplicação web e das conexões entre o backend e o banco de dados.

---

# 15. Integração dos conhecimentos do curso

| Componente curricular  | Conhecimento mobilizado      | Aplicação no projeto         | Evidência    |
| ---------------------- | ---------------------------- | ---------------------------- | ------------ |
| Programação            | Python e lógica              | Desenvolvimento do backend   | Código       |
| Programação Web        | HTML, CSS e JavaScript       | Desenvolvimento da interface | Frontend     |
| Banco de Dados         | PostgreSQL e SQL             | Armazenamento de informações | Supabase     |
| Engenharia de Software | Requisitos e organização     | Planejamento do sistema      | Documentação |
| Metodologias Ágeis     | Organização de tarefas       | Utilização do Trello         | Trello       |
| Sistemas Operacionais  | Ambiente de desenvolvimento  | Execução local               | Computador   |
| Redes                  | Comunicação cliente-servidor | Aplicação web                | Render       |
| Segurança              | Proteção de credenciais      | Variáveis de ambiente        | `.env`       |

---

# 16. Memorial de desenvolvimento

O desenvolvimento da Mentis passou por diferentes etapas e alterações.

Inicialmente foram planejadas diferentes estruturas para o questionário e banco de dados. Durante o desenvolvimento, essas estruturas foram modificadas para atender às necessidades do projeto.

Entre as principais alterações estão:

- Alteração da quantidade de perguntas;
- Remoção de perguntas condicionais;
- Alteração da estrutura do questionário;
- Mudança do banco PostgreSQL local para Supabase;
- Desenvolvimento da área empresarial;
- Preparação da aplicação para hospedagem;
- Inclusão do Gunicorn;
- Desenvolvimento de recursos de acessibilidade.

Essas alterações fazem parte da evolução do projeto.

---

# 17. Integração de inteligência artificial
    
# 17.1. Objetivo da integração
A Mentis utiliza inteligência artificial como recurso complementar à análise dos resultados obtidos por meio do questionário comportamental.
A integração foi desenvolvida utilizando a API da Groq, responsável por disponibilizar modelos de linguagem que processam as informações enviadas pela aplicação e retornam uma análise textual.
O objetivo dessa funcionalidade é complementar os resultados quantitativos apresentados pela plataforma, oferecendo uma interpretação textual organizada sobre os aspectos avaliados.
A análise gerada possui caráter informativo e não representa diagnóstico médico ou psicológico.

# 17.2. Preparação dos dados
Após a conclusão do questionário, as respostas fornecidas pelo usuário são processadas pelo backend da aplicação.
Durante essa etapa, o sistema organiza as informações necessárias para a análise, considerando os valores originalmente selecionados e os valores interpretados conforme as regras de pontuação.
As perguntas possuem pesos específicos, e aquelas identificadas como invertidas recebem tratamento próprio para que sua interpretação corresponda ao sentido estabelecido no questionário.
Essas informações são organizadas e utilizadas como contexto para a geração da análise textual.

# 17.3. Comunicação com a API Groq
A comunicação com o serviço de inteligência artificial é realizada pelo backend, utilizando a biblioteca oficial groq para Python.
A aplicação envia as informações preparadas à API, que processa a solicitação por meio de um modelo de linguagem e retorna um conteúdo textual.
A chave de autenticação da API é armazenada em uma variável de ambiente, evitando sua exposição diretamente no código-fonte.

# 17.4. Armazenamento e recuperação da análise
Após o processamento, o texto gerado é armazenado no banco de dados PostgreSQL, na tabela resultado_analises_ia.
Essa tabela mantém informações relacionadas ao resultado, ao conteúdo da análise, ao estado do processamento, a possíveis erros e à data de atualização.
A persistência permite que a aplicação recupere uma análise já produzida quando o usuário acessa novamente seu relatório, evitando a necessidade de solicitar uma nova geração à API a cada visualização.

# 17.5. Tratamento de falhas
A integração considera a possibilidade de falhas na comunicação com o serviço externo, como indisponibilidade da API ou problemas de autenticação.
Nessas situações, a aplicação possui um mecanismo de tratamento para evitar que a indisponibilidade do serviço externo impeça a apresentação do relatório principal.
Quando não é possível obter uma análise gerada pela IA, o sistema pode utilizar um texto alternativo de caráter informativo.

# 17.6. Limitações da integração
A análise textual depende da disponibilidade do serviço externo e das respostas fornecidas pelo modelo de linguagem.
Por esse motivo, o conteúdo gerado é tratado como informação complementar, não devendo ser considerado uma avaliação clínica, diagnóstico ou substituto de acompanhamento profissional.


# 18. Participação individual

| Integrante | Responsabilidades            | Atividades registradas | Entregas    | Evidências    |
| ---------- | ---------------------------- | ---------------------- | ----------- | ------------- |
| Guilherme  | Desenvolvimento e integração | A confirmar            | A confirmar | GitHub/Trello |
| Luísa      | Desenvolvimento da interface            | A confirmar            | A confirmar | GitHub/Trello |
| Isabela    | Documentação             | A confirmar            | A confirmar | GitHub |
| Yago       | Documentação           | A confirmar            | A confirmar | GitHub/Trello |

> A distribuição individual deve ser confirmada através dos registros reais do GitHub e Trello.

---

# 19. Resultados alcançados

A Mentis possui uma aplicação web desenvolvida utilizando Python e Flask, com banco de dados PostgreSQL através do Supabase e hospedagem no Render.

Entre os resultados alcançados estão:

- Interface web desenvolvida;
- Cadastro;
- Login;
- Questionário comportamental;
- Processamento das respostas;
- Apresentação dos resultados;
- Armazenamento dos testes;
- Recursos de acessibilidade;
- Banco de dados;
- Hospedagem da aplicação.

Algumas funcionalidades, principalmente relacionadas ao ambiente empresarial/RH, permanecem parcialmente implementadas.

---

# 20. Trabalhos futuros

As principais possibilidades de evolução são:

1. Finalizar as funcionalidades da área de Empresa/RH;
2. Aprimorar o histórico de resultados;
3. Finalizar o sistema de pontuação planejado;
4. Ampliar os testes automatizados;
5. Realizar testes completos de segurança;
6. Melhorar a acessibilidade;
7. Ampliar a documentação técnica;
8. Melhorar o acompanhamento dos resultados;
9. Aprimorar a experiência do usuário.

---

# 21. Conclusão

A Mentis permitiu o desenvolvimento de uma aplicação web voltada ao acompanhamento indicativo do bem-estar emocional.

Durante o projeto foram aplicados conhecimentos relacionados a programação, desenvolvimento web, banco de dados, engenharia de software, controle de versão, hospedagem e organização de projetos.

A aplicação possui funcionalidades principais implementadas, embora algumas funcionalidades planejadas ainda estejam parcialmente desenvolvidas ou necessitem de validação.

O projeto também proporcionou experiência prática no desenvolvimento e publicação de uma aplicação web, além da integração entre frontend, backend e banco de dados.

---

# 22. Referências

As principais referências utilizadas no desenvolvimento incluem as documentações oficiais das tecnologias utilizadas.

- Python — documentação oficial.
- Flask — documentação oficial.
- SQLAlchemy — documentação oficial.
- PostgreSQL — documentação oficial.
- Supabase — documentação oficial.
- Render — documentação oficial.
- GitHub — documentação oficial.
- Git — documentação oficial.

---

# 23. Glossário

| Termo          | Significado                                                                        |
| -------------- | ---------------------------------------------------------------------------------- |
| **Backend**    | Parte do sistema responsável pelo processamento e regras da aplicação.             |
| **Frontend**   | Parte visual e interativa apresentada ao usuário.                                  |
| **Flask**      | Framework Python utilizado para desenvolvimento web.                               |
| **PostgreSQL** | Sistema de gerenciamento de banco de dados relacional.                             |
| **Supabase**   | Plataforma utilizada para disponibilização do banco PostgreSQL.                    |
| **Render**     | Plataforma utilizada para hospedagem da aplicação.                                 |
| **Git**        | Sistema de controle de versão.                                                     |
| **GitHub**     | Plataforma para hospedagem e colaboração em repositórios Git.                      |
| **API**        | Interface utilizada para comunicação entre sistemas ou componentes.                |
| **ORM**        | Técnica que permite trabalhar com banco de dados por meio de objetos da aplicação. |
| **Deploy**     | Processo de disponibilização de uma aplicação em um ambiente de execução.          |
| **RH**         | Recursos Humanos.                                                                  |
| **LGPD**       | Lei Geral de Proteção de Dados Pessoais.                                           |

---

# 24. Requisitos de apresentação

A documentação foi estruturada em Markdown para utilização no GitHub.

São utilizados:

- Títulos hierárquicos;
- Tabelas;
- Blocos de código;
- Diagramas Mermaid;
- Links;
- Screenshots;
- Referências cruzadas;
- Organização por seções.

As imagens devem utilizar caminhos relativos ao repositório.

Exemplo:

```markdown
![Página inicial](docs/screenshots/sistema/01-home.png)
```

A documentação deve evitar informações promocionais sem evidência e não deve apresentar funcionalidades planejadas como implementadas.

---

# 25. Entregáveis

Os principais entregáveis da documentação são:

```text
documentacao/
├── README.md
├── validacao-documentacao.md
├── pendencias.md
└── docs/
    ├── screenshots/
    │   ├── sistema/
    │   └── gestao/
    └── diagramas/
```

### README.md

Documento principal contendo a documentação técnica e acadêmica do projeto.

### validacao-documentacao.md

Arquivo destinado ao registro das verificações realizadas, divergências, testes, limitações e informações não verificadas.

### pendencias.md

Lista de pendências identificadas durante a documentação.

### docs/screenshots/

Diretório destinado às capturas reais da aplicação e do processo de desenvolvimento.

### docs/diagramas/

Diretório destinado aos diagramas utilizados na documentação.

