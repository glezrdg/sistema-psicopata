# Plan: La Mesa — Plataforma SaaS de Pedidos QR para Restaurantes

## Contexto

Rafa tiene un prototipo funcional en `C:\Users\rafa_\qr-restaurant-demo\` (menu.html + cocina.html) que demuestra un sistema de pedidos por QR con geofence, carrito, y dashboard de cocina. Actualmente usa BroadcastChannel + localStorage (solo funciona en el mismo navegador). El objetivo es convertirlo en un **SaaS multi-tenant real** donde multiples restaurantes se suscriban, configuren su menu desde un panel admin, y sus clientes ordenen escaneando QR.

**Stack del usuario**: Next.js 16, React 19, Tailwind 4, TypeScript, Shadcn/ui, Framer Motion, Vercel. No tiene experiencia previa con Supabase, Stripe, ni bases de datos en sus proyectos.

**Proyecto**: `D:\Desarrollo\la-mesa\`

---

## Tech Stack

| Capa | Tecnologia |
|------|-----------|
| Frontend | Next.js 16 + React 19 + Tailwind 4 |
| UI Components | Shadcn/ui + Lucide + Framer Motion |
| Base de datos | Supabase (PostgreSQL) |
| Auth | Supabase Auth (email/password) |
| Realtime | Supabase Realtime (reemplaza BroadcastChannel) |
| Storage | Supabase Storage (logos, fotos platos, QR codes) |
| QR Generation | qrcode (npm) |
| Charts | Recharts |
| Validacion | Zod |
| Pagos SaaS | Stripe (suscripciones) |
| Pagos Restaurante | Stripe Connect (USA) / Azul-Cardnet (DR, futuro) |
| Deploy | Vercel |

---

## Dependencias NPM

```bash
# Core
next react react-dom typescript

# Styling & UI
tailwindcss @tailwindcss/postcss shadcn tw-animate-css
class-variance-authority clsx tailwind-merge
lucide-react framer-motion

# Supabase
@supabase/supabase-js @supabase/ssr

# Utilities
zod date-fns sonner qrcode @types/qrcode recharts use-sound

# Payments (Fase 8)
stripe @stripe/stripe-js

