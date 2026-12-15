---

## 📋 3. Quadro Kanban e Histórias de Usuário

O acompanhamento das entregas da equipe é conduzido no **GitHub Projects** seguindo o fluxo **Kanban**, garantindo transparência no progresso de cada Marco, distribuição equilibrada de tarefas e rastreabilidade entre *Issues*, *Branches* e *Pull Requests*.

> 🔗 **Link do Quadro Kanban (GitHub Projects):** `[Inserir aqui o link público do GitHub Projects]`

### 3.1. Estrutura das Colunas do Quadro

| Coluna | Descrição do Estado | Critério de Movimentação |
| :--- | :--- | :--- |
| 📥 **Backlog** | Histórias de usuário levantadas e priorizadas pelo Product Owner. | Item descrito com critérios de aceite definidos. |
| 📋 **To Do** | Tarefas selecionadas para execução no Marco avaliativo atual. | Responsável atribuído e pronto para iniciar. |
| 🚧 **In Progress** | Tarefa em desenvolvimento ativo em uma branch dedicada (`feature/*`, `docs/*`, `chore/*`). | Branch criada a partir da `main` com commits semânticos. |
| 👀 **In Review** | Desenvolvimento concluído e **Pull Request (PR)** aberto para a `main`. | Aguardando Code Review e validação do QA Tester. |
| ✅ **Done** | PR aprovado, testado sem erros no console e mesclado na branch `main`. | Funcionalidade validada conforme a rubrica oficial. |

### 3.2. Padrão de Etiquetas (Labels)

- **Marcos:** `marco-1` • `marco-2` • `marco-3`
- **Escopo Técnico:** `docs` • `setup` • `html-css` • `api-js` • `qa-review`
- **Prioridade:** `🔴 Alta` • `🟡 Média` • `🟢 Baixa`

### 3.3. Mapa Geral das Histórias de Usuário

| ID | História de Usuário (Resumo) | Marco | Papel Responsável | Branch Sugerida | Prioridade | Status Inicial |
| :--- | :--- | :---: | :--- | :--- | :---: | :---: |
| **US01** | Documentação de Requisitos (`RF`, `RNF`, `RN`) no `README.md` | Marco 1 | Product Owner | `docs/requisitos-readme` | 🔴 Alta | ✅ Done |
| **US02** | Cronograma interno, Kanban e descrição textual da `index.html` | Marco 1 | Product Owner / SM | `docs/planejamento-marco1` | 🔴 Alta | 🚧 In Progress |
| **US03** | Criação do repositório, convite da equipe e proteção da `main` | Marco 2 | Scrum Master | `chore/setup-repositorio` | 🔴 Alta | 📋 To Do |
| **US04** | Estrutura oficial de pastas (`pages/`, `css/`, `js/`, `img/`) | Marco 2 | Scrum Master | `chore/arquitetura-pastas` | 🔴 Alta | 📋 To Do |
| **US05** | Wireframe completo das 6 páginas e anatomia dos cards TCG | Marco 2 | Product Owner | `docs/wireframe-portal` | 🔴 Alta | 📋 To Do |
| **US06** | Navbar global responsiva, footer e estilos base (`global.css`) | Marco 2 | Dev Marcação/Estilos | `feature/layout-global` | 🔴 Alta | 📋 To Do |
| **US07** | Página inicial institucional (`index.html`) | Marco 2 | Dev Marcação/Estilos | `feature/pagina-home` | 🔴 Alta | 📋 To Do |
| **US08** | Página da equipe (`equipe.html`) com fotos e links do GitHub | Marco 2 | Dev Marcação/Estilos | `feature/pagina-equipe` | 🟡 Média | 📋 To Do |
| **US09** | Estilização TCG dos cards (`cards.css`) e paletas (`temas.css`) | Marco 3 | Dev Marcação/Estilos | `feature/cards-tcg-temas` | 🔴 Alta | 📥 Backlog |
| **US10** | Consumo assíncrono da PokéAPI com `Promise.all` (`js/api.js`) | Marco 3 | Dev Integração/Lógica | `feature/consumo-pokeapi` | 🔴 Alta | 📥 Backlog |
| **US11** | Criação e integração das 4 páginas elementais (`pages/*.html`) | Marco 3 | Dev Integração/Lógica | `feature/paginas-elementais` | 🔴 Alta | 📥 Backlog |
| **US12** | Estados de carregamento (`loading`) e tratamento de erro de rede | Marco 3 | Dev Integração/Lógica | `feature/loading-erros` | 🔴 Alta | 📥 Backlog |
| **US13** | Testes de responsividade, modo offline, links e revisão de PRs | Marco 3 | QA Tester & Reviewer | `test/validacao-final-qa` | 🔴 Alta | 📥 Backlog |

