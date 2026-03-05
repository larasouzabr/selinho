# 🎴 Selinho

Plataforma de cartões de fidelidade digitais para pequenos negócios.

O profissional cria cartões personalizados e valida selos via QR code. O cliente acumula selos pelo celular e resgata recompensas.

---

## ✨ Funcionalidades

- 🏪 **Negócios** — crie cartões personalizados com nome, selos, recompensa e tema visual
- 👤 **Clientes** — carteira digital com todos os seus cartões de fidelidade
- 📷 **Validação por QR** — leitura por câmera ou entrada manual
- 🔔 **Notificações push** — aviso quando o cartão é completado
- 📊 **Analytics** — histórico de selos, taxa de conclusão e clientes mais ativos
- 🏢 **Multi-negócios** — vários estabelecimentos na mesma plataforma

---

## 🛠 Stack

| Camada | Tecnologia | Motivo |
|--------|-----------|--------|
| Framework | Next.js 14 (App Router) | PWA, SSR, API routes |
| Banco de dados | Supabase (Postgres) | Realtime, auth, RLS, free tier |
| Estilização | Tailwind CSS | Utilitário, rápido de prototipar |
| Componentes | Radix UI + lucide-react | Acessível, sem estilo imposto |
| QR Display | qrcode.react | Leve, funciona offline |
| QR Scanner | html5-qrcode | Câmera no browser sem app nativo |
| Gráficos | Recharts | Simples e composível |
| Push | Web Push API (VAPID) | Sem serviço externo |
| Hosting | Vercel | Deploy automático via GitHub |

---

## 🔄 Fluxos principais

### Cliente coleta um selo
```
Cliente abre cartão → exibe QR code
        ↓
Negócio abre Scanner → câmera lê QR  OU  digita código
        ↓
POST /api/stamp { cardId, method }
        ↓
Servidor valida RLS + incrementa selos
        ↓
Supabase Realtime atualiza tela do cliente
        ↓
Se completo → Edge Function dispara push notification 🎉
```

### Negócio cria um cartão
```
Painel → Novo Cartão
→ Preenche nome, nº de selos, recompensa, cor e emoji
→ Preview ao vivo enquanto digita
→ Publicar → visível para todos os clientes
```

---

## 📡 API

### `POST /api/stamp`

Valida o QR e adiciona um selo. Roda apenas no servidor.

**Request**
```json
{
  "cardId": "uuid",
  "method": "qr_camera" | "qr_manual"
}
```

**Response — sucesso**
```json
{
  "stamps": 5,
  "slots": 8,
  "completed": false,
  "reward": "Café grátis!"
}
```

**Response — erro**
```json
{
  "error": "not_found" | "already_complete" | "unauthorized"
}
```

### Formato do QR
```
SELINHO:v1:<cardId>
```
Versionado para compatibilidade futura.

---

## 🔐 Variáveis de ambiente

| Variável | Descrição | Público? |
|----------|-----------|----------|
| `NEXT_PUBLIC_SUPABASE_URL` | URL do projeto Supabase | ✅ Sim |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Chave pública do Supabase | ✅ Sim |
| `SUPABASE_SERVICE_ROLE_KEY` | Chave de serviço (somente servidor) | ❌ Não |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` | Chave pública para Web Push | ✅ Sim |
| `VAPID_PRIVATE_KEY` | Chave privada para Web Push | ❌ Não |
| `VAPID_EMAIL` | E-mail para identificação VAPID | ❌ Não |

---

## 🔒 Segurança

- Selos só podem ser adicionados via `POST /api/stamp` no servidor — clientes não têm acesso direto
- Row-Level Security (RLS) no Supabase garante isolamento entre negócios
- `SUPABASE_SERVICE_ROLE_KEY` nunca é exposta ao frontend
- `.env.local` está no `.gitignore` por padrão

---

## 🚀 Como rodar localmente

```bash
# 1. Clone
git clone https://github.com/seu-usuario/selinho.git
cd selinho

# 2. Instale dependências
npm install

# 3. Configure variáveis de ambiente
cp .env.example .env.local
# edite .env.local com suas chaves do Supabase

# 4. Rode as migrations
npx supabase db push

# 5. Inicie o servidor
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000)

---

## 🗺 Roadmap

### v1 (atual)
- [x] Scaffold do projeto
- [ ] Migrations SQL + RLS
- [ ] Autenticação (cliente e negócio)
- [ ] App do cliente (carteira + QR)
- [ ] App do negócio (scanner + templates)
- [ ] Analytics
- [ ] Push notifications
- [ ] Deploy no Vercel

### v2 (futuro)
- [ ] Data de validade nos cartões
- [ ] App nativo (React Native / Expo)
- [ ] Múltiplos funcionários por negócio
- [ ] Planos pagos (Stripe)
- [ ] Programa de indicação entre clientes

---

## 🤝 Contribuindo

1. Fork o repositório
2. Crie uma branch: `git checkout -b feat/minha-feature`
3. Commit: `git commit -m "feat: minha feature"`
4. Push: `git push origin feat/minha-feature`
5. Abra um Pull Request

---

## 📄 Licença

MIT