# Dev
supabase @types/node @types/react @types/react-dom eslint eslint-config-next
```

---

## Esquema de Base de Datos

### Tablas (11 total)

```
restaurants           → Tenant raiz (nombre, slug, logo, colores, GPS, geofence, suscripcion)
restaurant_members    → Staff con roles (owner, admin, kitchen_staff, waiter)
menu_categories       → Categorias del menu por restaurante
menu_items            → Platos (nombre, precio, imagen, emoji, tags, status)
tables                → Mesas con QR generado
sessions              → Sesiones de cliente (token + geofence verificado + expiracion 2h)
orders                → Pedidos (mesa, status, total, timestamps por estado)
order_items           → Items del pedido (snapshot del nombre/precio al momento)
order_sequences       → Numeracion diaria por restaurante (ORD-001, ORD-002...)
daily_stats           → Stats pre-computados para reportes rapidos
invitations           → Invitaciones de staff por email + token
```

### Enums
```sql
user_role: owner | admin | kitchen_staff | waiter
order_status: nuevo | preparando | listo | entregado | cancelado
item_status: active | inactive | out_of_stock
table_status: active | inactive
subscription_tier: free_trial | basic | pro | enterprise
currency_code: USD | DOP
```

### Funciones SQL
- `get_next_order_number(restaurant_id)` → Retorna `ORD-001` atomico por dia
- `update_updated_at()` → Trigger para auto-actualizar timestamps

### RLS (Row Level Security)
- Owners ven/editan solo SU restaurante
- Members ven el restaurante al que pertenecen
- Publico solo lee restaurantes activos, categorias activas, items activos
- Clientes anonimos pueden crear sesiones y ordenes
- Staff gestiona ordenes de su restaurante

### Realtime
- Habilitado en tablas: `orders`, `order_items`

### Storage Buckets
- `restaurant-assets` → logos, covers (`{restaurant_id}/logo.png`)
- `menu-images` → fotos de platos (`{restaurant_id}/{item_id}.jpg`)
- `qr-codes` → QR generados (`{restaurant_id}/table-{number}.png`)

---

## Estructura de Carpetas

```
D:\Desarrollo\la-mesa\
├── .env.local
├── next.config.ts
├── vercel.json                          # Cron jobs
├── supabase/
│   └── migrations/
│       ├── 00001_initial_schema.sql
│       ├── 00002_rls_policies.sql
│       ├── 00003_functions.sql
│       └── 00004_storage_buckets.sql
└── src/
    ├── app/
    │   ├── layout.tsx                   # Root layout + providers
    │   ├── page.tsx                     # Landing page marketing
    │   ├── globals.css
    │   ├── (marketing)/
    │   │   ├── precios/page.tsx
    │   │   └── contacto/page.tsx
    │   ├── (auth)/
    │   │   ├── login/page.tsx
    │   │   ├── registro/page.tsx
    │   │   ├── recuperar/page.tsx
    │   │   └── invitacion/[token]/page.tsx
    │   ├── (dashboard)/admin/[restaurantSlug]/
    │   │   ├── page.tsx                 # Dashboard overview
    │   │   ├── menu/page.tsx            # CRUD menu
    │   │   ├── mesas/page.tsx           # Mesas + QR
    │   │   ├── cocina/page.tsx          # Kitchen kanban
    │   │   ├── pedidos/page.tsx         # Historial
    │   │   ├── reportes/page.tsx        # Analytics
    │   │   ├── equipo/page.tsx          # Staff
    │   │   ├── configuracion/page.tsx   # Settings
    │   │   └── facturacion/page.tsx     # Billing
    │   ├── [slug]/                      # PUBLICO - cliente
    │   │   ├── page.tsx                 # Menu solo lectura
    │   │   ├── mesa/[tableNumber]/page.tsx  # Menu con mesa (QR)
    │   │   └── pedido/[orderId]/page.tsx    # Tracking
    │   └── api/
    │       ├── auth/callback/route.ts
    │       ├── orders/route.ts          # POST crear orden
    │       ├── orders/[orderId]/status/route.ts  # PATCH status
    │       ├── sessions/verify/route.ts # POST geofence
    │       ├── qr/generate/route.ts     # POST generar QR
    │       ├── upload/route.ts          # POST imagenes
    │       ├── webhooks/stripe/route.ts
    │       └── cron/daily-stats/route.ts
    ├── components/
    │   ├── ui/                          # ~16 componentes shadcn
    │   ├── marketing/                   # Navbar, Footer, Hero, Features, Pricing
    │   ├── auth/                        # LoginForm, RegisterForm, RecoverForm
    │   ├── dashboard/                   # Sidebar, Topbar, Shell, StatCard
    │   ├── onboarding/                  # Wizard, Steps (info, menu, mesas, geofence)
    │   ├── menu-admin/                  # CategoryList/Form, ItemCard/Form, ImageUploader
    │   ├── tables/                      # TableGrid, TableCard, QRPreview, QRPrintSheet
    │   ├── kitchen/                     # KitchenBoard, Column, OrderCard, Timer, Sound
    │   ├── customer/                    # GeofenceVerifier, MenuDisplay, Cart, Confirmation
    │   ├── reports/                     # SalesChart, PopularItems, PeakHours, Revenue
    │   ├── team/                        # MemberList, InviteForm, RoleBadge
    │   └── shared/                      # Logo, ThemeProvider, EmptyState, Loading, Error
    ├── lib/
    │   ├── supabase/
    │   │   ├── client.ts                # Browser client
    │   │   ├── server.ts                # Server client (cookies)
    │   │   ├── admin.ts                 # Service role client
    │   │   └── realtime.ts              # Helpers de suscripcion
    │   ├── utils.ts                     # cn()
    │   ├── geofence.ts                  # Haversine (portado del prototipo)
    │   ├── qr.ts                        # Generacion QR
    │   ├── validators.ts                # Schemas Zod
    │   ├── format.ts                    # Formateo precios/fechas
    │   ├── constants.ts
    │   └── payments/
    │       ├── provider.ts              # Interface abstracta
    │       ├── stripe-provider.ts       # Implementacion Stripe
    │       └── azul-provider.ts         # Stub para DR
    ├── hooks/
    │   ├── use-restaurant.ts            # Context del restaurante actual
    │   ├── use-realtime-orders.ts       # Supabase Realtime → ordenes
    │   ├── use-session.ts               # Sesion del cliente
    │   ├── use-geofence.ts              # GPS + verificacion
    │   └── use-sound.ts                 # Notificaciones audio
    ├── actions/
    │   ├── auth.ts                      # signUp, signIn, signOut
    │   ├── restaurant.ts                # CRUD restaurante
    │   ├── menu.ts                      # CRUD categorias + items
    │   ├── tables.ts                    # CRUD mesas
    │   ├── orders.ts                    # Crear/actualizar ordenes
    │   ├── team.ts                      # Invitar/gestionar staff
    │   ├── stats.ts                     # Consultas de reportes
    │   └── upload.ts                    # Subir imagenes
    ├── types/
    │   ├── database.ts                  # Auto-generado por Supabase
    │   └── index.ts                     # Type aliases
    └── middleware.ts                     # Auth + routing multi-tenant