### 3.4. Detalhamento das Histórias de Usuário e Critérios de Aceite

#### 🟣 Marco 1 — Planejamento & Requisitos

- **US01 — Levantamento de Requisitos e Regras de Negócio**
  > **Como** Product Owner, **quero** documentar os RFs, RNFs e Regras de Negócio no `README.md`, **para** garantir que toda a equipe desenvolva o portal alinhada ao escopo técnico.
  - [ ] Conter o RF01, RNF01 e RN01 de referência + no mínimo 5 RFs, 4 RNFs e 3 RNs adicionais.
  - [ ] Cobrir loading, tratamento de erro de rede, formatação em maiúsculas, conversão de unidades e HTML semântico.

- **US02 — Planejamento Ágil e Especificação da Home**
  > **Como** Scrum Master e Product Owner, **quero** registrar o cronograma, o Kanban e a descrição textual da `index.html`, **para** alinhar prazos, carga horária (~20h/aluno) e estrutura visual antes da codificação.
  - [ ] Cronograma com responsabilidades e horas por integrante documentado.
  - [ ] Quadro Kanban populado com todas as histórias de usuário do projeto.
  - [ ] Descrição detalhada das seções e layout da `index.html` concluída.

#### 🔵 Marco 2 — Setup & Prototipação

- **US03 — Configuração do Repositório e Governança Git**
  > **Como** Scrum Master, **quero** configurar o repositório público com todos os integrantes como colaboradores e proibir commits diretos na `main`, **para** assegurar integração via Pull Requests revisados.
  - [ ] Todos os 5 a 6 integrantes adicionados como colaboradores.
  - [ ] Fluxo de branches e PR obrigatório acordado e configurado.

- **US04 — Arquitetura Oficial de Pastas**
  > **Como** desenvolvedor da equipe, **quero** a árvore oficial de diretórios commitada no repositório, **para** evitar conflitos de merge e caminhos quebrados.
  - [ ] Diretórios `pages/`, `css/`, `js/`, `img/` e `img/equipe/` criados conforme especificação.

- **US05 — Wireframe do Portal e Anatomia das Cartas**
  > **Como** Product Owner, **quero** entregar o wireframe completo das páginas e dos cards TCG, **para** orientar visualmente os desenvolvedores de HTML e CSS.
  - [ ] Desenho estrutural da Home, Páginas Elementais, Equipe e anatomia completa do card TCG (cabeçalho, imagem, badges, medidas e status/HP).

- **US06 — Base Global, Navbar e Rodapé (`global.css`)**
  > **Como** visitante do portal, **quero** uma barra de navegação clara e responsiva em todas as páginas, **para** transitar facilmente entre Home, os 4 elementos e a Equipe.
  - [ ] `<nav>` unificada funcionando com caminhos relativos corretos tanto na raiz quanto em `pages/`.
  - [ ] Reset CSS, tipografia, grid responsivo (3/2/1 colunas) e `<footer>` padronizados em `css/global.css`.

