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
| Matriz MoSCoW — Clubify | [Acessar PDF](Unidade4_CaracterizacaoEngenhariaRequisitos/Atividade_Pratica_Clubify_Unidade4_MoSCoW.pdf) |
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

Perfis de referência (personas sintéticas propostas a partir dos públicos da documentação, não entrevistas individuais):

| Perfil | Características | Necessidades | Expectativas |
|---|---|---|---|
| Discente | Estudante com rotina de aulas | Consultar horários, vagas e valores | Inscrição autônoma em atividade compatível com sua rotina |
| Docente | Professor vinculado à instituição | Consultar modalidades e regras | Informações claras e acompanhamento da inscrição |
| Colaborador | Funcionário da instituição | Identificar atividades elegíveis e mensalidades | Cadastro simples e consulta de documentos |
| Administrador | Responsável pela gestão do clube | Organizar sócios, turmas, vagas e pagamentos | Controle centralizado e informações consistentes |

A documentação apresenta uma divergência: a introdução menciona exclusivamente colaboradores e docentes, mas a lista de perfis e o RF08 incluem discentes. Adota-se aqui a lista de perfis e o RF08, sujeito à confirmação da equipe.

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

Priorização proposta na atividade MoSCoW da Unidade 4, com esforço relativo em Story Points (1 muito baixo, 2 baixo, 3 médio, 5 alto, 8 muito alto). As estimativas precisam de validação da equipe.

| ID | Requisito | Prioridade | Estimativa |
|---|---|---|---:|
| RF01 | Página inicial | Must | 3 pontos |
| RF02 | Consulta de modalidades | Must | 3 pontos |
| RF03 | Regras e contato | Must | 2 pontos |
| RF04 | Cadastro de sócios | Must | 5 pontos |
| RF05 | Login simulado | Must | 3 pontos |
| RF07 | Inscrição em modalidade | Must | 5 pontos |
| RF08 | Verificação de elegibilidade | Must | 3 pontos |
| RF09 | Cálculo de mensalidades | Must | 3 pontos |
| RF10 | Envio simulado de atestado médico | Must | 3 pontos |
| RF11 | Consulta de inscrições e mensalidades | Must | 5 pontos |
| RF13 | Gerenciamento de sócios | Must | 5 pontos |
| RF14 | Gerenciamento de modalidades e turmas | Must | 5 pontos |
| RF15 | Validação de atestados e registro de pagamentos | Must | 5 pontos |
| RF19 | Avaliação física obrigatória | Must | 5 pontos |
| RF20 | Registro de necessidades de acessibilidade | Must | 3 pontos |
| RF22 | Limitação de alunos por professor | Must | 3 pontos |
| RF23 | Bloqueio de inscrições em turmas lotadas | Must | 3 pontos |
| RF24 | Orientações de segurança da piscina | Must | 2 pontos |
| RF12 | Edição de dados cadastrais | Should | 3 pontos |
| RF16 | Avisos e orientações | Should | 2 pontos |
| RF17 | Informações detalhadas sobre modalidades | Should | 3 pontos |
| RF21 | Consulta do status de acessibilidade | Should | 3 pontos |
| RF25 | Configuração dos valores das mensalidades | Should | 5 pontos |
| RF06 | Recuperação simulada de senha | Could | 3 pontos |
| RF18 | Ícone Saiba mais | Could | 2 pontos |

**Resumo:** 18 Must, 5 Should e 2 Could. Won’t Have: banco de dados real, servidor próprio, pagamentos reais, envio de e-mails, armazenamento real de documentos e autenticação real. Esses itens não recebem códigos RF oficiais.

- [Matriz MoSCoW — Clubify](Unidade4_CaracterizacaoEngenhariaRequisitos/Atividade_Pratica_Clubify_Unidade4_MoSCoW.pdf)

### Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF01 | Interface responsiva em computadores, tablets e celulares. |
| RNF02 | Cadastro intuitivo sem treinamento prévio. |
| RNF03 | Paleta predominantemente azul e contraste adequado. |
| RNF04 | Carregamento em até 3 segundos em banda larga comum. |
| RNF05 | Compatibilidade com versões atuais de Chrome, Firefox, Edge e Safari. |
| RNF06 | Publicação no GitHub Pages, com disponibilidade dependente da plataforma. |
| RNF07 | Tratamento de dados conforme LGPD; apenas dados fictícios no protótipo. |
| RNF08 | Código HTML, CSS e JavaScript separado e padronizado. |
| RNF09 | Informações de acessibilidade claras e compreensíveis. |
| RNF10 | Formulários de avaliação física organizados e orientados. |
| RNF11 | Tratamento adequado de informações de saúde e acessibilidade conforme LGPD. |

Os requisitos de segurança e privacidade são objetivos da solução, não garantias de proteção de dados reais.

### Avaliação da Comunidade

A avaliação da comunidade foi realizada por meio de um documento público no Google Docs:

- [Documento/formulário preenchido](https://docs.google.com/document/d/1tb9uMr6w3YE9ZPiW28o3fFvi6VuDddGvyLjPoqFM_rg/edit?usp=sharing)
- [Referência no README da aplicação](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/README.md)

O formulário é mantido no Google Docs; sua consulta depende das permissões de compartilhamento.

### Rastreabilidade

Histórias e critérios propostos a partir dos requisitos oficiais. As páginas indicam artefatos associados, não comprovação de implementação ou testes.

| Requisito | História de usuário | Critério de aceitação | Artefato associado |
|---|---|---|---|
| RF01 — Página inicial | Como visitante, quero conhecer o clube. | A página apresenta o clube e atalhos principais. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/index.html) |
| RF02 — Consulta de modalidades | Como visitante, quero consultar atividades. | São exibidos dias, horários, local, valor e público. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/modalidades.html) |
| RF03 — Regras e contato | Como visitante, quero consultar regras e contato. | Regras e informações de contato estão acessíveis. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/edital.html) |
| RF04 — Cadastro de sócios | Como visitante, quero criar meu cadastro. | O formulário exige nome, CPF, nascimento, contato e categoria. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html) |
| RF05 — Login simulado | Como sócio, quero acessar minha área. | Credenciais fictícias válidas permitem acesso à área correspondente. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/login.html) |
| RF06 — Recuperação simulada de senha | Como sócio, quero recuperar meu acesso. | O fluxo simulado orienta a recuperação sem enviar e-mail. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/login.html) |
| RF07 — Inscrição em modalidade | Como sócio, quero realizar uma inscrição. | Cada inscrição contém somente uma modalidade. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html) |
| RF08 — Verificação de elegibilidade | Como sócio, quero inscrever-me em atividade compatível. | Categorias não elegíveis não conseguem concluir a inscrição. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html) |
| RF09 — Cálculo de mensalidades | Como sócio, quero conhecer o valor devido. | O valor exibido corresponde à categoria selecionada. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html) |
| RF10 — Envio simulado de atestado médico | Como sócio, quero registrar meu atestado. | O nome do arquivo e o status pendente, aprovado ou recusado podem ser consultados. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html) |
| RF11 — Consulta de inscrições e mensalidades | Como sócio, quero acompanhar minhas inscrições. | Inscrições ativas e situação das mensalidades são exibidas. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/painel-socio.html) |
| RF12 — Edição de dados cadastrais | Como sócio, quero atualizar meus dados. | Alterações válidas permanecem disponíveis no navegador. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/perfil.html) |
| RF13 — Gerenciamento de sócios | Como administrador, quero gerenciar sócios. | É possível listar, buscar, editar e inativar registros simulados. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/socios.html) |
| RF14 — Gerenciamento de modalidades e turmas | Como administrador, quero organizar turmas. | Modalidades, turmas, horários e vagas podem ser cadastrados e editados. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/modalidades.html) |
| RF15 — Validação de atestados e registro de pagamentos | Como administrador, quero acompanhar documentos e pagamentos. | É possível alterar o status do atestado e registrar pagamentos simulados. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/socio-detalhe.html) e [Valores](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/valores.html) |
| RF16 — Avisos e orientações | Como visitante, quero consultar avisos. | Orientações de utilização das instalações são apresentadas. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/index.html) |
| RF17 — Informações detalhadas sobre modalidades | Como visitante, quero conhecer detalhes das atividades. | Categoria, horários, valores, regras e características são apresentados. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/modalidades.html) |
| RF18 — Ícone Saiba mais | Como visitante, quero entender as categorias. | O ícone abre informações adicionais sobre a categoria. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html) |
| RF19 — Avaliação física obrigatória | Como sócio, quero preencher minha avaliação física. | A inscrição não avança sem o preenchimento obrigatório. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html) |
| RF20 — Registro de necessidades de acessibilidade | Como sócio, quero informar minhas necessidades. | O formulário permite registrar necessidades de acessibilidade com dados fictícios. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html) |
| RF21 — Consulta do status de acessibilidade | Como sócio, quero acompanhar meu status de acessibilidade. | Meu Perfil exibe a situação registrada. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/perfil.html) |
| RF22 — Limitação de alunos por professor | Como administrador, quero respeitar a capacidade de natação. | A capacidade não excede 10 alunos por professor. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/modalidades.html) |
| RF23 — Bloqueio de inscrições em turmas lotadas | Como sócio, quero inscrever-me apenas em turma disponível. | Uma turma lotada impede novas inscrições. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/cadastro.html) |
| RF24 — Orientações de segurança da piscina | Como sócio, quero conhecer as regras de segurança. | São informadas profundidade, vestimenta adequada e obrigatoriedade de touca. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/edital.html) |
| RF25 — Configuração dos valores das mensalidades | Como administrador, quero configurar mensalidades. | Valores podem ser configurados conforme custos de funcionamento e manutenção. | [Página](Unidade5_ProcessoDeProducaoDeRequisitos/clubify/pages/admin/valores.html) |