```

**Total: ~75 componentes, 8 server actions files, 8 API routes, 6 hooks, 11 tablas DB**

---

## Fases de Implementacion

### FASE 1: Setup del Proyecto + Base de Datos (2-3 dias)
**Archivos clave:**
- `package.json`, `next.config.ts`, `tsconfig.json`, `.env.local`
- `supabase/migrations/00001_initial_schema.sql` — Schema completo (11 tablas + enums + funciones + triggers)
- `supabase/migrations/00002_rls_policies.sql` — Todas las RLS policies
- `src/lib/supabase/client.ts`, `server.ts`, `admin.ts` — Clientes Supabase
- `src/lib/utils.ts` — cn() helper
- `src/types/database.ts` — Types auto-generados
- Configurar Supabase project (dashboard), habilitar Realtime en `orders`
- Crear storage buckets

### FASE 2: Autenticacion + Multi-tenant (3-4 dias)
**Archivos clave:**
- `src/middleware.ts` — Protege rutas `/admin/*`, redirige no-autenticados, valida pertenencia al restaurante
- `src/app/(auth)/login/page.tsx`, `registro/page.tsx`, `recuperar/page.tsx`
- `src/components/auth/LoginForm.tsx`, `RegisterForm.tsx`, `RecoverForm.tsx`
- `src/actions/auth.ts` — signUp (crea user + restaurant + member), signIn, signOut
- `src/app/api/auth/callback/route.ts` — Supabase auth redirect
- `src/hooks/use-restaurant.ts` — Context provider del restaurante actual
- `src/lib/validators.ts` — Schemas Zod para todos los forms

**Decision de routing:** Dashboard usa `/admin/[restaurantSlug]/...` para evitar conflicto con rutas publicas `/[slug]/...`

### FASE 3: Panel Admin (5-7 dias)
**Archivos clave:**
- `src/app/(dashboard)/admin/[restaurantSlug]/layout.tsx` — Shell con sidebar
- `src/components/dashboard/DashboardSidebar.tsx`, `DashboardTopbar.tsx`
- **Onboarding:** `OnboardingWizard.tsx` + 4 steps (info, menu, mesas, geofence)
- **Menu CRUD:** `CategoryList.tsx`, `CategoryForm.tsx`, `MenuItemCard.tsx`, `MenuItemForm.tsx`, `ImageUploader.tsx`
- **Mesas:** `TableGrid.tsx`, `TableCard.tsx`, `TableForm.tsx`
- **Settings:** pagina de configuracion (general, tema, ubicacion, horarios)
- **Equipo:** `MemberList.tsx`, `InviteMemberForm.tsx`
- `src/actions/menu.ts` — createCategory, updateCategory, deleteCategory, createItem, updateItem, deleteItem, toggleItemStatus
- `src/actions/tables.ts` — createTable, bulkCreateTables, toggleTableStatus
- `src/actions/restaurant.ts` — updateRestaurant, uploadLogo, updateGeofence
- `src/actions/team.ts` — inviteMember, removeMember, updateRole

### FASE 4: Menu del Cliente (Publico) (4-5 dias)
**Archivos clave:**
- `src/app/[slug]/mesa/[tableNumber]/page.tsx` — Pagina principal (SSR: fetch restaurante + menu + mesa)
- `src/components/customer/GeofenceVerifier.tsx` — Portado del prototipo, ahora con validacion server-side
- `src/components/customer/MenuDisplay.tsx`, `MenuCategoryNav.tsx`, `MenuItemCard.tsx`
- `src/components/customer/CartFloatingBar.tsx`, `CartDrawer.tsx`, `CartItemRow.tsx`
- `src/components/customer/OrderConfirmation.tsx`, `SessionTimer.tsx`
- `src/lib/geofence.ts` — Haversine formula (portada del prototipo)
- `src/hooks/use-geofence.ts`, `use-session.ts`
- `src/app/api/sessions/verify/route.ts` — Verificacion geofence server-side + crear sesion
- `src/app/api/orders/route.ts` — Crear orden (valida sesion, genera numero, inserta en DB, Realtime lo propaga)

**Decisiones:**
- Cart vive en state de React + localStorage backup (no en DB)
- Geofence se verifica doble: client-side (UX rapida) + server-side (seguridad)
- Menu se carga por SSR para performance, interacciones son client-side

### FASE 5: Dashboard de Cocina (3-4 dias)
**Archivos clave:**
- `src/app/(dashboard)/admin/[restaurantSlug]/cocina/page.tsx` — Fullscreen, dark theme, sin sidebar
- `src/components/kitchen/KitchenBoard.tsx` — Suscribe a Supabase Realtime en tabla `orders`
- `src/components/kitchen/KitchenColumn.tsx`, `OrderCard.tsx`, `OrderTimer.tsx`
- `src/components/kitchen/KitchenHeader.tsx` — Stats + reloj
- `src/components/kitchen/SoundNotification.tsx` — WebAudio two-tone (portado del prototipo)
- `src/hooks/use-realtime-orders.ts` — Hook que maneja INSERT (nuevo pedido), UPDATE (cambio status)
- `src/app/api/orders/[orderId]/status/route.ts` — PATCH para mover ordenes entre columnas

**Flujo Realtime:**
```
Cliente envia orden → INSERT en tabla orders → Supabase Realtime detecta
→ use-realtime-orders recibe evento → KitchenBoard agrega tarjeta + sonido
→ Staff click "Preparar" → PATCH API → UPDATE en DB → Realtime propaga
→ Tarjeta se mueve de columna automaticamente
```

### FASE 6: Sistema QR (1-2 dias)
**Archivos clave:**
- `src/lib/qr.ts` — Genera QR como PNG buffer, sube a Supabase Storage
- `src/app/api/qr/generate/route.ts` — Endpoint de generacion
- `src/components/tables/QRCodePreview.tsx` — Preview + download
- `src/components/tables/QRPrintSheet.tsx` — 6 QRs por pagina A4, CSS `@media print`

**URL del QR:** `https://lamesa.app/{restaurant-slug}/mesa/{table-number}`
**Auto-generacion:** Al crear mesas desde admin, QR se genera automaticamente

### FASE 7: Reportes y Analytics (3-4 dias)
**Archivos clave:**
- `src/app/(dashboard)/admin/[restaurantSlug]/reportes/page.tsx`
- `src/components/reports/SalesChart.tsx`, `PopularItemsChart.tsx`, `PeakHoursChart.tsx`, `RevenueCard.tsx`, `DateRangePicker.tsx`
- `src/actions/stats.ts` — getDailySales, getPopularItems, getPeakHours, getAverageTicket
- `src/app/api/cron/daily-stats/route.ts` — Vercel Cron para pre-computar stats diarios
- `vercel.json` — Configuracion cron `"0 5 * * *"`

### FASE 8: Integracion de Pagos (5-7 dias, futuro)
**Archivos clave:**
- `src/lib/payments/provider.ts` — Interface abstracta PaymentProvider
- `src/lib/payments/stripe-provider.ts` — Stripe Connect (USA)
- `src/lib/payments/azul-provider.ts` — Stub Azul/Cardnet (DR)
- `src/lib/stripe.ts` — Cliente Stripe
- `src/app/api/webhooks/stripe/route.ts` — Webhook handler
- `src/app/(dashboard)/admin/[restaurantSlug]/facturacion/page.tsx`

**Modelo:** Stripe Connect (plataforma retiene comision, restaurante recibe el resto)
**DR:** Empezar sin pagos online (cobro en mesa), agregar Azul cuando se tenga acceso API

---

## Rutas Completas

### Publicas (Marketing)
| Ruta | Proposito |
|------|-----------|
| `/` | Landing page |
| `/precios` | Pagina de precios |
| `/contacto` | Contacto |

### Auth
| Ruta | Proposito |
|------|-----------|
| `/login` | Inicio de sesion |
| `/registro` | Registro de restaurante |
| `/recuperar` | Reset de password |
| `/invitacion/[token]` | Aceptar invitacion de staff |

### Dashboard (protegido, prefijo `/admin`)
| Ruta | Proposito |
|------|-----------|
| `/admin/[slug]` | Overview del restaurante |
| `/admin/[slug]/menu` | Gestionar menu |
| `/admin/[slug]/mesas` | Gestionar mesas + QR |
| `/admin/[slug]/cocina` | Kanban cocina (fullscreen) |
| `/admin/[slug]/pedidos` | Historial de ordenes |
| `/admin/[slug]/reportes` | Analytics |
| `/admin/[slug]/equipo` | Staff |
| `/admin/[slug]/configuracion` | Settings |
| `/admin/[slug]/facturacion` | Billing |

### Publicas (Cliente)
| Ruta | Proposito |
|------|-----------|
| `/[slug]` | Menu del restaurante (solo ver) |
| `/[slug]/mesa/[num]` | Menu con mesa (desde QR) |
| `/[slug]/pedido/[id]` | Tracking de orden |

### API
| Ruta | Metodo | Proposito |
|------|--------|-----------|
| `/api/auth/callback` | GET | Supabase auth redirect |
| `/api/orders` | POST | Crear orden |
| `/api/orders/[id]/status` | PATCH | Cambiar status |
| `/api/sessions/verify` | POST | Verificar geofence |
| `/api/qr/generate` | POST | Generar QR |
| `/api/upload` | POST | Subir imagen |
| `/api/webhooks/stripe` | POST | Stripe events |
| `/api/cron/daily-stats` | GET | Cron diario |

---

## Timeline

| Fase | Duracion | Acumulado | Entregable |
|------|----------|-----------|------------|
| 1. Setup + DB | 2-3 dias | Dia 3 | Proyecto + base de datos lista |
| 2. Auth + Multi-tenant | 3-4 dias | Dia 7 | Login/registro + rutas protegidas |
| 3. Admin Panel | 5-7 dias | Dia 14 | CRUD menu, mesas, config |
| 4. Menu Cliente | 4-5 dias | Dia 19 | Clientes pueden ordenar |
| 5. Kitchen Dashboard | 3-4 dias | Dia 23 | Cocina recibe en tiempo real |
| 6. QR System | 1-2 dias | Dia 25 | QR generados e imprimibles |
| 7. Reportes | 3-4 dias | Dia 29 | Analytics |
| 8. Pagos | 5-7 dias | Dia 36 | Stripe + billing |

**MVP (Fases 1-6): ~25 dias** → Producto funcional listo para piloto
**Completo (Fases 1-8): ~36 dias** → Producto completo con pagos

---

## Verificacion / Testing

### Para cada fase, verificar:
1. **Fase 1:** `npx supabase db push` ejecuta sin errores, types se generan correctamente
2. **Fase 2:** Registro crea usuario + restaurante + member, login redirige al dashboard, rutas protegidas bloquean no-autenticados
3. **Fase 3:** Crear categoria → aparece en lista, crear item con imagen → aparece en grid, crear mesas → QR se genera, invitar miembro → email llega
4. **Fase 4:** Abrir `/slug/mesa/5` → geofence verifica → menu carga desde DB → agregar items → enviar orden → confirmacion aparece → orden existe en DB
5. **Fase 5:** Orden enviada en Fase 4 → aparece en cocina automaticamente con sonido → click "Preparar" → se mueve → click "Listo" → se mueve
6. **Fase 6:** Descargar QR → escanearlo con telefono → abre la URL correcta del restaurante + mesa
7. **Fase 7:** Con ordenes de prueba → reportes muestran datos correctos, graficas renderizan
8. **Fase 8:** Stripe checkout funciona, webhook actualiza status, suscripcion se registra

### E2E Smoke Test
```
Registro restaurante → Onboarding wizard → Crear menu → Crear mesas
→ Generar QR → Abrir QR en telefono → Verificar geofence → Ordenar
→ Ver orden en cocina → Mover a preparando → Mover a listo → Entregar
→ Ver en reportes
```

### Herramientas
- **Unit tests:** Vitest (geofence.ts, format.ts, validators.ts)
- **E2E:** Playwright (flujos completos)
- **Types:** `supabase gen types typescript` + TypeScript strict mode
