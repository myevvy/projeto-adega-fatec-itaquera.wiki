# Arquitetura do Sistema — Adega Bom Sabor

O projeto é estruturado como um monorepo contendo frontend, backend e pipelines de deploy no Azure.

## Camadas

- **Frontend (`frontend/`):** aplicação React responsiva e instalável (**PWA**). Comunica-se com a API via `VITE_API_URL` (em desenvolvimento: `http://localhost:3000`; servido localmente em `http://localhost:5173`).
- **Backend (`backend/`):** API REST em **Node.js / Express** responsável por autenticação, controle de permissões (`Administrador` / `Operador`), regras de negócio e acesso ao banco.
- **Banco de Dados:** **MySQL** externo (não sobe no `docker-compose.yml`). A conexão utiliza **TLS** carregando o certificado em `backend/config/ca.pem`.
- **Autenticação e Recuperação de Senha:** fluxos de login/sessão e recuperação de senha integrados com **Firebase** (referenciado na `ForgotPasswordPage` e nos workflows).

## Fluxo principal

```mermaid
flowchart LR
  U[Usuário] --> FE[Frontend React PWA<br/>Azure Static Web Apps]
  FE -->|REST API| BE[Backend Node.js/Express<br/>Azure Web App]
  BE -->|TLS + ca.pem| DB[(MySQL)]
  FE -.->|Recuperação de senha| FB[Firebase]
