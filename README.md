# Energia Limpa - Clean Energy

## Sobre o Projeto

**Energia Limpa** e uma aplicacao web interativa desenvolvida com **React** e **Vite**, focada em apresentar informacoes sobre a evolucao das fontes de energia renovaveis ao longo dos anos. A aplicacao combina uma interface moderna e responsiva, estilizada com **Sass**, **CSS Grid** e **Bootstrap**, utilizando dados dinamicos fornecidos pela integracao com o **MockAPI**. Inclui tambem um formulario de contato que utiliza **localStorage** para persistencia local dos dados do usuario.

---

## Indice

- [Sobre o Projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Pre-requisitos](#pre-requisitos)
- [Instalacao e Execucao](#instalacao-e-execucao)
- [Scripts Disponiveis](#scripts-disponiveis)
- [Paginas da Aplicacao](#paginas-da-aplicacao)
- [Componentes](#componentes)
- [Estilos (SCSS)](#estilos-scss)
- [Integracao com API](#integracao-com-api)
- [Armazenamento Local (localStorage)](#armazenamento-local-localstorage)
- [Responsividade](#responsividade)
- [Autor](#autor)
- [Licenca](#licenca)

---

## Funcionalidades

- **Carrossel de Destaque**: Apresenta informacoes introdutorias sobre energia solar e eolica de forma interativa, com imagens em tela cheia e legendas descritivas.
- **Tipos de Energia**: Cards informativos sobre diferentes fontes de energia limpa (Solar, Eolica, Hidreletrica) com imagens, descricoes detalhadas e links para mais informacoes.
- **Beneficios da Energia Limpa**: Secao dedicada listando vantagens (reducao de emissoes, economia, empregos verdes) e desafios da transicao energetica, com icones ilustrativos.
- **Tabela Dinamica de Crescimento**: Exibe dados da evolucao das fontes de energia renovaveis consumidos da API MockAPI, com indicadores de carregamento e tratamento de erros.
- **Formulario de Contato com localStorage**: Permite que o usuario preencha informacoes de contato (nome, email, mensagem) que sao salvas no localStorage para persistencia local.
- **Modal de Video**: Componente modal para exibir videos sobre energia limpa diretamente na pagina.
- **Navegacao com React Router**: Implementacao de rotas (SPA) para navegacao fluida entre as paginas sem recarregamento.
- **Design Responsivo**: Interface adaptavel a dispositivos moveis, tablets e desktops.

---

## Tecnologias Utilizadas

| Tecnologia | Versao | Descricao |
|---|---|---|
| **React** | 18.3.1 | Biblioteca para construcao de interfaces de usuario |
| **Vite** | 5.4.10 | Ferramenta de build rapida para desenvolvimento moderno |
| **React Router DOM** | 6.28.0 | Gerenciamento de rotas SPA |
| **Axios** | 1.7.7 | Cliente HTTP para requisicoes a API |
| **Bootstrap** | 5.3.3 | Framework CSS para componentes responsivos |
| **React Bootstrap** | 2.10.5 | Componentes Bootstrap para React |
| **Sass** | 1.81.0 | Pre-processador CSS com variaveis, mixins e aninhamento |
| **React Icons** | 5.3.0 | Biblioteca de icones para React (FontAwesome, GameIcons) |
| **@faker-js/faker** | 9.2.0 | Geracao de dados ficticios para testes |
| **ESLint** | 9.13.0 | Linter para garantir qualidade do codigo JavaScript/JSX |

---

## Estrutura do Projeto

```
Energia-limpa/
+-- README.md
+-- Energia limpa/                  # Diretorio raiz da aplicacao React
    +-- index.html                  # Ponto de entrada HTML
    +-- package.json                # Dependencias e scripts
    +-- package-lock.json           # Lock de dependencias
    +-- vite.config.js              # Configuracao do Vite
    +-- eslint.config.js            # Configuracao do ESLint
    +-- public/                     # Arquivos estaticos publicos
    |   +-- vite.svg
    |   +-- images/                 # Imagens utilizadas no projeto
    |       +-- logo.png            # Logo da aplicacao
    |       +-- Energia-solar.png   # Imagem energia solar
    |       +-- Energia-solar.jpg   # Imagem energia solar (alt)
    |       +-- Energia-eolic.jpg   # Imagem energia eolica
    |       +-- Energia-eolica.jpg  # Imagem energia eolica (alt)
    |       +-- energia-hidreletrica.webp  # Imagem energia hidreletrica
    +-- src/                        # Codigo-fonte da aplicacao
        +-- main.jsx                # Ponto de entrada React (renderiza App)
        +-- App.jsx                 # Componente raiz com rotas
        +-- App.css                 # Estilos globais do App
        +-- index.css               # Estilos globais do index
        +-- assets/                 # Assets do projeto
        |   +-- react.svg           # Logo React
        +-- components/             # Componentes reutilizaveis
        |   +-- Header.jsx          # Cabecalho com navegacao
        |   +-- Footer.jsx          # Rodape com links
        |   +-- Carousel.jsx        # Carrossel de imagens de energia
        |   +-- EnergyCard.jsx      # Card de tipo de energia
        |   +-- ModalVideo.jsx      # Modal para exibicao de videos
        +-- pages/                  # Paginas da aplicacao
        |   +-- Home.jsx            # Pagina inicial
        |   +-- EnergyTypes.jsx     # Pagina de tipos de energia
        |   +-- Benefits.jsx        # Pagina de beneficios
        |   +-- Contact.jsx         # Pagina de contato
        |   +-- Energygrowth.jsx    # Pagina de crescimento energetico
        +-- styles/                 # Arquivos de estilo SCSS
            +-- main.scss           # Arquivo principal de importacao
            +-- base/               # Estilos base
            |   +-- variables.scss  # Variaveis de cores, fontes e espacamento
            |   +-- mixins.scss     # Mixins reutilizaveis (flex-center, responsive-font, container)
            |   +-- global.scss     # Estilos globais (body, headings, links)
            +-- components/         # Estilos de componentes
            |   +-- buttons.scss    # Estilos de botoes (btn-primary, btn-success)
            |   +-- forms.scss      # Estilos de formularios (inputs, textarea)
            |   +-- EnergyCarousel.scss  # Estilos do carrossel
            +-- layouts/            # Estilos de layout
                +-- footer.scss     # Estilos do rodape
                +-- grid.scss       # Sistema de grid (2 e 3 colunas)
```

---

## Pre-requisitos

Antes de iniciar, certifique-se de ter instalado:

- **Node.js** >= 16.x ([Download](https://nodejs.org/))
- **npm** >= 8.x (instalado junto com o Node.js)
- **Git** ([Download](https://git-scm.com/))

Para verificar as versoes instaladas:

```bash
node --version
npm --version
git --version
```

---

## Instalacao e Execucao

### 1. Clonar o repositorio

```bash
git clone https://github.com/fabriciomunix/Energia-limpa.git
cd Energia-limpa/Energia\ limpa
```

### 2. Instalar dependencias

```bash
npm install
```

### 3. Executar em modo de desenvolvimento

```bash
npm run dev
```

A aplicacao estara disponivel em `http://localhost:5173` (porta padrao do Vite).

### 4. Build para producao

```bash
npm run build
```

Os arquivos otimizados serao gerados no diretorio `dist/`.

### 5. Preview do build de producao

```bash
npm run preview
```

---

## Scripts Disponiveis

| Script | Comando | Descricao |
|---|---|---|
| `dev` | `npm run dev` | Inicia o servidor de desenvolvimento com hot reload |
| `build` | `npm run build` | Gera o build otimizado para producao |
| `lint` | `npm run lint` | Executa o ESLint para verificar qualidade do codigo |
| `preview` | `npm run preview` | Inicia servidor para preview do build de producao |

---

## Paginas da Aplicacao

### Home (`/`)
Pagina inicial com uma secao hero de boas-vindas, botao de call-to-action "Saiba Mais" que redireciona para os tipos de energia, e um carrossel interativo com imagens de energia solar e eolica.

### Tipos de Energia (`/energy-types`)
Exibe cards informativos sobre tres tipos de energia limpa:
- **Solar**: Energia gerada a partir da luz do sol com paineis fotovoltaicos.
- **Eolica**: Energia gerada pelo aproveitamento da forca dos ventos.
- **Hidreletrica**: Energia gerada pela forca da agua em movimento.

Cada card inclui imagem, descricao detalhada e link "Saiba Mais" para conteudo externo. Tambem inclui um botao para assistir um video sobre energia limpa em um modal.

### Beneficios (`/benefits`)
Pagina dividida em tres secoes:
1. **Vantagens da Energia Limpa**: Lista com icones ilustrativos (reducao de emissoes, economia, empregos verdes, saude publica, preservacao ambiental).
2. **Desafios da Energia Limpa**: Lista dos desafios enfrentados (custo inicial, dependencia climatica, infraestrutura, resistencia a mudanca).
3. **Impacto Social e Economico**: Tres colunas destacando empregos verdes, reducao de custos com saude e economia de longo prazo.

### Contato (`/contact`)
Formulario de contato com campos de nome, email e mensagem. Os dados sao salvos no **localStorage** do navegador, permitindo persistencia entre sessoes. Ao reabrir a pagina, os dados preenchidos anteriormente sao restaurados automaticamente.

### Crescimento da Energia Renovavel (`/energy-growth`)
Tabela dinamica que consome dados da API MockAPI, exibindo a evolucao percentual das fontes de energia renovavel (Solar, Eolica, Hidreletrica) por ano. Inclui estados de carregamento e tratamento de erros.

---

## Componentes

### `Header` (`src/components/Header.jsx`)
Barra de navegacao fixa no topo com:
- Logo da aplicacao
- Titulo "Clean Energy"
- Menu de navegacao responsivo (colapsavel em dispositivos moveis) com links para todas as paginas
- Usa o componente `Link` do React Router para navegacao SPA

### `Footer` (`src/components/Footer.jsx`)
Rodape com:
- Texto de copyright
- Links para Politica de Privacidade e Termos de Uso

### `EnergyCarousel` (`src/components/Carousel.jsx`)
Carrossel implementado com React Bootstrap exibindo:
- Imagens em tela cheia de energia solar e eolica
- Legendas com titulo e descricao sobre fundo semi-transparente
- Transicao automatica entre slides

### `EnergyCard` (`src/components/EnergyCard.jsx`)
Card reutilizavel que recebe via props:
- `title`: Titulo do tipo de energia
- `description`: Descricao detalhada
- `image`: URL da imagem

### `ModalVideo` (`src/components/ModalVideo.jsx`)
Modal para exibicao de videos com:
- Botao "Assistir Video" que abre o modal
- Iframe responsivo para embed de videos do YouTube
- Recebe `videoUrl` via props

---

## Estilos (SCSS)

O projeto utiliza **Sass** como pre-processador CSS, organizado em tres categorias:

### Variaveis (`base/variables.scss`)
```scss
$primary-color: #dc2626;     // Vermelho - cor principal
$secondary-color: #6c757d;   // Cinza
$success-color: #28a745;     // Verde
$warning-color: #ffc107;     // Amarelo
$error-color: #dc3545;       // Vermelho erro
$text-color: #212529;        // Texto escuro
$background-color: #f8f9fa;  // Fundo claro
```

### Mixins (`base/mixins.scss`)
- `flex-center`: Centraliza elementos com flexbox
- `responsive-font($min, $max)`: Tipografia responsiva
- `container`: Container com largura maxima de 1200px

### Estilos Globais (`base/global.scss`)
- Tipografia base com fonte Roboto
- Cores de headings e links vinculadas a `$primary-color`

### Componentes
- **Botoes** (`components/buttons.scss`): Estilos para `.btn-primary` e `.btn-success` com hover states
- **Formularios** (`components/forms.scss`): Estilos para inputs, textareas e selects com focus state
- **Carrossel** (`components/EnergyCarousel.scss`): Imagens de 700px de altura com captions estilizados

### Layouts
- **Footer** (`layouts/footer.scss`): Rodape escuro com links claros
- **Grid** (`layouts/grid.scss`): Sistema de grid CSS com variantes de 2 e 3 colunas

---

## Integracao com API

A aplicacao consome dados da API **MockAPI** para exibir a evolucao das energias renovaveis:

- **Endpoint**: `https://673fa546a9bc276ec4b933f2.mockapi.io/energy-growth`
- **Metodo**: GET
- **Biblioteca**: Axios
- **Dados retornados**: Array de objetos com campos `YEAR`, `SOLAR`, `WIND`, `HYDRO`

### Exemplo de resposta da API:
```json
[
  {
    "id": "1",
    "YEAR": 2010,
    "SOLAR": 1.2,
    "WIND": 3.5,
    "HYDRO": 16.0
  }
]
```

### Tratamento de estados:
- **Carregando**: Exibe mensagem "Carregando..."
- **Erro**: Exibe mensagem "Erro ao carregar os dados."
- **Sem dados**: Exibe "Nenhum dado disponivel" na tabela

---

## Armazenamento Local (localStorage)

O formulario de contato utiliza o `localStorage` do navegador para:

- **Salvar dados**: Ao submeter o formulario, os dados (nome, email, mensagem) sao armazenados com a chave `contactFormData`.
- **Restaurar dados**: Ao carregar a pagina de contato, os dados salvos anteriormente sao restaurados automaticamente nos campos do formulario.
- **Persistencia**: Os dados permanecem salvos mesmo apos fechar e reabrir o navegador.

### Chave utilizada:
```javascript
localStorage.setItem('contactFormData', JSON.stringify({ name, email, message }));
```

---

## Responsividade

A aplicacao e totalmente responsiva, utilizando:

- **Bootstrap Grid System**: Classes `col-md-4`, `col-md-6` para layout responsivo
- **CSS Grid**: Sistema customizado com variantes de 2 e 3 colunas
- **Navbar Responsiva**: Menu colapsavel em dispositivos moveis (`navbar-expand-lg`)
- **Mixin `responsive-font`**: Tipografia que se adapta ao tamanho da tela
- **Media queries**: Breakpoint em 768px para ajustes de layout

---

## Autor

Desenvolvido por **Fabricio Muniz - RM: 555017** como parte de uma iniciativa academica.

---

## Licenca

Este projeto esta licenciado sob a **MIT License**. Voce pode usar, modificar e compartilhar livremente.      