- **US07 — Página Inicial (`index.html`)**
  > **Como** usuário curioso sobre o projeto, **quero** acessar uma página inicial informativa, **para** entender o propósito do PokéCards TCG, a PokéAPI e as tecnologias utilizadas.
  - [ ] HTML5 semântico (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`).
  - [ ] Apresentação da PokéAPI (RESTful, JSON aberto, CORS liberado, sem API key) e cards de atalho para os 4 elementos.

- **US08 — Vitrine da Equipe (`equipe.html`)**
  > **Como** avaliador do projeto, **quero** visualizar todos os integrantes na página da equipe, **para** identificar seus papéis ágeis, contribuições técnicas e perfis no GitHub.
  - [ ] Exibir foto local (`img/equipe/`), nome completo, papel ágil, atribuições técnicas e link clicável do GitHub de cada integrante.

#### 🟢 Marco 3 — Produção & Integração

- **US09 — Design TCG e Paletas Temáticas (`cards.css` e `temas.css`)**
  > **Como** colecionador/usuário, **quero** visualizar os Pokémon em cartas estilizadas por elemento, **para** ter uma experiência imersiva de TCG de livraria.
  - [ ] Moldura arredondada na cor do elemento, nome em `MAIÚSCULO`, `#ID`, arte oficial em destaque, badges de tipos, altura/peso e barra de HP/status.
  - [ ] Temas visuais distintos para Fogo, Água, Terra/Pedra e Planta/Grama.

- **US10 — Motor de Consumo da PokéAPI (`js/api.js`)**
  > **Como** desenvolvedor de integração, **quero** um módulo reutilizável em `js/api.js` usando `async/await` e `Promise.all`, **para** carregar simultaneamente os dados detalhados dos Pokémon por tipo.
  - [ ] Consulta ao endpoint `https://pokeapi.co/api/v2/type/{elemento}` com `.slice(0, 6)`.
  - [ ] Uso de `sprites.other['official-artwork'].front_default`.
  - [ ] Conversão obrigatória de altura (`/ 10` → `m`) e peso (`/ 10` → `kg`).

- **US11 — Páginas Elementais (`fogo.html`, `agua.html`, `terra.html`, `planta.html`)**
  > **Como** visitante do portal, **quero** acessar páginas exclusivas para cada elemento, **para** explorar no mínimo 6 cartas colecionáveis por categoria.
  - [ ] 4 páginas temáticas invocando `carregarCardsPorTipo()` com o tema CSS correspondente.
  - [ ] Mínimo de 6 cards renderizados dinamicamente em cada página.

- **US12 — Feedback Visual de Loading e Erros de Rede**
  > **Como** usuário em conexão lenta ou offline, **quero** receber indicadores de carregamento e mensagens claras de erro, **para** saber o estado atual da requisição à API.
  - [ ] Indicador visual de *loading* exibido antes da resposta das requisições.
  - [ ] Bloco `try/catch` renderizando mensagem amigável caso a PokéAPI falhe ou a rede esteja offline.

- **US13 — Garantia de Qualidade (QA) e Validação de Pull Requests**
  > **Como** QA Tester, **quero** testar o portal em múltiplos tamanhos de tela, simular falhas de rede e revisar cada PR, **para** garantir entrega sem bugs na `main`.
  - [ ] Grid validado em Desktop (3 colunas), Tablet (2 colunas) e Mobile (1 coluna).
  - [ ] Teste em aba anônima confirmando zero erros no console, zero links quebrados e carregamento correto das fotos locais.

---

## 🎨 4. Descrição Textual Detalhada do Conteúdo e Layout da Primeira Página (`index.html`)

A página inicial (`index.html`) atua como a porta de entrada institucional e interativa do **PokéCards TCG**. Construída estritamente com **HTML5 semântico**, seu layout segue uma leitura vertical fluida, limpa e responsiva, organizada em **5 blocos estruturais** que apresentam o propósito do projeto, contextualizam a **PokéAPI**, detalham a stack tecnológica e direcionam o usuário às coleções elementais.

### 4.1. Esboço Estrutural do Layout (Mapa de Blocos)

```text
+------------------------------------------------------------------------------+
| <header> / <nav> — BARRA DE NAVEGAÇÃO GLOBAL FIXA (global.css)               |
|  [ img/logo.png | PokéCards TCG ]     Home | Fogo | Água | Terra | Planta | Equipe |
+------------------------------------------------------------------------------+
| <main>                                                                       |
|  +------------------------------------------------------------------------+  |
|  | SEÇÃO 1: HERO / APRESENTAÇÃO DO PORTAL (<section class="hero">)        |  |
|  |  Título (H1): "PokéCards TCG — Portal Elemental de Cartas Colecionáveis"|  |
|  |  Subtítulo explicando a proposta do projeto integrador                 |  |
|  |  [ Botão CTA: Explorar Cartas ]   [ Botão Secundário: Conhecer Equipe ]|  |
|  +------------------------------------------------------------------------+  |
|                                                                              |
|  +------------------------------------------------------------------------+  |
|  | SEÇÃO 2: SOBRE A POKÉAPI (<section class="sobre-api">)                 |  |
|  |  Texto contextual + 4 Cards Técnicos em Grid:                          |  |
|  |  [ RESTful API ]  [ JSON Aberto ]  [ CORS Liberado ]  [ Sem API Key ]  |  |
|  +------------------------------------------------------------------------+  |
|                                                                              |
|  +------------------------------------------------------------------------+  |
|  | SEÇÃO 3: EXPLORE OS ELEMENTOS (<section class="elementos-portal">)     |  |
|  |  Grid com 4 Cards Clicáveis com identidade visual de cada elemento:    |  |
|  |  [ 🔥 Fogo ]    [ 💧 Água ]    [ 🪨 Terra/Pedra ]    [ 🌿 Planta ]      |  |
|  +------------------------------------------------------------------------+  |
|                                                                              |
|  +------------------------------------------------------------------------+  |
|  | SEÇÃO 4: TECNOLOGIAS & ENGENHARIA (<section class="tecnologias">)      |  |
|  |  Cards/Badges detalhando: HTML5 Semântico | CSS3 Grid & Flexbox |      |  |
|  |  JavaScript ES6 (async/await & Promise.all) | Git/GitHub & Kanban      |  |
|  +------------------------------------------------------------------------+  |
| </main>                                                                      |
+------------------------------------------------------------------------------+
| <footer> — RODAPÉ GLOBAL                                                     |
|  PokéCards TCG • Projeto Integrador (Curso Técnico em Desenv. de Sistemas)   |
|  Dados via PokéAPI (Uso Educacional) • Links rápidos para as 6 páginas       |
+------------------------------------------------------------------------------+
```

### 4.2. Detalhamento Seção por Seção

#### 1. Cabeçalho e Barra de Navegação (`<header>` e `<nav>`)
- **Conteúdo:** Logotipo do portal (`img/logo.png`) acompanhado do nome **PokéCards TCG** à esquerda (atuando como link para `index.html`) e uma lista não ordenada (`<ul>`) de navegação à direita com acesso direto às 6 páginas: **Home** (`index.html`), **Fogo** (`pages/fogo.html`), **Água** (`pages/agua.html`), **Terra** (`pages/terra.html`), **Planta** (`pages/planta.html`) e **Equipe** (`equipe.html`).
- **Layout e Comportamento:** Construído com **Flexbox** (`justify-content: space-between; align-items: center`), fundo escuro de alto contraste para destacar as cores elementais e indicador visual (*classe ativa*) sinalizando a página atual. Em telas móveis, os itens se reorganizam de forma responsiva sem quebra horizontal (*overflow*).

#### 2. Seção Hero — Apresentação e Propósito do Portal (`<section class="hero">`)
- **Conteúdo:**
  - **Tag de contexto:** `"Projeto Integrador Final • Desenvolvimento de Sistemas"`.
  - **Título Principal (`<h1>`):** `"PokéCards TCG: Colecione e Explore os Elementos em Tempo Real"`.
  - **Parágrafo introdutório:** Explica o propósito do portal — transformar os dados dinâmicos da PokéAPI em cartas colecionáveis estilizadas no formato TCG de livraria, integrando Frontend moderno, Engenharia de Requisitos e Gestão Ágil.
  - **Botões de Ação (CTAs):** Botão primário direcionando para a seção de elementos (`#elementos`) e botão secundário levando diretamente à vitrine da equipe (`equipe.html`).
- **Layout:** Container centralizado com largura máxima controlada (`max-width: 1200px`), fundo com gradiente sutil temático e espaçamento generoso (*padding* vertical) para dar respiro visual e hierarquia tipográfica imediata acima da dobra (*above the fold*).

#### 3. Seção "Sobre a PokéAPI" (`<section class="sobre-api">`)
- **Conteúdo:** Contextualização técnica da API pública consumida pelo projeto, dividida em um breve parágrafo explicativo e **4 cartões informativos (`<article>`)**:
  1. **Arquitetura RESTful:** Consumo padronizado via requisições HTTP `GET` nos endpoints `/api/v2/type/{elemento}` e detalhes individuais por Pokémon.
  2. **Formato JSON Aberto:** Retorno estruturado e legível de dados como sprites em alta resolução (`official-artwork`), tipos, atributos (HP) e medidas físicas.
  3. **CORS Liberado:** Permite requisições diretas a partir do navegador (Frontend puro) sem bloqueios de origem cruzada ou necessidade de proxy intermediário.
  4. **Acesso Público (Sem Chaves Secretas):** Não exige autenticação por *API Key* ou *tokens*, ideal para projetos web estáticos hospedados no GitHub.
- **Layout:** Grid responsivo (4 colunas em Desktop, 2 em Tablet, 1 em Mobile) com cartões de fundo neutro, borda sutil e ícones descritivos.

#### 4. Seção "Explore os Elementos" (`<section id="elementos" class="elementos-portal">`)
- **Conteúdo:** Vitrine interativa com **4 cards de navegação temática** que antecipam a paleta visual definida em `css/temas.css` e conduzem diretamente às páginas elementais:
  - **🔥 Fogo (`pages/fogo.html`):** Paleta vermelho/laranja — convite para visualizar as cartas do tipo `fire`.
  - **💧 Água (`pages/agua.html`):** Paleta azul/ciano — convite para visualizar as cartas do tipo `water`.
  - **🪨 Terra / Pedra (`pages/terra.html`):** Paleta marrom/âmbar — convite para visualizar as cartas do tipo `ground`/`rock`.
  - **🌿 Planta / Grama (`pages/planta.html`):** Paleta verde/esmeralda — convite para visualizar as cartas do tipo `grass`.
- **Layout:** Grade CSS Grid com cartões interativos possuindo efeito de elevação suave no `:hover` (remetendo ao manuseio de cartas TCG), borda superior destacada na cor do respectivo elemento e botão/link `"Ver Cartas →"`.

#### 5. Seção "Tecnologias Empregadas" (`<section class="tecnologias">`)
- **Conteúdo:** Apresentação dos pilares técnicos utilizados no desenvolvimento do portal:
  - **HTML5 Semântico:** Estrutura acessível com uso adequado de `<header>`, `<nav>`, `<main>`, `<section>`, `<article>` e `<footer>`.
  - **CSS3 Grid & Flexbox:** Arquitetura modular (`global.css`, `cards.css`, `temas.css`) com layout responsivo e estética fiel de cartas colecionáveis.
  - **JavaScript ES6 Assíncrono:** Consumo dinâmico via `fetch()`, `async/await`, `Promise.all()`, conversão matemática de unidades (`m` e `kg`) e tratamento de erros (`try/catch`).
  - **Engenharia & Gestão Ágil:** Requisitos formais (`RF`/`RNF`/`RN`), fluxo Kanban no GitHub Projects e versionamento colaborativo por *Branches* e *Pull Requests*.
- **Layout:** Blocos alinhados em grade equilibrada (2x2 em telas médias/grandes e 1 coluna em smartphones), com badges visuais identificando cada tecnologia.

#### 6. Rodapé Global (`<footer>`)
- **Conteúdo:** Identificação do projeto (**PokéCards TCG — Projeto Integrador Final**), menção ao Curso Técnico em Desenvolvimento de Sistemas, créditos educacionais à **PokéAPI** (sem fins comerciais) e mapa resumido de links para a equipe e categorias elementais.
- **Layout:** Faixa horizontal full-width com conteúdo centralizado, separador superior discreto e tipografia reduzida de fácil leitura.

### 4.3. Comportamento Responsivo da `index.html`

| Dispositivo | Faixa de Largura | Comportamento do Layout |
| :--- | :--- | :--- |
| 🖥️ **Desktop** | `>= 1024px` | Navbar horizontal completa; seção Hero centralizada; grids de PokéAPI e Elementos em **4 colunas** (ou 3 colunas nas listagens de cards). |
| 📱 **Tablet** | `768px – 1023px` | Navbar compactada; grids adaptados para **2 colunas** com espaçamento proporcional (`gap: 1.5rem`). |
| 📲 **Smartphone** | `< 768px` | Menu adaptado para tela estreita; todas as seções empilhadas em **1 coluna** (`1fr`) com botões em largura confortável para toque. |
