# Refund 2.0 - Web

Aplicação front-end para o sistema de reembolso "Refund 2.0", construída com React, TypeScript, Vite e Tailwind CSS.

## 🚀 Visão geral

Este projeto implementa a interface web da plataforma de reembolso, com suporte a autenticação e rotas diferentes para usuários do tipo `employee` e `manager`.

O fluxo principal inclui:
- login e cadastro de usuário
- navegação condicionada por perfil de usuário
- páginas de dashboard, reembolso e confirmação
- controle de sessão com `localStorage`

## 🧩 Tecnologias

- React 19
- TypeScript
- Vite
- Tailwind CSS
- React Router
- Axios
- Zod
- clsx
- tailwind-merge

## 📁 Estrutura principal

- `src/App.tsx` - provedor de autenticação e entrypoint da aplicação
- `src/routes/index.tsx` - roteamento condicional por perfil
- `src/contexts/AuthContext.tsx` - controle de sessão e persistência local
- `src/services/api.ts` - instância Axios para comunicação com backend
- `src/pages/` - telas da aplicação
- `src/components/` - componentes compartilhados
- `src/utils/` - utilitários auxiliares

## 🧠 Rotas e perfis

- `AuthRoutes` - rotas para autenticação (Login / Cadastro)
- `EmployeeRoutes` - rotas para usuários com perfil `employee`
- `ManagerRoutes` - rotas para usuários com perfil `manager`

A interface exibe um `Loading` enquanto a sessão é carregada.

## ⚡ Scripts

Execute os comandos abaixo na raiz do projeto:

```bash
npm install
npm run dev
npm run build
npm run preview
```

## 🔧 Configuração do backend 

Acesso do repositório em: ``` https://github.com/JuanCMafra/API-Refund-2.0.git ```

A aplicação consome um backend em `http://localhost:3333` pelo Axios. Certifique-se de que a API esteja rodando e respondendo nas rotas esperadas.

## 💡 Observações

- A autenticação é armazenada em `localStorage` com as chaves `@refund:user` e `@refund:token`.
- O cabeçalho `Authorization` do Axios é configurado automaticamente ao carregar a sessão.
- Caso o usuário não esteja autenticado, a rota padrão redireciona para a área de autenticação.

## 📌 Como contribuir

1. Faça um fork do projeto
2. Crie uma branch feature: `git checkout -b feature/nome-da-funcionalidade`
3. Faça seus commits
4. Envie um pull request

---

Desenvolvido para o projeto Refund 2.0.