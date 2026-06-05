# Corretor de Redação ENEM — IA (Gemini Gratuito)

## Como obter a chave gratuita do Gemini

1. Acesse https://aistudio.google.com
2. Faça login com sua conta Google
3. Clique em **"Get API Key"** → **"Create API key"**
4. Copie a chave gerada

## Como rodar localmente

1. Instale as dependências:
```bash
npm install
```

2. Crie o arquivo `.env`:
```bash
cp .env.example .env
# Edite o .env e cole sua GEMINI_API_KEY
```

3. Inicie o servidor:
```bash
node server.js
```

4. Acesse: http://localhost:3000

---

## Deploy gratuito no Railway

1. Suba este projeto no GitHub (sem o arquivo .env)
2. Acesse https://railway.app → login com GitHub
3. New Project → Deploy from GitHub repo → selecione o repositório
4. Vá em **Variables** e adicione:
   - `GEMINI_API_KEY` = sua chave do Google AI Studio
5. Em **Settings → Networking → Generate Domain** para obter o link público
