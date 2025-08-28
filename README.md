# 📺 Joquinha Play

Uma plataforma moderna de streaming com interface intuitiva e suporte a canais HLS (M3U8).

## 🚀 Como Usar

### Para Desenvolvedores
```bash
# Instalar dependências
npm install

# Executar em desenvolvimento
npm run dev

# Fazer build para produção
npm run build
```

### Para Deploy
📖 **Leia o arquivo `COMO_FAZER_DEPLOY.md` para instruções completas de deploy**

### Para Adicionar Canais
📺 **Leia o arquivo `COMO_ADICIONAR_CANAIS.md` para adicionar novos canais**

## 📂 Estrutura do Projeto

```
src/
├── react-app/           # Interface React
│   ├── components/      # Componentes reutilizáveis
│   ├── pages/          # Páginas da aplicação
│   └── hooks/          # React hooks customizados
├── shared/             # Código compartilhado
│   └── channels.ts     # ⭐ ARQUIVO PRINCIPAL DOS CANAIS
└── worker/             # Backend (Cloudflare Workers)
```

## ✨ Funcionalidades

- 🎥 **Player HLS**: Suporte completo a streams M3U8
- 📱 **Responsivo**: Interface adaptada para mobile e desktop
- 🎨 **Design Moderno**: Interface inspirada em plataformas como Netflix
- ⚡ **Performance**: Carregamento rápido e otimizado
- 🔄 **SPA**: Navegação sem recarregamento de página

## 🛠️ Tecnologias

- **Frontend**: React 19, TypeScript, Tailwind CSS
- **Roteamento**: React Router v7
- **Video**: HLS.js para streaming
- **Icons**: Lucide React
- **Build**: Vite
- **Deploy**: Suporte a qualquer hospedagem estática

## 📺 Adicionando Canais

Edite o arquivo `src/shared/channels.ts`:

```typescript
{
  id: 'meu-canal',
  name: 'Meu Canal',
  logo: 'https://exemplo.com/logo.jpg',
  streamUrl: 'https://exemplo.com/stream.m3u8',
  description: 'Descrição do canal',
  category: 'Entretenimento'
}
```

## 🎯 URLs de Exemplo

- **Home**: `/`
- **Canal**: `/channel/fox-kids`
- **Categoria**: Filtragem automática por categoria

## 📱 Suporte

- ✅ Chrome, Firefox, Safari, Edge
- ✅ iOS Safari (HLS nativo)
- ✅ Android Chrome
- ✅ Smart TVs com navegador

## 🔧 Configuração de Servidor

Para funcionamento correto em produção, configure seu servidor para redirecionar todas as rotas para `index.html` (veja `COMO_FAZER_DEPLOY.md`).
