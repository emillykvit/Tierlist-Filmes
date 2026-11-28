# 🎬 Tier Movie

Aplicação web para criar e organizar uma tierlist pessoal de filmes, classificando-os de acordo com a opinião do usuário.

O projeto permite pesquisar filmes por meio da **OMDb API**, consultar suas informações e organizá-los em diferentes categorias, de S a D. A proposta é proporcionar uma maneira intuitiva e visual de montar rankings cinematográficos, porque, afinal, apenas a sua opinião importa!

## 📸 Screenshots

### Login
![Tela de Login](public/readme/login.png)

### Tierlist
![Tela da Tierlist](public/readme/tierlist.png)

## 🚀 Funcionalidades

- **Cadastro de usuários:** criação de contas com validação de e-mail e senha.
- **Autenticação:** login, logout e gerenciamento de sessões.
- **Busca de filmes:** pesquisa por título utilizando a OMDb API.
- **Classificação por tiers:** organização dos filmes em cinco categorias (S, A, B, C e D).
- **Movimentação entre categorias:** possibilidade de alterar a classificação de um filme.
- **Detalhes dos filmes:** visualização de informações como título, ano, gênero, duração, sinopse, direção, elenco e nota do IMDb.
- **Exclusão de filmes:** remoção de títulos da tierlist.
- **Persistência de dados:** armazenamento local das informações em arquivos JSON.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| Next.js | Framework para desenvolvimento da aplicação web |
| React | Construção da interface e componentes |
| TypeScript | Tipagem estática e organização do código |
| CSS | Estilização das páginas e componentes |
| OMDb API | Busca e obtenção de informações sobre filmes |
| bcrypt | Hash de senhas |
| jose | Criação e validação de tokens JWT |
| Zod | Validação dos dados dos formulários |
| React Hot Toast | Exibição de notificações ao usuário |
| JSON | Armazenamento local de usuários e filmes |

## 🏗️ Arquitetura e organização

O projeto utiliza a estrutura App Router do Next.js, organizando páginas, componentes, rotas de API e funções auxiliares.

```text
src/
├── app/
│   ├── (auth)/
│   │   ├── create/       # Cadastro de usuários
│   │   └── login/        # Login
│   │
│   ├── api/
│   │   └── movies/
│   │       ├── search/   # Busca de filmes na OMDb API
│   │       └── save/     # Salvamento de filmes
│   │
│   ├── db/               # Arquivos JSON de dados
│   │
│   ├── libs/             # Autenticação, sessões e conexão com dados
│   │
│   ├── styles/           # Estilos das páginas e componentes
│   │
│   ├── tierlist/
│   │   ├── add/          # Adicionar filmes
│   │   ├── detalhes/     # Detalhes de um filme
│   │   └── page.tsx      # Visualização da tierlist
│   │
│   └── ui/               # Componentes reutilizáveis
│
└── middleware.ts         # Controle de acesso às páginas
```

## 🔐 Autenticação

O sistema de autenticação foi desenvolvido utilizando:

- **Zod:** validação dos campos de cadastro e login.
- **bcrypt:** geração de hashes para armazenamento das senhas.
- **JWT (jose):** criação e validação de tokens de sessão.
- **Cookies HTTP-only:** armazenamento do token de sessão no navegador.
- **Middleware:** controle de acesso às páginas da aplicação.

## 🎞️ Integração com OMDb API

A aplicação utiliza a [OMDb API](https://www.omdbapi.com/) para pesquisar filmes e obter informações como:

- Título e ano de lançamento.
- Pôster.
- Gênero e duração.
- Sinopse.
- Diretor, roteiristas e elenco.
- País de origem e premiações.
- Nota do IMDb.

A busca é realizada por meio de uma rota interna da aplicação, que consulta a API externa e retorna os dados necessários para a interface.

## 💻 Como executar o projeto

### Pré-requisitos

- Node.js
- npm
- Uma chave de acesso da [OMDb API](https://www.omdbapi.com/apikey.aspx)

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/Tierlist-Filmes.git
```

### 2. Acesse a pasta

```bash
cd Tierlist-Filmes
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Configure as variáveis de ambiente

Crie um arquivo `.env.local` na raiz do projeto:

```env
TOKEN_SECRET=sua_chave_secreta
OMDB_API_KEY=sua_chave_da_omdb
```

O `TOKEN_SECRET` é utilizado na assinatura dos tokens de sessão. A variável `OMDB_API_KEY` armazena a chave necessária para consultar a API de filmes.

**Importante:** não publique o arquivo `.env.local` no GitHub.

### 5. Execute a aplicação

```bash
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000) no navegador.

Cadastre uma conta, faça login e comece a organizar sua tierlist!

## 📌 Observações

- Os dados são armazenados localmente em arquivos JSON, sem utilização de um banco de dados externo.
- A busca de filmes depende da disponibilidade e dos limites de utilização da OMDb API.
- O projeto foi desenvolvido com finalidade acadêmica e de aprendizado.

---
**Tier Movie** — Onde apenas sua opinião importa. 🎬
