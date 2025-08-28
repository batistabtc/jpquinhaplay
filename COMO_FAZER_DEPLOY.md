# 🚀 Como Fazer Deploy do Joquinha Play

## ❌ Problema Comum
O site não carrega porque você precisa **buildar** a aplicação React antes de colocar no servidor.

## ✅ Solução: Passos para Deploy

### 1. **Instalar Dependências**
No terminal, dentro da pasta do projeto:
```bash
npm install
```

### 2. **Fazer o Build**
```bash
npm run build
```

Este comando cria uma pasta `dist/client` com os arquivos prontos para o servidor.

### 3. **Upload dos Arquivos Corretos**
📁 **Envie APENAS os arquivos da pasta `dist/client` para seu servidor**

Estrutura que deve ir para o servidor:
```
dist/client/
├── index.html
├── assets/
│   ├── index-[hash].css
│   └── index-[hash].js
└── (outros arquivos)
```

## 🌐 Instruções por Tipo de Hospedagem

### **Hospedagem Tradicional (cPanel, FileZilla, etc.)**
1. Faça o build: `npm run build`
2. Acesse seu painel de controle da hospedagem
3. Vá para a pasta `public_html` ou `www`
4. **Delete** todos os arquivos existentes
5. **Upload** todo o conteúdo da pasta `dist/client`
6. O arquivo `index.html` deve ficar na raiz

### **GitHub Pages**
1. Faça o build: `npm run build`
2. Crie um novo repositório no GitHub
3. Faça upload dos arquivos da `dist/client`
4. Vá em Settings > Pages
5. Selecione "Deploy from a branch" > main

### **Netlify**
1. Faça o build: `npm run build`
2. Acesse netlify.com
3. Arraste a pasta `dist/client` para o Netlify
4. Ou conecte seu repositório GitHub

### **Vercel**
1. Instale o Vercel CLI: `npm i -g vercel`
2. Na pasta do projeto: `vercel`
3. Siga as instruções

## ⚙️ Configuração do Servidor

### **Apache (.htaccess)**
Crie um arquivo `.htaccess` na raiz com:
```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]
```

### **Nginx**
Configure o servidor para:
```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

## 🔧 Problemas Comuns

### **Site carrega mas páginas internas dão 404**
- **Causa**: Servidor não configurado para SPA (Single Page Application)
- **Solução**: Configure o servidor para sempre servir `index.html` (veja configurações acima)

### **CSS/JS não carregam**
- **Causa**: Arquivos não foram enviados corretamente
- **Solução**: Certifique-se de enviar TODA a pasta `dist/client`, incluindo a pasta `assets`

### **Imagens quebradas**
- **Causa**: URLs de imagens externas bloqueadas
- **Solução**: Use apenas URLs de sites confiáveis (Unsplash, etc.)

## 📝 Resumo Rápido
1. `npm install`
2. `npm run build`
3. Upload da pasta `dist/client` para o servidor
4. Configurar redirecionamento para `index.html`

## 🎯 Depois do Deploy
- Teste todos os canais
- Verifique se o player de vídeo funciona
- Confirme que a navegação entre páginas funciona
- Teste em dispositivos móveis

**O site estará disponível em seu domínio após o deploy!** 🎉
