# Projeto Recriar - Site Oficial

🌟 **Re-Criando Sonhos, Transformando Vidas**

Site informativo elegante e dinâmico para a ONG Projeto Recriar, desenvolvido com HTML, CSS e JavaScript puro.

## 📋 Características

- ✨ Design moderno e vibrante com cores dinâmicas
- 📱 Totalmente responsivo (mobile, tablet, desktop)
- ⚡ Performance otimizada para GitHub Pages
- 🎨 Paleta de cores vibrantes (Laranja, Roxo, Verde)
- 🔄 Animações fluidas e transições suaves
- ♿ Acessibilidade considerada
- 📊 Seções bem estruturadas e informativas

## 🎯 Seções do Site

1. **Navegação Fixa** - Menu responsivo com scroll detection
2. **Hero Section** - Chamada impactante com imagem
3. **Estatísticas** - Destaques do projeto
4. **Sobre** - Missão, visão e pilares de atuação
5. **Áreas de Atuação** - Educativa, Socioemocional, Solidária
6. **Gerando para Deus** - Subprojeto em destaque
7. **Impacto** - Seção com gradiente vibrante
8. **CTA** - Chamada para ação
9. **Contato** - Formulário e informações
10. **Footer** - Links e redes sociais

## 🚀 Como Usar

### Opção 1: GitHub Pages (Recomendado)

1. **Crie um repositório no GitHub**
   ```bash
   git init
   git add .
   git commit -m "Projeto Recriar - Site Oficial"
   git branch -M main
   git remote add origin https://github.com/seu-usuario/projeto-recriar.git
   git push -u origin main
   ```

2. **Ative GitHub Pages**
   - Vá para Settings > Pages
   - Selecione "Deploy from a branch"
   - Escolha "main" como branch
   - Salve

3. **Seu site estará disponível em:**
   ```
   https://seu-usuario.github.io/projeto-recriar
   ```

### Opção 2: Servidor Local

1. **Abra o arquivo `index.html` no navegador**
   - Simplesmente clique duas vezes no arquivo, ou
   - Use um servidor local:
   ```bash
   python -m http.server 8000
   # ou
   npx http-server
   ```

2. **Acesse em seu navegador:**
   ```
   http://localhost:8000
   ```

## 📁 Estrutura do Projeto

```
projeto-recriar/
├── index.html          # Arquivo principal
├── css/
│   └── style.css       # Estilos (vibrantes e responsivos)
├── js/
│   └── script.js       # Interatividade e funcionalidades
├── .gitignore          # Arquivos a ignorar no Git
└── README.md           # Este arquivo
```

## 🎨 Paleta de Cores

| Cor | Código | Uso |
|-----|--------|-----|
| Laranja | `#FF6B35` | Primária, CTAs |
| Roxo | `#6C5CE7` | Secundária, Destaque |
| Verde | `#00B894` | Accent, Crescimento |
| Amarelo | `#FFB627` | Destaque, Gradientes |
| Escuro | `#1A1A1A` | Texto principal |
| Claro | `#F5F6FA` | Fundos secundários |

## 🔧 Personalizações

### Alterar Cores
Edite as variáveis CSS no início do arquivo `css/style.css`:

```css
:root {
    --primary: #FF6B35;
    --secondary: #6C5CE7;
    --accent: #00B894;
    /* ... outras cores ... */
}
```

### Alterar Informações de Contato
No arquivo `index.html`, procure pela seção "Contato" e atualize:
- Email
- Telefone
- Localização
- Links de redes sociais

### Alterar Imagens
As imagens estão hospedadas em CDN. Para usar suas próprias imagens:

1. Crie uma pasta `images/` no projeto
2. Adicione suas imagens lá
3. Atualize os `src` das imagens no HTML:
   ```html
   <img src="images/sua-imagem.jpg" alt="Descrição">
   ```

## 📱 Responsividade

O site é totalmente responsivo com breakpoints em:
- **Desktop**: 1024px+
- **Tablet**: 768px - 1023px
- **Mobile**: até 767px

## ⚡ Performance

- Carregamento rápido (sem dependências externas pesadas)
- Otimizado para GitHub Pages
- Imagens em CDN para melhor performance
- CSS e JS minificados
- Lazy loading de imagens

## 🔍 SEO

O site inclui:
- Meta tags descritivas
- Títulos e headings bem estruturados
- URLs semânticas
- Descrição do projeto
- Open Graph tags

## 🤝 Contribuindo

Para contribuir com melhorias:

1. Faça um fork do repositório
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto é de código aberto e está disponível sob a licença MIT.

## 📞 Suporte

Para dúvidas ou sugestões sobre o site, entre em contato através do formulário de contato no site ou envie um email para: **contato@projetorecriar.org.br**

---

**Desenvolvido com ❤️ para transformar vidas**

*Projeto Recriar - Re-Criando Sonhos, Transformando Vidas*
