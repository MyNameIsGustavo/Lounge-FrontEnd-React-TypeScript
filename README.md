# Lounge - Frontend (React + TypeScript)

Frontend em **React e TypeScript** do projeto **Lounge**, um sistema de controle para microempreendimentos. A aplicação conversa com a API do repositório [Lounge-API-MySQL-TypeScript](https://github.com/MyNameIsGustavo/Lounge-API-MySQL-TypeScript).

Para quem ainda não conhece: o Lounge atende dois perfis, administradores e clientes. Este frontend traz a tela inicial de login, os formulários de registro de administrador e de cliente e a página inicial do administrador.

## Funcionalidades

- **Tela inicial de login** (\`/\`).
- **Registro de administrador** (\`/RegistroAdmin\`), que envia os dados para \`POST /api/admin\` da API.
- **Registro de cliente** (\`/RegistroCliente\`).
- **Página inicial do administrador** (\`/HomeAdmin\`).
- Hook \`useFetch\` para buscar dados de uma URL.
- Interface construída com componentes do Material UI.

## Tecnologias

- React 18 e TypeScript
- Create React App (\`react-scripts\`)
- React Router DOM 6
- Material UI (MUI) e Emotion
- Axios
- Testing Library e Jest

## Estrutura do projeto

\`\`\`text
.
├── public/                      # Arquivos estáticos
├── src/
│   ├── hooks/useFetch.ts        # Hook de busca de dados
│   ├── paginas/
│   │   ├── admin/
│   │   │   ├── home/            # Página inicial do administrador
│   │   │   └── registro/        # Registro de administrador
│   │   ├── cliente/             # Registro de cliente
│   │   └── paginaInicial-login.tsx
│   ├── servicos/admin/          # Chamadas à API de administrador
│   ├── tipos/tipo-admin/        # Tipos do administrador
│   ├── App.tsx                  # Rotas
│   └── index.tsx
├── package.json
└── tsconfig.json
\`\`\`

## Como executar

### Pré-requisitos

- Node.js 18 ou superior e npm
- A API [Lounge-API-MySQL-TypeScript](https://github.com/MyNameIsGustavo/Lounge-API-MySQL-TypeScript) em execução (o serviço de administrador aponta para \`http://localhost:8000\`)

### Passos

\`\`\`bash
git clone https://github.com/MyNameIsGustavo/Lounge-FrontEnd-React-TypeScript.git
cd Lounge-FrontEnd-React-TypeScript
npm install
npm start
\`\`\`

A aplicação abre em http://localhost:3000.

| Script | Descrição |
| :--- | :--- |
| \`npm start\` | Inicia o servidor de desenvolvimento |
| \`npm run build\` | Gera a versão de produção |
| \`npm test\` | Executa os testes |

## Autor

Gustavo Rocha.
