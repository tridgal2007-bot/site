# Pedido de Namoro para Vitória 💖

Este é um site interativo, animado e romântico desenvolvido por **Matheus (18 anos)** para fazer um pedido de namoro especial para a **Vitória (16 anos)**.

O projeto foi construído com as melhores e mais modernas tecnologias web: **React 19**, **Vite**, **Tailwind CSS 4** e **Framer Motion** (para animações ultra suaves e encantadoras).

---

## 🚀 Como Executar o Projeto Localmente (no seu computador / VS Code)

Como este é um aplicativo web moderno baseado em **React** e **ES Modules**, ele **não pode** ser aberto apenas dando um duplo clique no arquivo `index.html`. É necessário rodar um servidor de desenvolvimento local. Siga os passos simples abaixo:

### Pré-requisitos
Você precisa ter o **Node.js** instalado em seu computador. Se não tiver, baixe e instale a versão LTS recomendada em [nodejs.org](https://nodejs.org/).

### Passo a Passo no VS Code:
1. **Baixe ou extraia os arquivos** do projeto em uma pasta no seu computador.
2. Abra o **VS Code** e vá em `Arquivo -> Abrir Pasta...` (File -> Open Folder...) e selecione a pasta do projeto.
3. Abra o terminal integrado do VS Code (atalho `Ctrl + '` ou indo no menu superior em `Terminal -> Novo Terminal`).
4. Instale as dependências executando o comando:
   ```bash
   npm install
   ```
5. Inicie o servidor de desenvolvimento local com o comando:
   ```bash
   npm run dev
   ```
6. O terminal exibirá um link parecido com `http://localhost:3000`. **Segure a tecla Ctrl e clique no link** ou copie e cole-o no seu navegador para ver o site funcionando perfeitamente!

---

## ☁️ Como Publicar Grátis na Web (Vercel)

Para colocar o site online de graça e enviar o link para a Vitória abrir no celular ou computador dela, a **Vercel** é a melhor opção.

### Método Recomendado (Via GitHub):
1. Crie uma conta gratuita em [github.com](https://github.com/) (caso não tenha).
2. Crie um novo repositório no GitHub (pode ser privado ou público).
3. Envie os arquivos do seu projeto para esse repositório do GitHub (usando Git ou arrastando os arquivos diretamente no site do GitHub).
4. Crie uma conta gratuita na [Vercel](https://vercel.com/) usando a sua conta do GitHub para fazer login.
5. No painel da Vercel, clique em **"Add New..."** -> **"Project"**.
6. Importe o repositório do GitHub que você acabou de criar.
7. A Vercel detectará automaticamente que é um projeto **Vite**. Não altere nenhuma configuração, apenas clique em **"Deploy"**!
8. Em poucos segundos, o seu site estará no ar e a Vercel te dará um link público lindo para enviar para a Vitória!

---

## 🛠️ Estrutura dos Arquivos Essenciais

O projeto foi simplificado ao máximo para que funcione de forma leve e rápida na Vercel e no VS Code:
- `package.json` - Configuração das dependências essenciais do projeto.
- `vite.config.ts` - Configuração do empacotador de desenvolvimento super rápido.
- `vercel.json` - Configura as rotas para que as transições funcionem perfeitamente na Vercel.
- `src/App.tsx` - Gerenciador de estados e transições das telas.
- `src/components/` - Telas e animações do projeto (Carta balançando, o Pedido, a transição com corações e a tela de Sucesso com o buquê interativo).
- `.vscode/` - Configurações recomendadas para você trabalhar no VS Code.

---

*Feito com amor por Matheus. Que dê tudo certo com a Vitória! ❤️*
