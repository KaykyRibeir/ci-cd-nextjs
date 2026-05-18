# CI/CD Next.js - Lista de Tarefas

Este projeto foi desenvolvido com **Next.js 16 + TypeScript** e implementa uma pipeline completa de **Integração Contínua (CI)** e **Entrega Contínua (CD)** utilizando GitHub Actions e Vercel.

---

## 🚀 Deploy

A aplicação está publicada automaticamente na Vercel:

https://ci-cd-nextjs-ten.vercel.app

---

## 🧪 CI/CD (GitHub Actions)

A pipeline automatiza os seguintes processos:

### ✔ CI (Integração Contínua)

A cada push ou pull request na branch `main`:

- Instala dependências (`npm ci`)
- Executa lint (`npm run lint`)
- Executa testes (`npm run test`)
- Realiza build (`npm run build`)

### ✔ CD (Entrega Contínua)

Após aprovação do CI, o deploy é feito automaticamente na Vercel.

---

## 🧰 Tecnologias utilizadas

- Next.js
- React
- TypeScript
- Jest
- Testing Library
- GitHub Actions
- Vercel

---

## 🧪 Testes

Para rodar os testes localmente:

```bash
npm run test