RF06: recuperação apenas simulada, sem tela exclusiva prevista. Todos os critérios permanecem sujeitos a testes.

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
| Unidade 4 | Técnica MoSCoW | [Pasta da Unidade 4](Unidade4_CaracterizacaoEngenhariaRequisitos/) — [Matriz MoSCoW](Unidade4_CaracterizacaoEngenhariaRequisitos/Atividade_Pratica_Clubify_Unidade4_MoSCoW.pdf) |
| Unidade 5 | Produção de requisitos, UML e projeto final | [Pasta da Unidade 5](Unidade5_ProcessoDeProducaoDeRequisitos/) |
| Unidade 6 | Processo de gerenciamento de requisitos — história em quadrinhos | [Pasta da Unidade 6](Unidade6_ProcessoGerenciamentoRequisitos/) — [História em quadrinhos](Unidade6_ProcessoGerenciamentoRequisitos/Imagens/historia%20em%20quadrinho.md) |
| Unidade 7 | Engenharia de Requisitos no contexto ágil | [Pasta da Unidade 7](Unidade7_EngenhariaRequisitosContextoAgil/) — [Documento](Unidade7_EngenhariaRequisitosContextoAgil/Gest%C3%A3o%20%C3%81gil%20de%20Software.md) |

## 🗂️ Artefatos complementares

- [História em quadrinhos](Unidade6_ProcessoGerenciamentoRequisitos/Imagens/historia%20em%20quadrinho.md)
- [Quadrinhos — imagens](Unidade6_ProcessoGerenciamentoRequisitos/Imagens/)
- [Gestão ágil de software](Unidade7_EngenhariaRequisitosContextoAgil/Gest%C3%A3o%20%C3%81gil%20de%20Software.md)
- [Matriz MoSCoW](Unidade4_CaracterizacaoEngenhariaRequisitos/Atividade_Pratica_Clubify_Unidade4_MoSCoW.pdf)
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
│   ├── Atividade_Pratica_Clubify_Unidade4_MoSCoW.pdf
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
