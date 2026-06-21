# 📚 Guia Completo: Deploy no GitHub Pages

Este guia passo a passo vai te ajudar a publicar o site do Projeto Recriar no GitHub Pages gratuitamente.

## ✅ Pré-requisitos

- Conta no GitHub (crie em https://github.com/signup)
- Git instalado no seu computador (https://git-scm.com/)
- Conhecimento básico de linha de comando

## 🚀 Passo 1: Preparar o Repositório Local

1. **Abra o terminal/prompt de comando**

2. **Navegue até a pasta do projeto:**
   ```bash
   cd caminho/para/projeto-recriar
   ```

3. **Inicialize o Git (se ainda não fez):**
   ```bash
   git init
   ```

4. **Configure seu nome e email:**
   ```bash
   git config --global user.name "Seu Nome"
   git config --global user.email "seu-email@example.com"
   ```

5. **Adicione todos os arquivos:**
   ```bash
   git add .
   ```

6. **Faça o primeiro commit:**
   ```bash
   git commit -m "Projeto Recriar - Site Oficial v1.0"
   ```

## 🌐 Passo 2: Criar Repositório no GitHub

1. **Acesse GitHub.com** e faça login

2. **Clique no ícone "+" no canto superior direito**

3. **Selecione "New repository"**

4. **Preencha os dados:**
   - **Repository name:** `projeto-recriar` (ou outro nome que preferir)
   - **Description:** "Site oficial do Projeto Recriar - Re-Criando Sonhos, Transformando Vidas"
   - **Visibility:** Public (necessário para GitHub Pages)
   - **Initialize repository:** Deixe desmarcado

5. **Clique "Create repository"**

## 📤 Passo 3: Conectar e Fazer Push

1. **Copie a URL HTTPS do seu repositório** (botão verde "Code")

2. **No terminal, adicione o repositório remoto:**
   ```bash
   git remote add origin https://github.com/seu-usuario/projeto-recriar.git
   ```

3. **Renomeie a branch para "main" (se necessário):**
   ```bash
   git branch -M main
   ```

4. **Faça o push dos arquivos:**
   ```bash
   git push -u origin main
   ```

5. **Digite seu GitHub username e token** quando solicitado

## ⚙️ Passo 4: Ativar GitHub Pages

1. **Vá para o repositório no GitHub**

2. **Clique em "Settings"** (engrenagem no topo)

3. **No menu lateral, clique em "Pages"**

4. **Em "Build and deployment":**
   - **Source:** Selecione "Deploy from a branch"
   - **Branch:** Selecione "main" e "/root"
   - Clique "Save"

5. **Aguarde alguns minutos** enquanto o GitHub constrói o site

6. **Você verá uma mensagem:** "Your site is live at https://seu-usuario.github.io/projeto-recriar"

## 🎉 Pronto!

Seu site está agora publicado! Acesse em:
```
https://seu-usuario.github.io/projeto-recriar
```

## 📝 Atualizando o Site

Sempre que quiser fazer alterações:

1. **Edite os arquivos** (HTML, CSS, JS)

2. **Faça commit das mudanças:**
   ```bash
   git add .
   git commit -m "Descrição das mudanças"
   ```

3. **Faça push:**
   ```bash
   git push
   ```

4. **Aguarde alguns segundos** e o site será atualizado automaticamente

## 🔧 Dicas Úteis

### Usar Domínio Personalizado (Opcional)

1. **Compre um domínio** em um registrador (GoDaddy, Namecheap, etc.)

2. **Em Settings > Pages > Custom domain:**
   - Digite seu domínio (ex: www.projetorecriar.com.br)
   - Clique "Save"

3. **Configure os DNS records** conforme instruções do GitHub

### Adicionar Favicon

1. **Crie um arquivo `favicon.ico`** (16x16 ou 32x32 pixels)

2. **Coloque na raiz do projeto**

3. **Adicione no `index.html`:**
   ```html
   <link rel="icon" type="image/x-icon" href="favicon.ico">
   ```

### Usar HTTPS (Automático)

O GitHub Pages fornece HTTPS gratuitamente! Basta ativar em Settings > Pages > Enforce HTTPS

## 🆘 Troubleshooting

### "Site não aparece após push"

- Aguarde 2-3 minutos
- Verifique se o repositório é público
- Confirme que a branch é "main"
- Limpe o cache do navegador (Ctrl+Shift+Delete)

### "Erro ao fazer push"

- Verifique sua conexão de internet
- Confirme que o token do GitHub está correto
- Tente fazer push novamente

### "CSS/JS não carregam"

- Verifique os caminhos dos arquivos (use caminhos relativos)
- Certifique-se que os nomes dos arquivos estão corretos (case-sensitive)
- Limpe o cache do navegador

## 📚 Recursos Adicionais

- [Documentação Oficial GitHub Pages](https://docs.github.com/en/pages)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)

## 💡 Próximos Passos

Após publicar o site:

1. **Compartilhe o link** com sua comunidade
2. **Adicione o site** em suas redes sociais
3. **Configure Google Analytics** para acompanhar visitantes
4. **Mantenha o conteúdo atualizado** regularmente

---

**Sucesso! 🎉 Seu site está no ar!**

Para dúvidas, consulte a documentação oficial do GitHub Pages ou entre em contato com o suporte.
