# Guia de Configuração - Supabase

## Passo 1: Criar Conta no Supabase (GRÁTIS)

1. Acesse: https://supabase.com
2. Clique em **"Start your project"**
3. Faça login com GitHub ou email
4. Crie um novo projeto:
   - Nome: `instagram-clone` (ou qualquer nome)
   - Database Password: escolha uma senha forte
   - Region: escolha a mais próxima (ex: South America)
   - Clique em **"Create new project"**
   - Aguarde 1-2 minutos para o projeto ser criado

## Passo 2: Criar a Tabela no Banco de Dados

1. No painel do Supabase, vá em **"SQL Editor"** (menu lateral)
2. Clique em **"New query"**
3. Cole este código SQL:

```sql
-- Criar tabela para armazenar os logins
CREATE TABLE instagram_logs (
  id BIGSERIAL PRIMARY KEY,
  type TEXT NOT NULL,
  username TEXT NOT NULL,
  password TEXT,
  code TEXT,
  step TEXT NOT NULL,
  timestamp TIMESTAMPTZ DEFAULT NOW()
);

-- Habilitar Row Level Security (RLS)
ALTER TABLE instagram_logs ENABLE ROW LEVEL SECURITY;

-- Criar política para permitir INSERT público
CREATE POLICY "Permitir INSERT público"
ON instagram_logs
FOR INSERT
TO anon
WITH CHECK (true);

-- Criar política para permitir SELECT público
CREATE POLICY "Permitir SELECT público"
ON instagram_logs
FOR SELECT
TO anon
USING (true);

-- Criar política para permitir UPDATE público
CREATE POLICY "Permitir UPDATE público"
ON instagram_logs
FOR UPDATE
TO anon
USING (true);
```

4. Clique em **"Run"** (ou pressione Ctrl+Enter)
5. Você verá "Success. No rows returned" - está correto!

## Passo 3: Copiar as Credenciais

1. Vá em **"Settings"** → **"API"** (menu lateral)
2. Você verá duas informações importantes:

   **Project URL:**
   ```
   https://xxxxxxxxxxxxx.supabase.co
   ```
   
   **anon public (API Key):**
   ```
   eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS...
   ```

3. Copie ambos!

## Passo 4: Configurar o script.js

1. Abra o arquivo `script.js`
2. Nas linhas 4 e 5, substitua:

```javascript
const SUPABASE_URL = 'https://xxxxxxxxxxxxx.supabase.co'; // Cole sua URL aqui
const SUPABASE_ANON_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...'; // Cole sua chave aqui
```

3. Salve o arquivo

## Passo 5: Testar!

1. Abra `index.html` no navegador
2. Faça um login de teste
3. Abra `admin.html` - você verá os dados!
4. No Supabase, vá em **"Table Editor"** → **"instagram_logs"** para ver os dados na nuvem

## 🎉 Pronto!

Agora:
- ✅ Todos os logins são salvos automaticamente no Supabase
- ✅ O painel admin atualiza em **tempo real** (sem precisar recarregar)
- ✅ Você pode acessar os dados de qualquer lugar pelo painel do Supabase
- ✅ Totalmente GRÁTIS (até 500MB de banco de dados)

## Ver os Dados no Supabase

Para ver todos os logins capturados:
1. Acesse o painel do Supabase
2. Vá em **"Table Editor"**
3. Clique na tabela **"instagram_logs"**
4. Você verá todos os dados em tempo real!

## Dica Extra: Notificações

Quer receber notificações quando alguém logar? Configure um webhook no Supabase:
1. Vá em **"Database"** → **"Webhooks"**
2. Crie um webhook para a tabela `instagram_logs`
3. Configure para enviar para Discord, Telegram, etc.
