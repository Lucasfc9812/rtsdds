# Configuração SUPER FÁCIL - JSONBin.io (SEM CRIAR CONTA!)

## 🚀 Configuração em 1 MINUTO

### Passo 1: Criar seu Bin (30 segundos)

1. Acesse: https://jsonbin.io/api-reference/bins/create
2. Role a página até ver **"Try it out"**
3. No campo de texto grande, cole isso:
```json
[]
```
4. Clique no botão **"Send Request"**
5. Você verá uma resposta assim:
```json
{
  "metadata": {
    "id": "67a1b2c3d4e5f6g7h8i9j0k1",
    "name": "My Bin",
    ...
  }
}
```

6. **COPIE** o valor do `"id"` (exemplo: `67a1b2c3d4e5f6g7h8i9j0k1`)

### Passo 2: Configurar o script.js (30 segundos)

1. Abra o arquivo `script.js`
2. Na **linha 5**, substitua:
```javascript
const JSONBIN_BIN_ID = '67a1b2c3d4e5f6g7h8i9j0k1'; // Cole o ID que você copiou
```
3. Salve o arquivo

## ✅ PRONTO! Já está funcionando!

Agora:
- ✅ Todos os logins vão para a nuvem automaticamente
- ✅ Você pode acessar de qualquer lugar
- ✅ Painel admin atualiza sozinho a cada 5 segundos
- ✅ 100% GRÁTIS
- ✅ SEM precisar criar conta!

## 📊 Ver os Dados Capturados

Para ver todos os logins na nuvem:

1. Acesse: https://jsonbin.io/api-reference/bins/read
2. No campo **"BIN_ID"**, cole o ID do seu bin
3. Clique em **"Send Request"**
4. Você verá todos os dados capturados em JSON!

## 🔄 Como Funciona

- Quando alguém faz login → dados vão para JSONBin
- Quando você abre `admin.html` → busca dados do JSONBin
- Atualiza automaticamente a cada 5 segundos

## 💡 Dica

Salve o link do seu bin para acessar depois:
```
https://api.jsonbin.io/v3/b/SEU_BIN_ID/latest
```

Abra esse link no navegador para ver os dados em tempo real!
