# 🛡️ FinGuard — API & App

> Código da aplicação **FinGuard**: gestão financeira pessoal com transações, categorias, metas e investimentos.

## Estrutura

| Arquivo | Conteúdo |
|---|---|
| `finguard-backend-skeleton.zip` | API REST em **FastAPI** |
| `finguard-frontend.zip` | Interface em **React + Vite + Tailwind** |

## Back-end

- **FastAPI** + **Uvicorn**
- **SQLAlchemy** (ORM) e **Pydantic** (validação)
- Autenticação **JWT** (`python-jose`) com senhas em **bcrypt**
- Rotas: `auth`, `users`, `categories`, `transactions`, `goals`, `investments`

```bash
unzip finguard-backend-skeleton.zip && cd finguard-backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

A documentação interativa fica em `http://localhost:8000/docs`.

## Front-end

- **React 18** + **Vite**
- **Tailwind CSS**
- **Recharts** (gráficos) e **lucide-react** (ícones)

```bash
unzip finguard-frontend.zip && cd finguard-frontend
npm install
npm run dev
```

## Projetos relacionados

- [finguard](https://github.com/DuartesCreative/finguard): landing page ([demo](https://finguard-dun.vercel.app))
- [FinGuard-LandingPage](https://github.com/DuartesCreative/FinGuard-LandingPage): landing page v2.0

---

Feito por [Arthur Duarte](https://github.com/DuartesCreative)
