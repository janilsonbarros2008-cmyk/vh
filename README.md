?[build]
  # base = "some-directory"  # Remove or correct this line
  publish = "dist"
  command = "npm run build"[build]
mkdir -p public src/components src/lib src/pages/aluno src/pages/admin supabase/migrations supabase/functions/nutri-ia supabase/seed

cat > package.json <<'NUTRIE_EOF'
{"name":"nutrie","private":true,"version":"1.0.0","type":"module",
"scripts":{"dev":"vite","build":"tsc && vite build","preview":"vite preview"},
"dependencies":{"@supabase/supabase-js":"^2.45.0","lucide-react":"^0.400.0","react":"^18.3.1","react-dom":"^18.3.1","react-router-dom":"^6.26.0","recharts":"^2.12.0","xlsx":"^0.18.5"},
"devDependencies":{"@types/react":"^18.3.0","@types/react-dom":"^18.3.0","@vitejs/plugin-react":"^4.3.0","autoprefixer":"^10.4.19","postcss":"^8.4.40","tailwindcss":"^3.4.7","typescript":"^5.5.0","vite":"^5.4.0"}}
NUTRIE_EOF

cat > vite.config.ts <<'NUTRIE_EOF'
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
export default defineConfig({ plugins: [react()] });
NUTRIE_EOF

cat > tsconfig.json <<'NUTRIE_EOF'
{"compilerOptions":{"target":"ES2020","lib":["ES2020","DOM"],"module":"ESNext","moduleResolution":"bundler","jsx":"react-jsx","strict":true,"skipLibCheck":true,"noEmit":true,"types":["vite/client"]},"include":["src"]}
NUTRIE_EOF

cat > tailwind.config.js <<'NUTRIE_EOF'
export default {
  content: ["./index.html", "./src/**/*.{ts,tsx}"],
  theme: { extend: {
    colors: { fl: "#174D3A", g: "#27845A", gs: "#E8F4EC", bg: "#F6F8F6", y: "#F5C66A", gr: "#64748B" },
    fontFamily: { sans: ["Manrope", "Inter", "system-ui", "sans-serif"] },
  } },
  plugins: [],
};
NUTRIE_EOF

cat > postcss.config.js <<'NUTRIE_EOF'
export default { plugins: { tailwindcss: {}, autoprefixer: {} } };
NUTRIE_EOF

cat > .env <<'NUTRIE_EOF'
VITE_SUPABASE_URL=https://SEU-PROJETO.supabase.co
VITE_SUPABASE_ANON_KEY=sua-chave-anon
NUTRIE_EOF

