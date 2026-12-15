# 🛡️ FinGuard — API & App

> Aplicação de **gestão financeira pessoal**: transações, categorias, metas de economia e carteira de investimentos.

## Estrutura

```
backend/    -> API REST em FastAPI (Python)
frontend/   -> Interface em React + Vite + Tailwind
```

## 🔧 Back-end

- **FastAPI** + **Uvicorn**
- **SQLAlchemy** com **SQLite** (troca para PostgreSQL só mudando `DATABASE_URL`)
- **Pydantic** para validação
- Autenticação **JWT** com senhas em **bcrypt**

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # troque o SECRET_KEY
uvicorn app.main:app --reload
```

Documentação interativa: `http://localhost:8000/docs`

### Rotas

| Método | Rota | Descrição |
|---|---|---|
| POST | `/auth/register` · `/auth/login` | Cadastro e login (JWT) |
| GET | `/users/me` | Usuário logado |
| GET/POST | `/categories/` | Categorias |
| GET/POST | `/transactions/` | Receitas e despesas |
| GET/POST/PUT/DELETE | `/investments/` | Carteira de investimentos |
| GET/POST/DELETE | `/goals/` · `/goals/{id}/contribute` | Metas de economia |
| GET | `/health` | Health check |

Mais detalhes em [`backend/README.md`](backend/README.md).

## 🎨 Front-end

- **React 18** + **Vite**
- **Tailwind CSS**
- **Recharts** (gráficos) e **lucide-react** (ícones)

```bash
cd frontend
npm install
npm run dev
```

Com a API rodando, abra `http://localhost:5173`.

## Projetos relacionados

- [finguard](https://github.com/DuartesCreative/finguard): landing page ([demo](https://finguard-dun.vercel.app))
- [FinGuard-LandingPage](https://github.com/DuartesCreative/FinGuard-LandingPage): landing page v2.0

---

Feito por [Arthur Duarte](https://github.com/DuartesCreative)
