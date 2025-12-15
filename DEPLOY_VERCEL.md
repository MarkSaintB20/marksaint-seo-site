# 🚀 Deploy do Site MarkSaint SEO no Vercel

## Opção 1: Deploy Automático via Vercel (Recomendado)

### Passo a Passo:

1. **Acesse o Vercel**
   - Vá para: https://vercel.com/new
   - Faça login com sua conta GitHub

2. **Importe o Repositório**
   - Clique em "Import Git Repository"
   - Selecione: `MarkSaintB20/marksaint-seo`
   - Ou use o link direto: https://vercel.com/new/clone?repository-url=https://github.com/MarkSaintB20/marksaint-seo

3. **Configure o Projeto**
   - **Project Name**: `marksaint-seo` (ou o nome que preferir)
   - **Framework Preset**: Vite (detectado automaticamente)
   - **Root Directory**: `./` (padrão)
   - **Build Command**: `pnpm build` (já configurado)
   - **Output Directory**: `dist` (já configurado)
   - **Install Command**: `pnpm install` (já configurado)

4. **Deploy**
   - Clique em "Deploy"
   - Aguarde 2-3 minutos
   - Seu site estará disponível em: `https://marksaint-seo.vercel.app`

---

## Opção 2: Deploy via Botão (Mais Rápido)

Clique no botão abaixo para fazer deploy automático:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/MarkSaintB20/marksaint-seo)

---

## Opção 3: Deploy via CLI (Avançado)

Se preferir usar a linha de comando:

```bash
# 1. Instalar Vercel CLI (se ainda não tiver)
npm i -g vercel

# 2. Fazer login
vercel login

# 3. Fazer deploy
cd /home/ubuntu/marksaint-seo
vercel --prod
```

---

## ⚙️ Configurações Automáticas

O projeto já está configurado com:

- ✅ **vercel.json** - Configurações de build e routing
- ✅ **package.json** - Scripts de build otimizados
- ✅ **Git Repository** - Conectado ao GitHub
- ✅ **Vite Config** - Build otimizado para produção

---

## 🌐 Após o Deploy

Seu site estará disponível em:
- **URL de Produção**: `https://marksaint-seo.vercel.app`
- **URL Personalizada**: Configure um domínio próprio nas configurações do projeto

### Configurar Domínio Próprio (Opcional)

1. Acesse o projeto no Vercel
2. Vá em "Settings" → "Domains"
3. Adicione seu domínio (ex: `marksaintseo.com.br`)
4. Configure os DNS conforme instruções

---

## 🔄 Deploys Automáticos

Após a configuração inicial, todo push para o GitHub fará deploy automático:

- **Branch `master`** → Deploy de Produção
- **Outras branches** → Deploy de Preview

---

## 📊 Monitoramento

No painel do Vercel você terá acesso a:
- Analytics de visitantes
- Performance metrics
- Logs de build
- Histórico de deploys

---

## 🆘 Suporte

Se encontrar algum problema:
1. Verifique os logs de build no Vercel
2. Confira se todas as dependências foram instaladas
3. Entre em contato: marcoantonioclarosantos@gmail.com

---

**Repositório GitHub**: https://github.com/MarkSaintB20/marksaint-seo