cat > public/_redirects <<'NUTRIE_EOF'
/*    /index.html   200
NUTRIE_EOF

cat > vercel.json <<'NUTRIE_EOF'
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
NUTRIE_EOF

cat > index.html <<'NUTRIE_EOF'
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>NUTRIE — Alimentação Escolar Inteligente</title>
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;600;800&display=swap" rel="stylesheet"/>
</head>
<body><div id="root"></div><script type="module" src="/src/main.tsx"></script></body>
</html>
NUTRIE_EOF

cat > src/index.css <<'NUTRIE_EOF'
@tailwind base;
@tailwind components;
@tailwind utilities;

body { @apply bg-bg text-slate-800 font-sans; }
.btn { @apply rounded-xl bg-g px-4 py-2.5 font-semibold text-white transition hover:bg-fl hover:-translate-y-0.5 disabled:opacity-50; }
.btn-o { @apply rounded-xl border border-g px-4 py-2.5 font-semibold text-g transition hover:bg-gs; }
.card { @apply rounded-2xl border border-slate-200 bg-white p-5 shadow-sm; }
.inp { @apply w-full rounded-xl border border-slate-300 px-3 py-2.5 outline-none focus:border-g; }
@keyframes fade { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }
.page { animation: fade .3s ease; }
@media print { .noprint { display: none !important; } }
NUTRIE_EOF

cat > src/main.tsx <<'NUTRIE_EOF'
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App";
import { AuthProvider } from "./lib/auth";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <BrowserRouter>
      <AuthProvider>
        <App />
      </AuthProvider>
    </BrowserRouter>
  </React.StrictMode>
);
NUTRIE_EOF

cat > src/App.tsx <<'NUTRIE_EOF'
import { Routes, Route, Navigate } from "react-router-dom";
import Layout from "./components/Layout";
import Landing from "./pages/Landing";
import Login from "./pages/Login";
import Home from "./pages/aluno/Home";
import Cardapio from "./pages/aluno/Cardapio";
import Confirmar from "./pages/Confirmar";
import Nutri from "./pages/aluno/Nutri";
import Historico from "./pages/aluno/Historico";
import Dashboard from "./pages/admin/Dashboard";
import Cardapios from "./pages/admin/Cardapios";
import Solicitacoes from "./pages/admin/Solicitacoes";
import Alunos from "./pages/admin/Alunos";
import Relatorios from "./pages/admin/Relatorios";

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<Landing />} />
      <Route path="/login" element={<Login />} />
      <Route path="/aluno" element={<Layout role="aluno" />}>
        <Route index element={<Home />} />
        <Route path="hoje" element={<Cardapio modo="hoje" />} />
        <Route path="semana" element={<Cardapio modo="semana" />} />
        <Route path="confirmar" element={<Confirmar />} />
        <Route path="nutri" element={<Nutri />} />
        <Route path="historico" element={<Historico />} />
      </Route>
      <Route path="/admin" element={<Layout role="admin" />}>
        <Route index element={<Dashboard />} />
        <Route path="cardapios" element={<Cardapios />} />
        <Route path="solicitacoes" element={<Solicitacoes />} />
        <Route path="alunos" element={<Alunos />} />
        <Route path="relatorios" element={<Relatorios />} />
      </Route>
      <Route path="*" element={<Navigate to="/" />} />
    </Routes>
  );
}
NUTRIE_EOF

cat > src/lib/supabase.ts <<'NUTRIE_EOF'
import { createClient } from "@supabase/supabase-js";

export const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY
);

export async function perguntarNutri(pergunta: string, conversaId?: string) {
  const { data, error } = await supabase.functions.invoke("nutri-ia", {
    body: { pergunta, conversaId },
  });
  if (error) throw error;
  return data as { conversaId: string; resposta: string };
}
NUTRIE_EOF

cat > src/lib/auth.tsx <<'NUTRIE_EOF'
import { createContext, useContext, useEffect, useState, ReactNode } from "react";
import { supabase } from "./supabase";

export type Profile = { id: string; nome: string; role: "aluno" | "admin" };
export type Aluno = { id: string; nome: string; matricula: string; turmas: { nome: string } | null };
type Ctx = { loading: boolean; profile: Profile | null; aluno: Aluno | null; signOut: () => Promise<void> };

const C = createContext<Ctx>({ loading: true, profile: null, aluno: null, signOut: async () => {} });
export const useAuth = () => useContext(C);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [loading, setLoading] = useState(true);
  const [profile, setProfile] = useState<Profile | null>(null);
  const [aluno, setAluno] = useState<Aluno | null>(null);

  async function load() {
    const { data: { session } } = await supabase.auth.getSession();
    if (!session) { setProfile(null); setAluno(null); setLoading(false); return; }
    const { data: p } = await supabase.from("profiles").select("*").eq("id", session.user.id).maybeSingle();
    setProfile(p);
    if (p?.role === "aluno") {
      const { data: a } = await supabase.from("alunos")
        .select("id,nome,matricula,turmas(nome)").eq("user_id", session.user.id).maybeSingle();
      setAluno(a as any);
    }
    setLoading(false);
  }

  useEffect(() => {
    load();
    const { data } = supabase.auth.onAuthStateChange(() => load());
    return () => data.subscription.unsubscribe();
  }, []);

  return (
    <C.Provider value={{ loading, profile, aluno, signOut: async () => { await supabase.auth.signOut(); } }}>
      {children}
    </C.Provider>
  );
}
NUTRIE_EOF

cat > src/lib/util.ts <<'NUTRIE_EOF'
export const iso = (d: Date) => d.toISOString().slice(0, 10);
export const addDays = (d: Date, n: number) => { const x = new Date(d); x.setDate(x.getDate() + n); return x; };
export const monday = (d = new Date()) => {
  const x = new Date(d); const w = x.getDay();
  x.setDate(x.getDate() - (w === 0 ? 6 : w - 1)); return x;
};
export const br = (s: string) => new Date(s + "T12:00:00").toLocaleDateString("pt-BR");
export const dia = (s: string) => new Date(s + "T12:00:00").toLocaleDateString("pt-BR", { weekday: "long" });
export type Item = {
  id: string; cardapio_id: string; data: string;
  nome_prato: string; alimentos: string[]; imagem_url: string | null;
};
NUTRIE_EOF

cat > src/components/ui.tsx <<'NUTRIE_EOF'
import { ReactNode, useEffect, useState } from "react";
import { Item, br, dia } from "../lib/util";

export const Stat = ({ label, value }: { label: string; value: ReactNode }) => (
  <div className="card"><p className="text-sm text-gr">{label}</p><p className="mt-1 text-3xl font-extrabold text-fl">{value}</p></div>
);
export const Empty = ({ text }: { text: string }) => <div className="card text-center text-gr">{text}</div>;
export const Loading = () => <div className="p-8 text-center text-gr animate-pulse">Carregando…</div>;

export function Toast({ msg, onDone }: { msg: string; onDone: () => void }) {
  useEffect(() => { if (msg) { const t = setTimeout(onDone, 2500); return () => clearTimeout(t); } }, [msg]);
  return msg ? <div className="fixed bottom-6 left-1/2 z-50 -translate-x-1/2 rounded-xl bg-fl px-5 py-3 text-white shadow-lg">{msg}</div> : null;
}

export function Modal({ open, title, children, onClose }: { open: boolean; title: string; children: ReactNode; onClose: () => void }) {
  if (!open) return null;
  return (
    <div className="fixed inset-0 z-40 grid place-items-center bg-black/40 p-4" onClick={onClose}>
      <div className="card w-full max-w-md" onClick={e => e.stopPropagation()}>
        <h3 className="mb-3 text-lg font-bold text-fl">{title}</h3>{children}
      </div>
    </div>
  );
}

export const useToast = () => { const [msg, set] = useState(""); return { msg, show: set, clear: () => set("") }; };

export function PratoCard({ it, onOpen }: { it: Item; onOpen?: () => void }) {
  return (
    <div className="card page overflow-hidden p-0">
      {it.imagem_url
        ? <img src={it.imagem_url} alt={it.nome_prato} className="h-40 w-full object-cover" />
        : <div className="grid h-40 place-items-center bg-gradient-to-br from-gs to-y/50 text-5xl">🍽️</div>}
      <div className="p-4">
        <span className="rounded-full bg-gs px-2 py-0.5 text-xs font-semibold capitalize text-g">{dia(it.data)} · {br(it.data)}</span>
        <h4 className="mt-2 font-bold text-fl">{it.nome_prato}</h4>
        <p className="mt-1 text-sm text-gr">{it.alimentos.join(" · ")}</p>
        {onOpen && <button className="btn-o mt-3 w-full text-sm" onClick={onOpen}>Ver refeição completa</button>}
      </div>
    </div>
  );
}
NUTRIE_EOF

cat > src/components/Layout.tsx <<'NUTRIE_EOF'
import { NavLink, Outlet, Navigate } from "react-router-dom";
import { Home, Utensils, CalendarDays, CheckCircle2, MessageCircle, ListChecks, LayoutDashboard, Users, ClipboardList, BarChart3, LogOut, Leaf } from "lucide-react";
import { useAuth } from "../lib/auth";
import { Loading } from "./ui";

export const Logo = () => (
  <div className="flex items-center gap-2 text-xl font-extrabold text-g"><Leaf className="h-6 w-6" />NUTRIE</div>
);

const A = [
  ["/aluno", "Visão Geral", Home], ["/aluno/hoje", "Cardápio de Hoje", Utensils],
  ["/aluno/semana", "Cardápio Semanal", CalendarDays], ["/aluno/confirmar", "Confirmar Alimentação", CheckCircle2],
  ["/aluno/nutri", "Nutricionista Virtual", MessageCircle], ["/aluno/historico", "Minhas Solicitações", ListChecks],
] as const;
const G = [
  ["/admin", "Painel", LayoutDashboard], ["/admin/cardapios", "Cardápios", Utensils],
  ["/admin/solicitacoes", "Solicitações", ClipboardList], ["/admin/alunos", "Alunos", Users],
  ["/admin/relatorios", "Relatórios", BarChart3],
] as const;

export default function Layout({ role }: { role: "aluno" | "admin" }) {
  const { loading, profile, aluno, signOut } = useAuth();
  if (loading) return <Loading />;
  if (!profile) return <Navigate to="/login" />;
  if (profile.role !== role) return <Navigate to={profile.role === "admin" ? "/admin" : "/aluno"} />;
  const items = role === "aluno" ? A : G;
  return (
    <div className="min-h-screen md:flex">
      <aside className="noprint border-b bg-white p-4 md:min-h-screen md:w-64 md:border-r">
        <Logo />
        <nav className="mt-4 flex gap-1 overflow-x-auto md:flex-col">
          {items.map(([to, l, I]) => (
            <NavLink key={to} to={to} end className={({ isActive }) =>
              `flex items-center gap-2 whitespace-nowrap rounded-xl px-3 py-2 text-sm font-semibold ${isActive ? "bg-gs text-g" : "text-gr hover:bg-slate-50"}`}>
              <I className="h-4 w-4" />{l}
            </NavLink>
          ))}
        </nav>
      </aside>
      <div className="flex-1">
        <header className="noprint flex items-center justify-between border-b bg-white px-6 py-3">
          <div>
            <p className="font-bold text-fl">{profile.nome}</p>
            <p className="text-xs text-gr">
              {role === "aluno" ? `Turma ${aluno?.turmas?.nome ?? "—"} · ` : "Gestão · "}
              {new Date().toLocaleDateString("pt-BR", { dateStyle: "full" })}
            </p>
          </div>
          <button onClick={signOut} className="btn-o flex items-center gap-1 text-sm"><LogOut className="h-4 w-4" />Sair</button>
        </header>
        <main className="page mx-auto max-w-5xl p-6"><Outlet /></main>
      </div>
    </div>
  );
}
NUTRIE_EOF

cat > src/pages/Landing.tsx <<'NUTRIE_EOF'
import { Link } from "react-router-dom";
import { Logo } from "../components/Layout";
import { Utensils, CheckCircle2, MessageCircle, Recycle } from "lucide-react";

const F = [
  [Utensils, "Cardápio Inteligente", "Consulte o cardápio diário e semanal em um só lugar."],
  [CheckCircle2, "Confirmação de Refeições", "Confirme com antecedência se vai almoçar na escola."],
  [MessageCircle, "Nutricionista Virtual", "A Nutri IA responde dúvidas de forma educativa."],
  [Recycle, "Gestão e Redução de Desperdício", "Planejamento com dados para servir melhor."],
] as const;

export default function Landing() {
  return (
    <div>
      <header className="flex items-center justify-between bg-white px-6 py-4">
        <Logo />
        <nav className="hidden gap-5 text-sm font-semibold text-gr md:flex">
          <a href="#inicio">Início</a><a href="#como">Como funciona</a>
          <a href="#funcoes">Cardápio</a><a href="#funcoes">Nutricionista Virtual</a>
        </nav>
        <div className="flex gap-2">
          <Link className="btn-o text-sm" to="/login">Acesso do Aluno</Link>
          <Link className="btn text-sm" to="/login">Acesso da Escola</Link>
        </div>
      </header>
      <section id="inicio" className="mx-auto grid max-w-6xl items-center gap-8 px-6 py-16 md:grid-cols-2">
        <div>
          <h1 className="text-4xl font-extrabold leading-tight text-fl">Uma alimentação escolar mais inteligente, saudável e sustentável.</h1>
          <p className="mt-4 text-gr">Uma plataforma que conecta estudantes e escolas, facilitando o planejamento das refeições, incentivando hábitos alimentares saudáveis e contribuindo para a redução do desperdício.</p>
          <div className="mt-6 flex gap-3">
            <Link to="/login" className="btn">Acessar plataforma</Link>
            <a href="#como" className="btn-o">Conhecer o projeto</a>
          </div>
        </div>
        <div className="grid h-72 place-items-center rounded-3xl bg-gradient-to-br from-g to-fl text-8xl">🥗</div>
      </section>
      <section id="funcoes" className="mx-auto grid max-w-6xl gap-4 px-6 md:grid-cols-4">
        {F.map(([I, t, d]) => (
          <div key={t} className="card"><I className="h-7 w-7 text-g" /><h3 className="mt-3 font-bold text-fl">{t}</h3><p className="mt-1 text-sm text-gr">{d}</p></div>
        ))}
      </section>
      <section id="como" className="mx-auto max-w-4xl px-6 py-16 text-center">
        <h2 className="text-2xl font-extrabold text-fl">Como a tecnologia transforma o planejamento</h2>
        <p className="mt-3 text-gr">Com a confirmação antecipada, a escola sabe quantas refeições preparar. Com os relatórios, acompanha o planejamento e, quando há registros, o aproveitamento. A Nutri IA complementa com educação alimentar, sem substituir a nutricionista.</p>
      </section>
    </div>
  );
}
NUTRIE_EOF

cat > src/pages/Login.tsx <<'NUTRIE_EOF'
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import { supabase } from "../lib/supabase";
import { Logo } from "../components/Layout";

export default function Login() {
  const [novo, setNovo] = useState(false);
  const [nome, setN] = useState(""); const [mat, setM] = useState("");
  const [email, setE] = useState(""); const [pw, setP] = useState("");
  const [err, setErr] = useState(""); const [busy, setB] = useState(false);
  const nav = useNavigate();

  async function enviar(e: React.FormEvent) {
    e.preventDefault(); setB(true); setErr("");
    if (novo) {
      const { error } = await supabase.auth.signUp({ email, password: pw });
      if (error) { setB(false); return setErr(error.message); }
      const { error: e2 } = await supabase.rpc("vincular_aluno", { _matricula: mat, _nome: nome });
      if (e2) { setB(false); return setErr("Matrícula não encontrada ou já utilizada."); }
    } else {
      const { error } = await supabase.auth.signInWithPassword({ email, password: pw });
      if (error) { setB(false); return setErr("E-mail ou senha incorretos."); }
    }
    setB(false); nav("/aluno");
  }

  return (
    <div className="grid min-h-screen place-items-center p-4">
      <form onSubmit={enviar} className="card w-full max-w-sm space-y-3">
        <Logo />
        <h1 className="text-xl font-bold text-fl">{novo ? "Primeiro acesso" : "Entrar"}</h1>
        {novo && <>
          <input className="inp" placeholder="Nome" value={nome} onChange={e => setN(e.target.value)} required />
          <input className="inp" placeholder="Matrícula" value={mat} onChange={e => setM(e.target.value)} required />
        </>}
        <input className="inp" type="email" placeholder="E-mail" value={email} onChange={e => setE(e.target.value)} required />
        <input className="inp" type="password" minLength={6} placeholder="Senha" value={pw} onChange={e => setP(e.target.value)} required />
        {err && <p className="text-sm text-red-600">{err}</p>}
        <button className="btn w-full" disabled={busy}>{busy ? "Aguarde…" : novo ? "Criar acesso" : "Entrar"}</button>
        <button type="button" className="w-full text-sm text-g" onClick={() => setNovo(!novo)}>
          {novo ? "Já tenho acesso" : "Primeiro acesso do aluno"}
        </button>
      </form>
    </div>
  );
}
NUTRIE_EOF

cat > src/pages/Confirmar.tsx <<'NUTRIE_EOF'
import { useEffect, useState } from "react";
import { supabase } from "../lib/supabase";

const amanha = () => { const d = new Date(); d.setDate(d.getDate() + 1); return d.toISOString().slice(0, 10); };

export default function Confirmar() {
  const [prato, setPrato] = useState<{ nome_prato: string; alimentos: string[]; imagem_url?: string } | null>(null);
  const [resp, setResp] = useState<string | null>(null);
  const [pendente, setPendente] = useState<"SIM" | "NAO" | null>(null);
  const [msg, setMsg] = useState("");

  useEffect(() => {
    (async () => {
      const data = amanha();
      const { data: item } = await supabase.from("itens_cardapio").select("*").eq("data", data).maybeSingle();
      setPrato(item);
      const { data: s } = await supabase.from("solicitacoes").select("resposta").eq("data_refeicao", data).maybeSingle();
      setResp(s?.resposta ?? null);
    })();
  }, []);

  async function confirmar() {
    const { data: aluno } = await supabase.from("alunos").select("id").single();
    const { error } = await supabase.from("solicitacoes")
      .upsert({ aluno_id: aluno!.id, data_refeicao: amanha(), resposta: pendente }, { onConflict: "aluno_id,data_refeicao" });
    setMsg(error ? error.message : "Resposta registrada!");
    if (!error) setResp(pendente);
    setPendente(null);
  }

  return (
    <section className="rounded-2xl bg-white p-6 shadow-sm">
      <h1 className="text-2xl font-extrabold text-fl">Você vai almoçar na escola amanhã?</h1>
      {prato && <>
        {prato.imagem_url
          ? <img src={prato.imagem_url} alt="" className="my-4 h-48 w-full rounded-xl object-cover" />
          : <div className="my-4 grid h-48 place-items-center rounded-xl bg-gs text-6xl">🍽️</div>}
        <p className="font-semibold">{prato.nome_prato}</p>
        <p className="text-slate-500">{prato.alimentos.join(" · ")}</p>
      </>}
      {resp && <p className="mt-2 inline-block rounded-full bg-gs px-3 py-1 text-sm text-g">Resposta atual: {resp}</p>}
      <div className="mt-4 flex gap-3">
        <button onClick={() => setPendente("SIM")} className="flex-1 rounded-xl bg-g py-4 font-bold text-white">SIM, VOU ALMOÇAR</button>
        <button onClick={() => setPendente("NAO")} className="flex-1 rounded-xl bg-y py-4 font-bold">NÃO VOU ALMOÇAR</button>
      </div>
      {pendente && (
        <div className="fixed inset-0 grid place-items-center bg-black/40">
          <div className="rounded-2xl bg-white p-6">
            <p>Registrar "{pendente}" para amanhã?</p>
            <button onClick={confirmar} className="mr-2 mt-3 rounded-lg bg-g px-4 py-2 text-white">Confirmar</button>
            <button onClick={() => setPendente(null)} className="rounded-lg border px-4 py-2">Cancelar</button>
          </div>
        </div>
      )}
      {msg && <p className="mt-3 text-sm">{msg}</p>}
    </section>
  );
}
NUTRIE_EOF

cat > src/pages/aluno/Home.tsx <<'NUTRIE_EOF'
import { useEffect, useState } from "react";
import { Link } from "react-router-dom";
import { supabase } from "../../lib/supabase";
import { useAuth } from "../../lib/auth";
import { PratoCard, Stat } from "../../components/ui";
import { iso, addDays, Item } from "../../lib/util";

export default function Home() {
  const { aluno, profile } = useAuth();
  const [hoje, setH] = useState<Item | null>(null);
  const [am, setA] = useState<Item | null>(null);
  const [st, setSt] = useState("Pendente");

  useEffect(() => {
    const h = iso(new Date()), a = iso(addDays(new Date(), 1));
    supabase.from("itens_cardapio").select("*").in("data", [h, a]).then(({ data }) => {
      const d = (data as Item[]) ?? [];
      setH(d.find(x => x.data === h) ?? null); setA(d.find(x => x.data === a) ?? null);
    });
    supabase.from("solicitacoes").select("resposta").eq("data_refeicao", a).maybeSingle()
      .then(({ data }) => data && setSt(data.resposta === "SIM" ? "Confirmado" : "Não vai almoçar"));
  }, []);

  return (
    <div>
      <h1 className="text-2xl font-extrabold text-fl">Olá, {aluno?.nome ?? profile?.nome}! Seja bem-vindo à NUTRIE.</h1>
      <div className="mt-4 grid gap-4 sm:grid-cols-3">
        <Stat label="Refeição de hoje" value={<span className="text-lg">{hoje?.nome_prato ?? "—"}</span>} />
        <Stat label="Próxima refeição" value={<span className="text-lg">{am?.nome_prato ?? "—"}</span>} />
        <Stat label="Status da confirmação" value={<span className="text-lg">{st}</span>} />
      </div>
      <h2 className="mb-3 mt-8 text-lg font-bold text-fl">Sua alimentação começa com boas escolhas.</h2>
      {hoje && <div className="max-w-md"><PratoCard it={hoje} /></div>}
      <div className="card mt-6 flex items-center justify-between bg-gs">
        <p className="font-bold text-fl">Tem dúvidas sobre alimentação? Converse com a Nutri!</p>
        <Link className="btn" to="/aluno/nutri">Conversar agora</Link>
      </div>
    </div>
  );
}
NUTRIE_EOF

cat > src/pages/aluno/Cardapio.tsx <<'NUTRIE_EOF'
import { useEffect, useState } from "react";
import { supabase } from "../../lib/supabase";
import { PratoCard, Empty, Loading, Modal } from "../../components/ui";
import { iso, addDays, monday, Item } from "../../lib/util";

export default function Cardapio({ modo }: { modo: "hoje" | "semana" }) {
  const [off, setOff] = useState(0);
  const [its, setIts] = useState<Item[] | null>(null);
  const [sel, setSel] = useState<Item | null>(null);

  useEffect(() => {
    setIts(null);
    const ini = modo === "hoje" ? new Date() : addDays(monday(), off * 7);
    const fim = modo === "hoje" ? ini : addDays(ini, 4);
    supabase.from("itens_cardapio").select("*").gte("data", iso(ini)).lte("data", iso(fim)).order("data")
      .then(({ data }) => setIts((data as Item[]) ?? []));
  }, [off, modo]);

  return (
    <div>
      <div className="mb-4 flex items-center justify-between">
        <h1 className="text-2xl font-extrabold text-fl">{modo === "hoje" ? "Cardápio de Hoje" : "Cardápio Semanal"}</h1>
        {modo === "semana" && (
          <div className="flex gap-2">
            <button className="btn-o" onClick={() => setOff(off - 1)}>←</button>
            <button className="btn-o" onClick={() => setOff(0)}>Atual</button>
            <button className="btn-o" onClick={() => setOff(off + 1)}>→</button>
          </div>
        )}
      </div>
      <p className="mb-4 rounded-xl bg-y/30 px-3 py-2 text-xs text-fl">Cardápio de exemplo, sujeito à validação da nutricionista responsável pela escola.</p>
      {its === null ? <Loading /> : its.length === 0 ? <Empty text="Nenhum cardápio publicado para este período." /> : (
        <div className="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
          {its.map(i => <PratoCard key={i.id} it={i} onOpen={() => setSel(i)} />)}
        </div>
      )}
      <Modal open={!!sel} title={sel?.nome_prato ?? ""} onClose={() => setSel(null)}>
        <ul className="list-disc pl-5 text-sm">{sel?.alimentos.map(a => <li key={a}>{a}</li>)}</ul>
        <button className="btn mt-4" onClick={() => setSel(null)}>Fechar</button>
      </Modal>
    </div>
  );
}
NUTRIE_EOF

cat > src/pages/aluno/Historico.tsx <<'NUTRIE_EOF'
import { useEffect, useState } from "react";
import { supabase } from "../../lib/supabase";
import { Empty, Loading } from "../../components/ui";
import { br } from "../../lib/util";

export default function Historico() {
  const [r, setR] = useState<any[] | null>(null);
  useEffect(() => {
    supabase.from("solicitacoes").select("data_refeicao,resposta,criado_em")
      .order("data_refeicao", { ascending: false }).then(({ data }) => setR(data ?? []));
  }, []);
  if (!r) return <Loading />;
  if (!r.length) return <Empty text="Você ainda não respondeu nenhuma solicitação." />;
  return (
    <div className="card">
      <h1 className="mb-3 text-xl font-bold text-fl">Minhas Solicitações</h1>
      <table className="w-full text-sm">
        <thead><tr className="text-left text-gr"><th>Refeição</th><th>Resposta</th><th>Registrada em</th></tr></thead>
        <tbody>{r.map(x => (
          <tr key={x.data_refeicao} className="border-t">
            <td className="py-2">{br(x.data_refeicao)}</td>
            <td>{x.resposta === "SIM" ? "Vou almoçar" : "Não vou"}</td>
            <td>{new Date(x.criado_em).toLocaleString("pt-BR")}</td>
          </tr>
        ))}</tbody>
      </table>
    </div>
  );
}
NUTRIE_EOF

cat > src/pages/aluno/Nutri.tsx <<'NUTRIE_EOF'
import { useEffect, useRef, useState } from "react";
import { Send, Leaf } from "lucide-react";
import { supabase, perguntarNutri } from "../../lib/supabase";

const SUG = ["Por que é importante comer frutas?", "Qual a importância do feijão?", "Como montar uma alimentação equilibrada?",
  "Por que devemos beber água?", "Quais são os benefícios dos legumes?", "Como evitar o desperdício de alimentos?",
  "O que torna uma refeição nutritiva?", "O que tem de almoço hoje?"];
type M = { papel: "user" | "assistant"; conteudo: string };

export default function Nutri() {
  const [msgs, setM] = useState<M[]>([]);
  const [cid, setC] = useState<string>();
  const [txt, setT] = useState("");
  const [busy, setB] = useState(false);
  const end = useRef<HTMLDivElement>(null);

  useEffect(() => {
    (async () => {
      const { data: c } = await supabase.from("conversas").select("id").order("criado_em", { ascending: false }).limit(1).maybeSingle();
      if (c) {
        setC(c.id);
        const { data } = await supabase.from("mensagens").select("papel,conteudo").eq("conversa_id", c.id).order("criado_em");
        setM((data as M[]) ?? []);
      }
    })();
  }, []);
  useEffect(() => { end.current?.scrollIntoView({ behavior: "smooth" }); }, [msgs, busy]);

  async function enviar(p?: string) {
    const q = (p ?? txt).trim();
    if (!q || busy) return;
    setT(""); setM(m => [...m, { papel: "user", conteudo: q }]); setB(true);
    try {
      const r = await perguntarNutri(q, cid);
      setC(r.conversaId); setM(m => [...m, { papel: "assistant", conteudo: r.resposta }]);
    } catch {
      setM(m => [...m, { papel: "assistant", conteudo: "Não consegui responder agora. Tente novamente em instantes." }]);
    }
    setB(false);
  }

  return (
    <div className="card flex h-[75vh] flex-col">
      <div className="flex items-center gap-3 border-b pb-3">
        <div className="grid h-11 w-11 place-items-center rounded-full bg-g text-white"><Leaf /></div>
        <div><p className="font-bold text-fl">Nutri IA</p><p className="text-xs text-gr">Sua assistente virtual de alimentação saudável.</p></div>
      </div>
      <div className="flex-1 space-y-2 overflow-y-auto py-4">
        {msgs.length === 0 && <p className="text-gr">Oi! Escolha uma pergunta abaixo ou escreva a sua.</p>}
        {msgs.map((m, i) => (
          <div key={i} className={`max-w-[85%] rounded-2xl px-4 py-2 text-sm ${m.papel === "user" ? "ml-auto bg-g text-white" : "bg-gs"}`}>{m.conteudo}</div>
        ))}
        {busy && <div className="w-fit animate-pulse rounded-2xl bg-gs px-4 py-2 text-sm">Nutri IA está digitando…</div>}
        <div ref={end} />
      </div>
      <div className="flex gap-2 overflow-x-auto pb-2">
        {SUG.map(s => <button key={s} onClick={() => enviar(s)} className="btn-o whitespace-nowrap py-1 text-xs">{s}</button>)}
      </div>
      <div className="flex gap-2">
        <input className="inp" value={txt} maxLength={500} onChange={e => setT(e.target.value)}
          onKeyDown={e => e.key === "Enter" && enviar()} placeholder="Digite sua pergunta" />
        <button className="btn" onClick={() => enviar()} disabled={busy}><Send className="h-4 w-4" /></button>
      </div>
    </div>
  );
}
NUTRIE_EOF

cat > src/pages/admin/Dashboard.tsx <<'NUTRIE_EOF'
import { useEffect, useState } from "react";
import { BarChart, Bar, XAxis, YAxis, Tooltip, ResponsiveContainer, LineChart, Line, CartesianGrid } from "recharts";
import { supabase } from "../../lib/supabase";
import { Stat, Loading } from "../../components/ui";
import { iso, addDays, br } from "../../lib/util";

export default function Dashboard() {
  const [d, setD] = useState<any>(null);

  async function load() {
    const ini = iso(addDays(new Date(), -14)); const fim = iso(addDays(new Date(), 7));
    const [{ count: al }, { data: s }, { data: sv }] = await Promise.all([
      supabase.from("alunos").select("id", { count: "exact", head: true }),
      supabase.from("solicitacoes").select("data_refeicao,resposta,alunos(turmas(nome))").gte("data_refeicao", ini).lte("data_refeicao", fim),
      supabase.from("refeicoes_servidas").select("data,planejadas,servidas").gte("data", ini).lte("data", fim).order("data"),
    ]);
    const rows = (s as any[]) ?? [];
    const dia: Record<string, any> = {}, tur: Record<string, number> = {};
    rows.forEach(r => {
      const k = r.data_refeicao;
      dia[k] ??= { dia: br(k).slice(0, 5), SIM: 0, NAO: 0 };
      dia[k][r.resposta]++;
      const t = r.alunos?.turmas?.nome ?? "—";
      tur[t] = (tur[t] ?? 0) + 1;
    });
    const conf = rows.filter(r => r.resposta === "SIM").length;
    setD({
      al: al ?? 0, conf, neg: rows.length - conf, pend: Math.max((al ?? 0) - rows.length, 0),
      dias: Object.keys(dia).sort().map(k => dia[k]),
      turmas: Object.entries(tur).map(([turma, n]) => ({ turma, n })),
      cmp: (sv ?? []).map(x => ({ dia: br(x.data).slice(0, 5), Planejadas: x.planejadas, Confirmadas: dia[x.data]?.SIM ?? 0 })),
    });
  }

  useEffect(() => {
    load();
    const ch = supabase.channel("sol").on("postgres_changes", { event: "*", schema: "public", table: "solicitacoes" }, load).subscribe();
    return () => { supabase.removeChannel(ch); };
  }, []);

  if (!d) return <Loading />;
  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-extrabold text-fl">Painel da Gestão</h1>
      <div className="grid gap-4 sm:grid-cols-2 lg:grid-cols-5">
        <Stat label="Alunos" value={d.al} /><Stat label="Confirmações" value={d.conf} />
        <Stat label="Respostas negativas" value={d.neg} /><Stat label="Pendências" value={d.pend} />
        <Stat label="Refeições previstas" value={d.conf} />
      </div>
      <div className="grid gap-4 md:grid-cols-2">
        <div className="card"><h3 className="mb-2 font-bold text-fl">Confirmações por dia</h3>
          <ResponsiveContainer height={220}><BarChart data={d.dias}><XAxis dataKey="dia" /><YAxis allowDecimals={false} /><Tooltip />
            <Bar dataKey="SIM" fill="#27845A" radius={[6, 6, 0, 0]} /><Bar dataKey="NAO" fill="#F5C66A" radius={[6, 6, 0, 0]} /></BarChart></ResponsiveContainer></div>
        <div className="card"><h3 className="mb-2 font-bold text-fl">Solicitações por turma</h3>
          <ResponsiveContainer height={220}><BarChart data={d.turmas}><XAxis dataKey="turma" /><YAxis allowDecimals={false} /><Tooltip />
            <Bar dataKey="n" fill="#174D3A" radius={[6, 6, 0, 0]} /></BarChart></ResponsiveContainer></div>
        <div className="card"><h3 className="mb-2 font-bold text-fl">Evolução semanal</h3>
          <ResponsiveContainer height={220}><LineChart data={d.dias}><CartesianGrid strokeDasharray="3 3" /><XAxis dataKey="dia" /><YAxis allowDecimals={false} /><Tooltip />
            <Line dataKey="SIM" stroke="#27845A" strokeWidth={2} /></LineChart></ResponsiveContainer></div>
        <div className="card"><h3 className="mb-2 font-bold text-fl">Planejadas × confirmadas</h3>
          {d.cmp.length
            ? <ResponsiveContainer height={220}><BarChart data={d.cmp}><XAxis dataKey="dia" /><YAxis /><Tooltip />
                <Bar dataKey="Planejadas" fill="#64748B" /><Bar dataKey="Confirmadas" fill="#27845A" /></BarChart></ResponsiveContainer>
            : <p className="text-sm text-gr">Sem registros de refeições planejadas ainda.</p>}
        </div>
      </div>
    </div>
  );
}
NUTRIE_EOF

cat > src/pages/admin/Cardapios.tsx <<'NUTRIE_EOF'
import { useEffect, useState } from "react";
import { Trash2, Pencil } from "lucide-react";
import { supabase } from "../../lib/supabase";
import { Modal, Toast, useToast, Empty, Loading } from "../../components/ui";
import { Item, br, dia, iso, monday } from "../../lib/util";

const vazio = { id: "", data: iso(new Date()), nome_prato: "", alimentos: "", imagem_url: "" };

export default function Cardapios() {
  const [its, setIts] = useState<Item[] | null>(null);
  const [f, setF] = useState<any>(null);
  const [del, setDel] = useState<Item | null>(null);
  const [file, setFile] = useState<File | null>(null);
  const t = useToast();

  const load = () => supabase.from("itens_cardapio").select("*").order("data", { ascending: false }).limit(60)
    .then(({ data }) => setIts((data as Item[]) ?? []));
  useEffect(() => { load(); }, []);

  async function salvar() {
    if (!f.nome_prato || !f.data) return t.show("Preencha data e nome do prato.");
    let url = f.imagem_url || null;
    if (file) {
      const p = `${Date.now()}-${file.name}`;
      const { error } = await supabase.storage.from("pratos").upload(p, file);
      if (error) return t.show("Erro no upload.");
      url = supabase.storage.from("pratos").getPublicUrl(p).data.publicUrl;
    }
    const ini = iso(monday(new Date(f.data + "T12:00:00")));
    let { data: c } = await supabase.from("cardapios").select("id").eq("semana_inicio", ini).maybeSingle();
    if (!c) c = (await supabase.from("cardapios").insert({ semana_inicio: ini, publicado: true }).select("id").single()).data;
    const row = {
      cardapio_id: c!.id, data: f.data, nome_prato: f.nome_prato,
      alimentos: String(f.alimentos).split(",").map((s: string) => s.trim()).filter(Boolean), imagem_url: url,
    };
    const { error } = f.id
      ? await supabase.from("itens_cardapio").update(row).eq("id", f.id)
      : await supabase.from("itens_cardapio").insert(row);
    if (error) return t.show("Erro ao salvar.");
    t.show("Refeição salva!"); setF(null); setFile(null); load();
  }

  async function excluir() {
    await supabase.from("itens_cardapio").delete().eq("id", del!.id);
    setDel(null); t.show("Refeição excluída."); load();
  }

  return (
    <div>
      <div className="mb-4 flex justify-between">
        <h1 className="text-2xl font-extrabold text-fl">Cardápios</h1>
        <button className="btn" onClick={() => setF({ ...vazio })}>Nova refeição</button>
      </div>
      {its === null ? <Loading /> : !its.length ? <Empty text="Nenhuma refeição cadastrada." /> : (
        <div className="card divide-y">
          {its.map(i => (
            <div key={i.id} className="flex items-center justify-between py-3">
              <div>
                <p className="font-semibold text-fl">{i.nome_prato}</p>
                <p className="text-xs capitalize text-gr">{dia(i.data)} · {br(i.data)} · {i.alimentos.join(", ")}</p>
              </div>
              <div className="flex gap-2">
                <button className="btn-o p-2" onClick={() => setF({ ...i, alimentos: i.alimentos.join(", "), imagem_url: i.imagem_url ?? "" })}><Pencil className="h-4 w-4" /></button>
                <button className="btn-o p-2" onClick={() => setDel(i)}><Trash2 className="h-4 w-4" /></button>
              </div>
            </div>
          ))}
        </div>
      )}
      <Modal open={!!f} title={f?.id ? "Editar refeição" : "Nova refeição"} onClose={() => setF(null)}>
        {f && (
          <div className="space-y-2">
            <input type="date" className="inp" value={f.data} onChange={e => setF({ ...f, data: e.target.value })} />
            <input className="inp" placeholder="Nome do prato" value={f.nome_prato} onChange={e => setF({ ...f, nome_prato: e.target.value })} />
            <input className="inp" placeholder="Alimentos (separados por vírgula)" value={f.alimentos} onChange={e => setF({ ...f, alimentos: e.target.value })} />
            <input type="file" accept="image/*" onChange={e => setFile(e.target.files?.[0] ?? null)} />
            <button className="btn w-full" onClick={salvar}>Salvar</button>
          </div>
        )}
      </Modal>
      <Modal open={!!del} title="Excluir refeição?" onClose={() => setDel(null)}>
        <p className="text-sm">"{del?.nome_prato}" será removida.</p>
        <button className="btn mt-3" onClick={excluir}>Excluir</button>
      </Modal>
      <Toast msg={t.msg} onDone={t.clear} />
    </div>
  );
}
NUTRIE_EOF

cat > src/pages/admin/Solicitacoes.tsx <<'NUTRIE_EOF'
import { useEffect, useMemo, useState } from "react";
import * as XLSX from "xlsx";
import { supabase } from "../../lib/supabase";
import { Empty, Loading } from "../../components/ui";
import { br } from "../../lib/util";

const PG = 15;

export default function Solicitacoes() {
  const [rows, setR] = useState<any[] | null>(null);
  const [q, setQ] = useState(""); const [resp, setResp] = useState(""); const [pg, setPg] = useState(0);

  const load = () => supabase.from("solicitacoes")
    .select("data_refeicao,resposta,criado_em,alunos(nome,matricula,turmas(nome))")
    .order("criado_em", { ascending: false }).limit(1000)
    .then(({ data }) => setR((data ?? []).map((r: any) => ({
      Nome: r.alunos?.nome, Matrícula: r.alunos?.matricula, Turma: r.alunos?.turmas?.nome,
      "Data da refeição": br(r.data_refeicao), Resposta: r.resposta === "SIM" ? "Sim" : "Não",
      Horário: new Date(r.criado_em).toLocaleTimeString("pt-BR"),
    }))));

  useEffect(() => {
    load();
    const ch = supabase.channel("sol2").on("postgres_changes", { event: "*", schema: "public", table: "solicitacoes" }, load).subscribe();
    return () => { supabase.removeChannel(ch); };
  }, []);

  const fil = useMemo(() => (rows ?? []).filter(r =>
    (!resp || r.Resposta === resp) && `${r.Nome} ${r.Matrícula} ${r.Turma}`.toLowerCase().includes(q.toLowerCase())), [rows, q, resp]);

  const exportar = () => {
    const ws = XLSX.utils.json_to_sheet(fil); const wb = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(wb, ws, "Solicitações"); XLSX.writeFile(wb, "solicitacoes.xlsx");
  };

  if (!rows) return <Loading />;
  return (
    <div>
      <h1 className="mb-4 text-2xl font-extrabold text-fl">Solicitações</h1>
      <div className="mb-3 flex flex-wrap gap-2">
        <input className="inp max-w-xs" placeholder="Buscar nome, matrícula ou turma" value={q} onChange={e => { setQ(e.target.value); setPg(0); }} />
        <select className="inp max-w-[160px]" value={resp} onChange={e => { setResp(e.target.value); setPg(0); }}>
          <option value="">Todas</option><option>Sim</option><option>Não</option>
        </select>
        <button className="btn-o" onClick={exportar}>Exportar Excel</button>
      </div>
      {!fil.length ? <Empty text="Nenhuma solicitação encontrada." /> : (
        <div className="card overflow-x-auto">
          <table className="w-full text-sm">
            <thead><tr className="text-left text-gr">{Object.keys(fil[0]).map(k => <th key={k} className="py-1">{k}</th>)}</tr></thead>
            <tbody>{fil.slice(pg * PG, pg * PG + PG).map((r, i) => (
              <tr key={i} className="border-t">{Object.values(r).map((v: any, j) => <td key={j} className="py-2">{v}</td>)}</tr>
            ))}</tbody>
          </table>
          <div className="mt-3 flex items-center justify-between text-sm">
            <span className="text-gr">{fil.length} registros</span>
            <div className="flex gap-2">
              <button className="btn-o py-1" disabled={pg === 0} onClick={() => setPg(pg - 1)}>←</button>
              <button className="btn-o py-1" disabled={(pg + 1) * PG >= fil.length} onClick={() => setPg(pg + 1)}>→</button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
NUTRIE_EOF

cat > src/pages/admin/Alunos.tsx <<'NUTRIE_EOF'
import { useEffect, useState } from "react";
import * as XLSX from "xlsx";
import { supabase } from "../../lib/supabase";
import { Toast, useToast, Empty, Loading } from "../../components/ui";

export default function Alunos() {
  const [al, setAl] = useState<any[] | null>(null);
  const [n, setN] = useState(""); const [m, setM] = useState(""); const [tu, setTu] = useState("");
  const t = useToast();

  const load = () => supabase.from("alunos").select("id,nome,matricula,turmas(nome)").order("nome").then(({ data }) => setAl(data ?? []));
  useEffect(() => { load(); }, []);

  async function turmaId(nome: string) {
    const { data } = await supabase.from("turmas").upsert({ nome }, { onConflict: "nome" }).select("id").single();
    return data!.id as string;
  }
  async function add() {
    if (!n || !m || !tu) return t.show("Preencha todos os campos.");
    const { error } = await supabase.from("alunos").insert({ nome: n, matricula: m, turma_id: await turmaId(tu) });
    if (error) return t.show("Matrícula já existe.");
    setN(""); setM(""); t.show("Aluno cadastrado!"); load();
  }
  async function importar(f: File) {
    const wb = XLSX.read(await f.arrayBuffer());
    const rows = XLSX.utils.sheet_to_json<any>(wb.Sheets[wb.SheetNames[0]]);
    let ok = 0;
    for (const r of rows) {
      const nome = r.Nome ?? r.nome, mat = String(r.Matricula ?? r.Matrícula ?? r.matricula ?? ""), tur = r.Turma ?? r.turma;
      if (!nome || !mat || !tur) continue;
      const { error } = await supabase.from("alunos").upsert({ nome, matricula: mat, turma_id: await turmaId(String(tur)) }, { onConflict: "matricula" });
      if (!error) ok++;
    }
    t.show(`${ok} alunos importados.`); load();
  }

  return (
    <div>
      <h1 className="mb-4 text-2xl font-extrabold text-fl">Alunos</h1>
      <div className="card mb-4 grid gap-2 md:grid-cols-4">
        <input className="inp" placeholder="Nome" value={n} onChange={e => setN(e.target.value)} />
        <input className="inp" placeholder="Matrícula" value={m} onChange={e => setM(e.target.value)} />
        <input className="inp" placeholder="Turma" value={tu} onChange={e => setTu(e.target.value)} />
        <button className="btn" onClick={add}>Cadastrar</button>
        <label className="btn-o cursor-pointer text-center md:col-span-4">
          Importar planilha (Nome, Matricula, Turma)
          <input type="file" hidden accept=".xlsx,.xls,.csv" onChange={e => e.target.files?.[0] && importar(e.target.files[0])} />
        </label>
      </div>
      {al === null ? <Loading /> : !al.length ? <Empty text="Nenhum aluno cadastrado." /> : (
        <div className="card">
          <table className="w-full text-sm">
            <thead><tr className="text-left text-gr"><th>Nome</th><th>Matrícula</th><th>Turma</th></tr></thead>
            <tbody>{al.map(a => <tr key={a.id} className="border-t"><td className="py-2">{a.nome}</td><td>{a.matricula}</td><td>{a.turmas?.nome}</td></tr>)}</tbody>
          </table>
        </div>
      )}
      <Toast msg={t.msg} onDone={t.clear} />
    </div>
  );
}
NUTRIE_EOF

cat > src/pages/admin/Relatorios.tsx <<'NUTRIE_EOF'
import { useEffect, useState } from "react";
import * as XLSX from "xlsx";
import { supabase } from "../../lib/supabase";
import { Stat, Loading } from "../../components/ui";
import { br } from "../../lib/util";

export default function Relatorios() {
  const [sv, setSv] = useState<any[] | null>(null);
  const [conf, setConf] = useState<Record<string, number>>({});

  useEffect(() => {
    supabase.from("refeicoes_servidas").select("*").order("data", { ascending: false }).limit(60).then(({ data }) => setSv(data ?? []));
    supabase.from("solicitacoes").select("data_refeicao").eq("resposta", "SIM").then(({ data }) => {
      const c: Record<string, number> = {};
      (data ?? []).forEach(r => c[r.data_refeicao] = (c[r.data_refeicao] ?? 0) + 1);
      setConf(c);
    });
  }, []);

  if (!sv) return <Loading />;
  const com = sv.filter(r => r.servidas != null);
  const plan = com.reduce((a, r) => a + (r.planejadas ?? 0), 0);
  const serv = com.reduce((a, r) => a + r.servidas, 0);
  const sobras = com.reduce((a, r) => a + Number(r.sobras_kg ?? 0), 0);
  const rows = sv.map(r => ({
    Data: br(r.data), Planejadas: r.planejadas, Confirmadas: conf[r.data] ?? 0,
    Servidas: r.servidas ?? "—", "Sobras (kg)": r.sobras_kg ?? "—",
  }));
  const xl = () => {
    const wb = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(wb, XLSX.utils.json_to_sheet(rows), "Relatório");
    XLSX.writeFile(wb, "relatorio-nutrie.xlsx");
  };

  return (
    <div className="space-y-6">
      <div className="noprint flex justify-between">
        <h1 className="text-2xl font-extrabold text-fl">Relatórios</h1>
        <div className="flex gap-2">
          <button className="btn-o" onClick={xl}>Excel</button>
          <button className="btn" onClick={() => window.print()}>PDF</button>
        </div>
      </div>
      <section>
        <h2 className="mb-3 text-lg font-bold text-fl">Impacto e Sustentabilidade</h2>
        {com.length === 0
          ? <div className="card text-sm text-gr">Ainda não há registros de refeições servidas. Os indicadores de aproveitamento aparecerão quando houver dados — nenhuma redução de desperdício é afirmada sem registros.</div>
          : <div className="grid gap-4 sm:grid-cols-3">
              <Stat label="Planejadas (com registro)" value={plan} /><Stat label="Servidas" value={serv} />
              <Stat label="Sobras registradas (kg)" value={sobras.toFixed(1)} />
            </div>}
      </section>
      <div className="card overflow-x-auto">
        <table className="w-full text-sm">
          <thead><tr className="text-left text-gr">{["Data", "Planejadas", "Confirmadas", "Servidas", "Sobras (kg)"].map(h => <th key={h}>{h}</th>)}</tr></thead>
          <tbody>{rows.map((r, i) => <tr key={i} className="border-t">{Object.values(r).map((v: any, j) => <td key={j} className="py-2">{v}</td>)}</tr>)}</tbody>
        </table>
      </div>
    </div>
  );
}
NUTRIE_EOF

cat > supabase/migrations/001_schema.sql <<'NUTRIE_EOF'
create table turmas(id uuid primary key default gen_random_uuid(), nome text unique not null);
create table profiles(id uuid primary key references auth.users on delete cascade, nome text not null, role text not null default 'aluno' check (role in ('aluno','admin')), created_at timestamptz default now());
create table alunos(id uuid primary key default gen_random_uuid(), user_id uuid unique references profiles(id), nome text not null, matricula text unique not null, turma_id uuid references turmas(id));
create table cardapios(id uuid primary key default gen_random_uuid(), semana_inicio date not null, publicado boolean default false, publicar_em timestamptz, demo boolean default false);
create table itens_cardapio(id uuid primary key default gen_random_uuid(), cardapio_id uuid references cardapios on delete cascade, data date not null, nome_prato text not null, alimentos text[] not null, imagem_url text);
create table solicitacoes(id uuid primary key default gen_random_uuid(), aluno_id uuid references alunos not null, data_refeicao date not null, resposta text not null check (resposta in ('SIM','NAO')), criado_em timestamptz default now(), unique(aluno_id,data_refeicao));
create table historico_alteracoes(id uuid primary key default gen_random_uuid(), tabela text, registro_id uuid, usuario_id uuid, dados jsonb, em timestamptz default now());
create table notificacoes(id uuid primary key default gen_random_uuid(), user_id uuid references profiles, titulo text, corpo text, lida boolean default false, criado_em timestamptz default now());
create table calendario_escolar(id uuid primary key default gen_random_uuid(), data date unique not null, letivo boolean default true, descricao text);
create table conversas(id uuid primary key default gen_random_uuid(), user_id uuid references profiles not null, criado_em timestamptz default now());
create table mensagens(id uuid primary key default gen_random_uuid(), conversa_id uuid references conversas on delete cascade, papel text check (papel in ('user','assistant')), conteudo text, criado_em timestamptz default now());
create table refeicoes_servidas(id uuid primary key default gen_random_uuid(), data date unique not null, planejadas int, servidas int, sobras_kg numeric);
create table config(chave text primary key, valor text);
insert into config values('prazo_alteracao','18:00');

create function is_admin() returns boolean language sql security definer stable as
$$ select exists(select 1 from profiles where id=auth.uid() and role='admin') $$;

create function bloquear_role() returns trigger language plpgsql as
$$ begin if new.role<>old.role and not is_admin() then raise exception 'sem permissão'; end if; return new; end $$;
create trigger t_role before update on profiles for each row execute function bloquear_role();

create function checar_prazo() returns trigger language plpgsql as $$
declare lim timestamp; begin
  select (new.data_refeicao - 1)::timestamp + valor::time into lim from config where chave='prazo_alteracao';
  if not is_admin() and (now() at time zone 'America/Fortaleza') > lim then raise exception 'prazo encerrado'; end if;
  return new; end $$;
create trigger t_prazo before insert or update on solicitacoes for each row execute function checar_prazo();

do $$ declare t text; begin
 foreach t in array array['turmas','profiles','alunos','cardapios','itens_cardapio','solicitacoes','historico_alteracoes','notificacoes','calendario_escolar','conversas','mensagens','refeicoes_servidas','config'] loop
  execute format('alter table %I enable row level security',t);
  execute format('create policy admin_all on %I for all using (is_admin()) with check (is_admin())',t);
 end loop; end $$;

create policy turmas_r on turmas for select using (auth.uid() is not null);
create policy cal_r on calendario_escolar for select using (auth.uid() is not null);
create policy cfg_r on config for select using (auth.uid() is not null);
create policy prof_own on profiles for select using (id=auth.uid());
create policy prof_upd on profiles for update using (id=auth.uid());
create policy aluno_own on alunos for select using (user_id=auth.uid());
create policy card_r on cardapios for select using (publicado and (publicar_em is null or publicar_em<=now()));
create policy itens_r on itens_cardapio for select using (exists(select 1 from cardapios c where c.id=cardapio_id and c.publicado and (c.publicar_em is null or c.publicar_em<=now())));
create policy sol_own_r on solicitacoes for select using (aluno_id in (select id from alunos where user_id=auth.uid()));
create policy sol_own_i on solicitacoes for insert with check (aluno_id in (select id from alunos where user_id=auth.uid()));
create policy sol_own_u on solicitacoes for update using (aluno_id in (select id from alunos where user_id=auth.uid()));
create policy notif_own on notificacoes for select using (user_id=auth.uid());
create policy conv_own on conversas for all using (user_id=auth.uid()) with check (user_id=auth.uid());
create policy msg_own on mensagens for select using (exists(select 1 from conversas c where c.id=conversa_id and c.user_id=auth.uid()));

-- privacidade: admin NÃO acessa conversas privadas
drop policy admin_all on conversas;
drop policy admin_all on mensagens;
create view nutri_stats as select date(criado_em) dia, count(*) conversas from conversas group by 1;
grant select on nutri_stats to authenticated;
NUTRIE_EOF

cat > supabase/migrations/002_funcoes_storage.sql <<'NUTRIE_EOF'
create function vincular_aluno(_matricula text, _nome text) returns void language plpgsql security definer as $$
begin
  update alunos set user_id = auth.uid() where matricula = _matricula and user_id is null;
  if not found then raise exception 'matrícula inválida'; end if;
  insert into profiles(id, nome, role) values (auth.uid(), _nome, 'aluno') on conflict (id) do nothing;
end $$;
grant execute on function vincular_aluno to authenticated;

insert into storage.buckets(id, name, public) values ('pratos','pratos',true) on conflict do nothing;
create policy pratos_read on storage.objects for select using (bucket_id='pratos');
create policy pratos_admin on storage.objects for all using (bucket_id='pratos' and is_admin()) with check (bucket_id='pratos' and is_admin());
NUTRIE_EOF

cat > supabase/seed/seed_demo.sql <<'NUTRIE_EOF'
-- Cardápio DEMONSTRATIVO (exemplo, sujeito à validação da nutricionista)
with c as (insert into cardapios(semana_inicio,publicado,demo) values (date_trunc('week', current_date)::date, true, true) returning id)
insert into itens_cardapio(cardapio_id,data,nome_prato,alimentos)
select c.id, date_trunc('week', current_date)::date + d, n, a from c, (values
 (0,'Arroz, feijão, frango e salada',array['Arroz branco','Feijão carioca','Frango ensopado','Salada de alface e tomate','Melancia']),
 (1,'Macarronada nutritiva',array['Macarrão com molho de tomate','Carne moída','Cenoura ralada','Salada verde','Banana']),
 (2,'Arroz com carne e legumes',array['Arroz','Feijão','Carne cozida com legumes','Abóbora refogada','Laranja']),
 (3,'Frango com purê',array['Arroz','Feijão','Frango desfiado','Purê de batata','Salada de beterraba','Maçã']),
 (4,'Refeição especial',array['Arroz','Feijão','Carne ao molho','Macaxeira cozida','Salada de verduras','Melão'])) v(d,n,a);
insert into turmas(nome) values ('1ºA'),('2ºB'),('3ºC') on conflict do nothing;
NUTRIE_EOF

cat > supabase/functions/nutri-ia/index.ts <<'NUTRIE_EOF'
import { createClient } from "npm:@supabase/supabase-js@2";
const cors = { "Access-Control-Allow-Origin": "*", "Access-Control-Allow-Headers": "authorization, content-type" };
const SYSTEM = `Você é a Nutri IA, assistente virtual educativa de alimentação saudável da NUTRIE.
- Responda em português brasileiro, com linguagem simples, acolhedora e educativa.
- Explique benefícios dos alimentos, a importância de variedade, de beber água, da alimentação escolar e de evitar desperdício, sem impor restrições.
- Use APENAS o cardápio fornecido abaixo para falar do que é servido. Não invente ingredientes nem informações nutricionais.
- Você NÃO diagnostica, NÃO prescreve dietas, NÃO recomenda restrições, suplementos ou medicamentos, NÃO avalia corpo e NÃO incentiva emagrecimento ou padrões estéticos.
- Sobre alergias, intolerâncias, doenças ou necessidades individuais, oriente procurar a nutricionista da escola, os profissionais da escola ou os responsáveis.
- Você é educativa e não substitui nutricionista.`;

Deno.serve(async (req) => {
  if (req.method === "OPTIONS") return new Response("ok", { headers: cors });
  const sb = createClient(Deno.env.get("SUPABASE_URL")!, Deno.env.get("SUPABASE_ANON_KEY")!,
    { global: { headers: { Authorization: req.headers.get("Authorization")! } } });
  const { data: { user } } = await sb.auth.getUser();
  if (!user) return new Response("unauthorized", { status: 401, headers: cors });

  const { conversaId, pergunta } = await req.json();
  if (!pergunta || String(pergunta).length > 500) return new Response("pergunta inválida", { status: 400, headers: cors });

  const desde = new Date(Date.now() - 3600_000).toISOString();
  const { count } = await sb.from("mensagens").select("id, conversas!inner(user_id)", { count: "exact", head: true })
    .eq("papel", "user").gte("criado_em", desde);
  if ((count ?? 0) >= 30) return new Response(JSON.stringify({ resposta: "Você fez muitas perguntas agora. Tente de novo daqui a pouco!" }), { headers: cors });

  let cid = conversaId;
  if (!cid) cid = (await sb.from("conversas").insert({ user_id: user.id }).select("id").single()).data!.id;

  const hoje = new Date().toISOString().slice(0, 10);
  const { data: itens } = await sb.from("itens_cardapio").select("data,nome_prato,alimentos").gte("data", hoje).order("data").limit(7);
  const cardapio = (itens ?? []).map((i) => `${i.data}: ${i.nome_prato} (${i.alimentos.join(", ")})`).join("\n") || "Nenhum cardápio publicado.";
  const { data: hist } = await sb.from("mensagens").select("papel,conteudo").eq("conversa_id", cid).order("criado_em").limit(12);

  const r = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: { "content-type": "application/json", "x-api-key": Deno.env.get("ANTHROPIC_API_KEY")!, "anthropic-version": "2023-06-01" },
    body: JSON.stringify({
      model: "claude-sonnet-5-5", max_tokens: 500,
      system: `${SYSTEM}\n\nData de hoje: ${hoje}\nCardápio publicado (exemplo sujeito à validação da nutricionista):\n${cardapio}`,
      messages: [...(hist ?? []).map((m) => ({ role: m.papel, content: m.conteudo })), { role: "user", content: pergunta }],
    }),
  });
  if (!r.ok) return new Response(JSON.stringify({ resposta: "Não consegui responder agora. Tente novamente." }), { status: 502, headers: cors });
  const resposta = (await r.json()).content?.[0]?.text ?? "";
  await sb.from("mensagens").insert([
    { conversa_id: cid, papel: "user", conteudo: pergunta },
    { conversa_id: cid, papel: "assistant", conteudo: resposta },
  ]);
  return new Response(JSON.stringify({ conversaId: cid, resposta }), { headers: { ...cors, "content-type": "application/json" } });
});
NUTRIE_EOF

npm install
echo "NUTRIE criado. Edite o arquivo .env e siga os passos de Supabase."
