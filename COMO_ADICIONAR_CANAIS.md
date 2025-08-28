# Como Adicionar Novos Canais no Joquinha Play

## 📺 Arquivo Principal
O arquivo que controla todos os canais é: `src/shared/channels.ts`

## 🔧 Como Adicionar um Novo Canal

### Passo 1: Abra o arquivo
Abra o arquivo `src/shared/channels.ts` em um editor de texto

### Passo 2: Encontre a lista de canais
Procure pela linha que contém `export const channels: Channel[] = [`

### Passo 3: Adicione seu novo canal
No final da lista (antes do `];`), adicione seu novo canal seguindo este modelo:

```typescript
{
  id: 'meu-canal',                           // ID único (sem espaços, use hífens)
  name: 'Nome do Canal',                     // Nome que aparece no site
  logo: 'https://exemplo.com/logo.jpg',      // URL da imagem do canal
  streamUrl: 'https://exemplo.com/stream.m3u8', // SUA URL DE STREAMING M3U8
  description: 'Descrição do canal',         // Descrição (opcional)
  category: 'Categoria'                      // Categoria do canal
}
```

## 📋 Campos Obrigatórios

- **id**: Identificador único (sem espaços, use hífens). Ex: `fox-kids`, `meu-canal`
- **name**: Nome do canal que aparece no site
- **logo**: URL de uma imagem para o logo do canal
- **streamUrl**: URL do streaming M3U8 (formato HLS)
- **category**: Categoria do canal

## 🏷️ Categorias Disponíveis
- Infantil
- Variedades  
- Entretenimento
- Música
- Anime
- Religioso
- Esportes
- Tecnologia
- Filmes
- Notícias

## 💡 Exemplos Práticos

### Canal de Esportes:
```typescript
{
  id: 'sportv-online',
  name: 'SporTV Online',
  logo: 'https://exemplo.com/sportv-logo.jpg',
  streamUrl: 'https://streaming.exemplo.com/sportv/playlist.m3u8',
  description: 'Canal de esportes 24 horas',
  category: 'Esportes'
}
```

### Canal Infantil:
```typescript
{
  id: 'cartoon-kids',
  name: 'Cartoon Kids',
  logo: 'https://exemplo.com/cartoon-logo.jpg',
  streamUrl: 'https://streaming.exemplo.com/kids/playlist.m3u8',
  description: 'Desenhos animados para crianças',
  category: 'Infantil'
}
```

## ⚠️ Importante
1. Sempre adicione uma vírgula (,) no final do canal anterior
2. Não esqueça de fechar com chaves }
3. Use URLs M3U8 (HLS) para o streaming
4. Teste se a URL do streaming funciona antes de adicionar
5. Use imagens em boa resolução para os logos

## 🚀 Após Adicionar
Depois de adicionar os canais, salve o arquivo. O site será atualizado automaticamente e os novos canais aparecerão na página inicial.

Cada canal terá sua própria página acessível em: `/channel/[id-do-canal]`

Por exemplo: `/channel/fox-kids` ou `/channel/meu-novo-canal`
