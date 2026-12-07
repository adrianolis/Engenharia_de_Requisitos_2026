# 📚 Engenharia de Requisitos — 2026

Repositório acadêmico destinado ao armazenamento das atividades práticas, materiais de estudo, pesquisas, documentações e projetos desenvolvidos durante a disciplina de Engenharia de Requisitos.

## 🎓 Informações acadêmicas

- **Instituição:** Centro Universitário de Brasília (CEUB)
- **Curso:** Engenharia de Software
- **Disciplina:** Engenharia de Requisitos
- **Professora:** Kadidja
- **Aluno:** Adriano Lisarb Guzman Moura Batista
- **Ano:** 2026

## 🎯 Objetivo do repositório

Documentar os conhecimentos adquiridos ao longo da disciplina, abordando os fundamentos da Engenharia de Requisitos, análise de negócios, gerenciamento de processos, elicitação, documentação, validação e gerenciamento de requisitos, incluindo sua aplicação em metodologias ágeis.

## 🔗 Acessos

| Recurso | Link |
|---|---|
| Repositório no GitHub | [adrianolis/Engenharia_de_Requisitos_2026](https://github.com/adrianolis/Engenharia_de_Requisitos_2026) |
| Projeto Clubify — GitHub Pages | [Acessar página no GitHub Pages](https://adrianolis.github.io/Engenharia_de_Requisitos_2026/Unidade5_ProcessoDeProducaoDeRequisitos/clubify/) |
| Código-fonte da aplicação | [Pasta Clubify](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/) |
| Protótipo no Figma | [Acessar protótipo](https://www.figma.com/proto/ndmYmNI4wDaGU2mhLOdiZI/Clubify?node-id=0-1&t=66AfOE5Mjmh60eMG-1) |
| Documentação em PDF — casos de uso | [Acessar documentação](https://github.com/adrianolis/Engenharia_de_Requisitos_2026/blob/main/Unidade5_ProcessoDeProducaoDeRequisitos/Do_Requisito_ao_Diagrama_de_Casos_de_Uso_Unidade5.pdf) |
| Avaliação da Comunidade | [Documento/formulário preenchido](https://docs.google.com/document/d/1tb9uMr6w3YE9ZPiW28o3fFvi6VuDddGvyLjPoqFM_rg/edit?usp=sharing) |
| Repositório original da equipe | [GitHub da Erica](https://github.com/ericasilva9/Engenharia-de-Requisitos) |

> O link direto do PDF consolidado do projeto ainda precisa ser confirmado. Os demais documentos podem ser consultados na [Unidade 5](Unidade5_ProcessoDeProducaoDeRequisitos/).

## 🎯 Projeto final — Clubify

O **Clubify** é um protótipo web de gestão de sócios desenvolvido como projeto acadêmico. A solução demonstra o cadastro de sócios, consulta de modalidades, inscrição em atividades, acompanhamento de mensalidades e documentos, além da administração de sócios, modalidades e turmas.

A documentação completa da aplicação está em [Unidade 5/clubify/README.md](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/README.md).

### Integrantes da equipe

- Adriano Lisarb Guzman Moura Batista
- Erica Pereira Da Silva
- Ana Beatriz De Almeida Ramos
- Christian Calebe Ferreira Campos Silva

### Documento de Visão

#### Problema

A gestão manual ou dispersa das informações de sócios dificulta o cadastro, o acompanhamento das modalidades, mensalidades e documentos, além de gerar erros, retrabalho e baixa visibilidade sobre a situação dos usuários.

#### Objetivos

- Centralizar as informações dos sócios.
- Simplificar o cadastro e a inscrição em modalidades esportivas.
- Facilitar consultas sobre horários, mensalidades e documentos.
- Apoiar a administração de sócios, modalidades e turmas.
- Demonstrar requisitos de acessibilidade em uma interface clara e responsiva.

#### Escopo

**Dentro do escopo:**

- Página pública com apresentação do clube, modalidades e informações institucionais.
- Cadastro de sócio em etapas.
- Seleção de modalidade e registro de avaliação física/acessibilidade.
- Área do sócio para consulta de dados, mensalidades e documentos.
- Área administrativa para sócios, modalidades, turmas e pagamentos simulados.
- Persistência local com JSON e `localStorage`.

**Fora do escopo:**

- Banco de dados de produção.
- Integração financeira real.
- Autenticação institucional.
- Envio real de documentos.
- Armazenamento real de dados pessoais ou médicos.

#### Proposta de solução

O Clubify é um protótipo estático e responsivo desenvolvido com HTML, CSS e JavaScript. Os dados são simulados para validar os fluxos e a interface sem exigir servidor ou banco de dados.

Documentos relacionados:

- [README da aplicação](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/README.md)
- [Consultar documentação da Unidade 5](Unidade5_ProcessoDeProducaoDeRequisitos/)
- [Lean Canvas](Unidade5_ProcessoDeProducaoDeRequisitos/Lean%20Canvas.jpeg)

### Personas

Os perfis dos usuários e suas necessidades estão definidos no documento **Atores e suas funcionalidades**:

- [Atores e suas funcionalidades](Unidade5_ProcessoDeProducaoDeRequisitos/Atores%20e%20suas%20funcionalidades.pdf)
- [Consultar documentação da Unidade 5](Unidade5_ProcessoDeProducaoDeRequisitos/)

Perfis representados (os públicos do clube incluem discentes, docentes e colaboradores):

- **Candidata a sócia:** deseja conhecer modalidades, realizar o cadastro, escolher uma atividade e acompanhar sua situação no clube.
- **Sócia:** deseja consultar mensalidades, documentos, dados cadastrais e informações de acessibilidade.
- **Administradora:** deseja cadastrar e consultar sócios, gerenciar modalidades, turmas, horários, documentos e pagamentos simulados.

Evidências no projeto:

- [Fluxo de cadastro](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html)
- [Painel do sócio](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/painel-socio.html)
- [Área administrativa](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/socios.html)

### Jornada do Usuário

#### Jornada da candidata a sócia

1. Acessa a página inicial e conhece o Clubify.
2. Consulta modalidades, horários e mensalidades.
3. Inicia o cadastro e informa seus dados pessoais.
4. Seleciona modalidade e turma.
5. Registra avaliação física e necessidades de acessibilidade.
6. Simula o envio de documentos.
7. Revisa os dados e recebe a confirmação da inscrição.
8. Acessa a área do sócio para acompanhar a situação.

#### Jornada da administradora

1. Acessa o painel administrativo.
2. Consulta ou cadastra sócios.
3. Consulta dados e documentos.
4. Atualiza modalidades, turmas, horários e vagas.
5. Consulta valores e registra pagamentos simulados.

Evidências:

- [Página inicial](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/index.html)
- [Consulta de modalidades](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/modalidades.html)
- [Cadastro](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html)
- [Painel do sócio](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/painel-socio.html)
- [Gestão de sócios](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/socios.html)
- [Gestão de modalidades](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/modalidades.html)
- [Gestão de valores](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/valores.html)

### Backlog Estimado

Os pontos representam uma estimativa relativa de esforço: **1 = baixa**, **3 = média** e **5 = alta complexidade**.

| ID | Requisito | Prioridade | Estimativa |
|---|---|---|---:|
| RF01 | Cadastro de sócios | Must | 5 pontos |
| RF02 | Consulta de modalidades | Must | 3 pontos |
| RF03 | Consulta de horários e mensalidades | Must | 3 pontos |
| RF04 | Inscrição em modalidade | Must | 5 pontos |
| RF05 | Área do sócio | Must | 5 pontos |
| RF06 | Gestão administrativa de sócios | Must | 5 pontos |
| RF07 | Gestão de modalidades e turmas | Should | 5 pontos |
| RF08 | Validação simulada de documentos | Should | 3 pontos |
| RF09 | Registro simulado de pagamentos | Should | 3 pontos |
| RF10 | Avaliação física e acessibilidade | Could | 3 pontos |
| RF11 | Banco de dados real | Won't | Fora do escopo |
| RF12 | Integração financeira real | Won't | Fora do escopo |

Artefato relacionado:

- [Matriz MoSCoW](Unidade4_CaracterizacaoEngenhariaRequisitos/Atividade_Pratica_Clinica_VidaMais_Unidade4_MoSCoW.pdf)

### Avaliação da Comunidade

A avaliação da comunidade foi realizada por meio de um documento público no Google Docs:

- [Documento/formulário preenchido](https://docs.google.com/document/d/1tb9uMr6w3YE9ZPiW28o3fFvi6VuDddGvyLjPoqFM_rg/edit?usp=sharing)
- [Referência no README da aplicação](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/README.md)

O formulário é mantido no Google Docs; sua consulta depende das permissões de compartilhamento.

### Rastreabilidade

| Requisito | História de usuário | Critério de aceitação | Evidência |
|---|---|---|---|
| RF01 — Cadastro | Como candidata a sócia, quero criar meu cadastro para me inscrever no clube. | Dados obrigatórios são aceitos e o cadastro fica disponível. | [Cadastro](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html) |
| RF02 — Modalidades | Como usuária, quero consultar modalidades para escolher uma atividade. | Modalidades são exibidas com informações correspondentes. | [Modalidades](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/modalidades.html) |
| RF03 — Horários e mensalidades | Como sócia, quero consultar horários e mensalidades. | Horário e valor correspondem à modalidade selecionada. | [Painel do sócio](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/painel-socio.html) |
| RF04 — Inscrição | Como candidata a sócia, quero realizar minha inscrição. | A inscrição é criada e exibida na área do sócio. | [Cadastro](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html) |
| RF05 — Área do sócio | Como sócia, quero acompanhar minha situação administrativa. | Dados, mensalidades e documentos ficam acessíveis. | [Painel do sócio](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/painel-socio.html) |
| RF06 — Administração | Como administradora, quero gerenciar sócios. | A administradora consulta e altera registros simulados. | [Gestão de sócios](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/socios.html) |
| RF07 — Modalidades e turmas | Como administradora, quero atualizar turmas e vagas. | Alterações ficam disponíveis na consulta pública. | [Gestão de modalidades](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/modalidades.html) |
| RF08 — Documentos | Como administradora, quero consultar documentos. | A situação documental pode ser consultada e alterada. | [Detalhe do sócio](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/socio-detalhe.html) |
| RF09 — Pagamentos | Como administradora, quero registrar mensalidades. | A situação da mensalidade fica disponível ao sócio. | [Gestão de valores](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/valores.html) |
| RF10 — Avaliação física e acessibilidade | Como candidata a sócia, quero informar minhas condições físicas e necessidades de acessibilidade. | O fluxo de cadastro permite registrar essas informações. | [Cadastro](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html) |

RF11 e RF12 estão fora do escopo e não possuem entregas de implementação. Os critérios acima descrevem o comportamento esperado; os links indicam os artefatos associados, não constituindo por si só comprovação de testes.

Diagramas relacionados:

- [Diagrama de casos de uso](Unidade5_ProcessoDeProducaoDeRequisitos/Diagrama%20de%20caso%20de%20uso.png)
- [Diagrama de classes](Unidade5_ProcessoDeProducaoDeRequisitos/Diagrama%20de%20classes.png)
- [Do requisito ao diagrama de casos de uso](https://github.com/adrianolis/Engenharia_de_Requisitos_2026/blob/main/Unidade5_ProcessoDeProducaoDeRequisitos/Do_Requisito_ao_Diagrama_de_Casos_de_Uso_Unidade5.pdf)

## 📚 Atividades por unidade

| Unidade | Conteúdo | Link |
|---|---|---|
| Unidade 1 | Visão geral da Engenharia de Requisitos | [Pasta da Unidade 1](Unidade1_Visao_geral_EngenhariaRequisitos/) |
| Unidade 2 | Análise de negócio — IIBA e BABOK | [Pasta da Unidade 2](Unidade2_AnaliseDeNegocio/) |
| Unidade 3 | BPM e CBOK | [Pasta da Unidade 3](Unidade3_GerenciamentoProcessosNegocio/) |
| Unidade 4 | Técnica MoSCoW | [Pasta da Unidade 4](Unidade4_CaracterizacaoEngenhariaRequisitos/) — [Matriz MoSCoW](Unidade4_CaracterizacaoEngenhariaRequisitos/Atividade_Pratica_Clinica_VidaMais_Unidade4_MoSCoW.pdf) |
| Unidade 5 | Produção de requisitos, UML e projeto final | [Pasta da Unidade 5](Unidade5_ProcessoDeProducaoDeRequisitos/) |
| Unidade 6 | Processo de gerenciamento de requisitos — história em quadrinhos | [Pasta da Unidade 6](Unidade6_ProcessoGerenciamentoRequisitos/) — [História em quadrinhos](Unidade6_ProcessoGerenciamentoRequisitos/Imagens/historia%20em%20quadrinho.md) |
| Unidade 7 | Engenharia de Requisitos no contexto ágil | [Pasta da Unidade 7](Unidade7_EngenhariaRequisitosContextoAgil/) — [Documento](Unidade7_EngenhariaRequisitosContextoAgil/Gest%C3%A3o%20%C3%81gil%20de%20Software.md) |

## 🗂️ Artefatos complementares

- [História em quadrinhos](Unidade6_ProcessoGerenciamentoRequisitos/Imagens/historia%20em%20quadrinho.md)
- [Quadrinhos — imagens](Unidade6_ProcessoGerenciamentoRequisitos/Imagens/)
- [Gestão ágil de software](Unidade7_EngenhariaRequisitosContextoAgil/Gest%C3%A3o%20%C3%81gil%20de%20Software.md)
- [Matriz MoSCoW](Unidade4_CaracterizacaoEngenhariaRequisitos/Atividade_Pratica_Clinica_VidaMais_Unidade4_MoSCoW.pdf)
- [Diagrama de casos de uso](Unidade5_ProcessoDeProducaoDeRequisitos/Diagrama%20de%20caso%20de%20uso.png)
- [Diagrama de classes](Unidade5_ProcessoDeProducaoDeRequisitos/Diagrama%20de%20classes.png)
- [Lean Canvas](Unidade5_ProcessoDeProducaoDeRequisitos/Lean%20Canvas.jpeg)
- [Edital do Clubify](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/assets/edital-clubify.pdf)
- [Consultar documentação da Unidade 5](Unidade5_ProcessoDeProducaoDeRequisitos/)
- [Atores e suas funcionalidades](Unidade5_ProcessoDeProducaoDeRequisitos/Atores%20e%20suas%20funcionalidades.pdf)

## 🗂️ Estrutura atual do repositório

```text
.
├── Unidade1_Visao_geral_EngenhariaRequisitos/
│   ├── atividade.md
│   └── readme.md
├── Unidade2_AnaliseDeNegocio/
│   ├── MapaMentalBabok.md
│   ├── Readme.md
│   └── ReferênciasdoMapaMental.md
├── Unidade3_GerenciamentoProcessosNegocio/
│   ├── Atividade_Pratica_Engenharia_Requisitos_Clinica_VidaMais.pdf
│   └── readme.md
├── Unidade4_CaracterizacaoEngenhariaRequisitos/
│   ├── Atividade_Pratica_Clinica_VidaMais_Unidade4_MoSCoW.pdf
│   └── readme.md
├── Unidade5_ProcessoDeProducaoDeRequisitos/
│   ├── clubify/
│   ├── Atores e suas funcionalidades.pdf
│   ├── Diagrama de caso de uso.png
│   ├── Diagrama de classes.png
│   ├── Do_Requisito_ao_Diagrama_de_Casos_de_Uso_Unidade5.pdf
│   ├── Lean Canvas.jpeg
│   ├── Readme.md
│   └── TecnicaDeEstudo_do_artigo.md
├── Unidade6_ProcessoGerenciamentoRequisitos/
│   ├── Imagens/
│   │   ├── historia em quadrinho.md
│   │   └── quadrinho-1.png.jpg a quadrinho-6.png.jpg
│   └── readme.md
├── Unidade7_EngenhariaRequisitosContextoAgil/
│   ├── Gestão Ágil de Software.md
│   └── readme.md
├── LICENSE
└── README.md
```

## 🛠️ Ferramentas e tecnologias utilizadas

- Git e GitHub;
- Markdown;
- HTML, CSS e JavaScript;
- Figma;
- UML;
- Microsoft Word e PowerPoint.

## 📖 Conhecimentos desenvolvidos

- Fundamentos da Engenharia de Requisitos;
- Análise e modelagem de processos de negócio;
- Identificação das necessidades dos stakeholders;
- Elicitação, análise e especificação de requisitos;
- Modelagem e prototipação de sistemas;
- Validação e gerenciamento de requisitos;
- Metodologias ágeis e Scrum;
- Histórias de usuário e critérios de aceite;
- Story Points e planejamento de Sprints.

## 📊 Progresso da disciplina

- [x] Unidade 1
- [x] Unidade 2
- [x] Unidade 3
- [x] Unidade 4
- [x] Unidade 5
- [x] Unidade 6
- [x] Unidade 7

**Status do repositório: atividades organizadas.**

## 📄 Licença

Este repositório possui finalidade acadêmica e educacional, conforme a licença [CC0 1.0 Universal](./LICENSE).

---

Desenvolvido por Adriano Lisarb Guzman Moura Batista — Engenharia de Software | CEUB — 2026.
