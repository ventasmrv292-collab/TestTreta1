# Paper Trading Bot – Web App

Aplicación web para un bot de **paper trading** de futuros BTCUSDT. Incluye operaciones abiertas en tiempo real, histórico de trades, métricas de rendimiento y configuración de capital ficticio y riesgo.

## Stack

- **Next.js 14** (App Router) + TypeScript
- **TailwindCSS** + **shadcn/ui** (componentes Radix)
- **Supabase**: Auth, Postgres, Realtime
- **TanStack Table** y **TanStack Query**
- **Zod** para validaciones
- Precio BTC en tiempo real vía **WebSocket Binance**

## Requisitos

- Node.js 18+
- pnpm (recomendado) o npm
- Cuenta en [Supabase](https://supabase.com)

## Pasos para ejecutar

### 1. Clonar e instalar

```bash
cd Trading
pnpm install
```

### 2. Crear proyecto en Supabase

1. Entra en [supabase.com](https://supabase.com) y crea un proyecto.
2. En **Settings → API** copia:
   - **Project URL** → `NEXT_PUBLIC_SUPABASE_URL`
   - **anon public** key → `NEXT_PUBLIC_SUPABASE_ANON_KEY`

### 3. Crear tablas y RLS

En el **SQL Editor** de Supabase, ejecuta en este orden:

1. **Tablas**  
   Abre y ejecuta el contenido de:
   ```
   supabase/sql/01_tables.sql
   ```

2. **Políticas RLS**  
   Luego ejecuta:
   ```
   supabase/sql/02_rls.sql
   ```

(En algunos proyectos, el script de RLS incluye `ALTER PUBLICATION supabase_realtime ADD TABLE positions;`. Si falla, activa Realtime para la tabla `positions` desde **Database → Replication** en el dashboard de Supabase.)

### 4. Variables de entorno

Copia el ejemplo y rellena con los valores de tu proyecto:

```bash
cp .env.local.example .env.local
```

Edita `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=https://tu-proyecto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### 5. Auth en Supabase

- En **Authentication → Providers** deja habilitado **Email**.
- Para magic link: en **URL Configuration** pon como **Site URL** tu dominio (en local `http://localhost:3000`).
- Añade en **Redirect URLs**: `http://localhost:3000/auth/callback`.

### 6. Arrancar la app

```bash
pnpm dev
```

Abre [http://localhost:3000](http://localhost:3000). Serás redirigido a `/login`. Usa **Enviar enlace mágico** o **email + contraseña** (la primera vez con magic link se crea la cuenta).

## Estructura de rutas

| Ruta | Descripción |
|------|-------------|
| `/login` | Inicio de sesión (magic link o email/contraseña) |
| `/dashboard` | Métricas: Equity, PnL neto, win rate, drawdown |
| `/positions` | Posiciones abiertas (tabla Realtime + detalle) |
| `/trades` | Histórico de trades con filtros (fecha, símbolo, win/loss) |
| `/trades/[id]` | Detalle de un trade y timeline de eventos |
| `/settings` | Configuración del bot (paper balance, leverage, fees, riesgo, etc.) |

## Modelo de datos (Supabase)

- **bot_settings**: configuración por usuario (paper_balance, leverage, fees, slippage_bps, límites de riesgo, use_ai_filter).
- **positions**: posiciones abiertas (symbol, side, qty, entry_price, mark_price, leverage, unrealized_pnl, etc.).
- **trades**: operaciones cerradas (entry/exit, net_pnl, result WIN/LOSS/BREAKEVEN, exit_reason, strategy_name, campos AI).
- **trade_events**: eventos por trade/posición (ts, event_type, payload JSONB) para el timeline.

Todas las tablas usan **Row Level Security (RLS)** filtrado por `user_id`.

## Precio BTC en vivo

El navbar muestra el precio de BTC en tiempo real desde Binance Futures (WebSocket). El hook `useBtcPrice()` expone `price`, `change24h` y `status` (connecting | connected | error | closed).

## Scripts

- `pnpm dev` – Desarrollo
- `pnpm build` – Build de producción
- `pnpm start` – Servir build
- `pnpm lint` – Linter
