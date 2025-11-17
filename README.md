# Sistema de Rifas Inteligente

Aplicación web completa para gestión de rifas con panel de administración, sistema de compras, generación de PDFs e integración WhatsApp.

## 🚀 Stack Tecnológico

- **Framework**: Next.js 14+ (App Router) con TypeScript
- **Base de Datos**: Supabase (PostgreSQL)
- **Autenticación**: Supabase Auth
- **Storage**: Supabase Storage / Firebase Storage
- **UI**: Tailwind CSS + Shadcn/ui
- **Gráficas**: Recharts
- **PDFs**: react-pdf / jsPDF
- **Estado**: Zustand + React Query
- **Validación**: Zod

## 📋 Características

### Sistema de Rifas
- ✅ Gestión completa de rifas con imágenes, precios y fechas
- ✅ Control de visibilidad (rifas ocultas solo para administradores)
- ✅ Sistema de números (100, 1000, 10000 números por rifa)
- ✅ Progreso en tiempo real con barras y porcentajes
- ✅ Carruseles automáticos para imágenes
- ✅ Badges informativos (Nueva, Casi llena, Finaliza pronto)

### Sistema de Compras
- ✅ Compra de boletos con validación en tiempo real
- ✅ Múltiples métodos de pago (Pago Móvil, Zelle, Transferencias)
- ✅ Validación automática de disponibilidad
- ✅ Registro seguro de datos del comprador

### Panel de Administración
- ✅ Dashboard con estadísticas en tiempo real
- ✅ Aprobación/rechazo de compras pendientes
- ✅ Edición de datos de compradores
- ✅ Estadísticas avanzadas con gráficas interactivas
- ✅ Historial completo de ventas
- ✅ Búsqueda inteligente
- ✅ Control de visibilidad de rifas

### Recibos Profesionales
- ✅ Generación automática de PDFs
- ✅ Diseño vertical con datos del comprador
- ✅ Segunda página con números asignados
- ✅ Descarga automática tras aprobar compra

### Integración WhatsApp
- ✅ Envío automático de mensajes personalizados
- ✅ Link directo a verificación de números
- ✅ Formato automático de teléfono

## 🛠️ Instalación

1. Instalar dependencias:
```bash
npm install
```

2. Configurar variables de entorno:
```bash
cp .env.example .env.local
```

3. Configurar Supabase:
   - Crear proyecto en [Supabase](https://supabase.com)
   - Obtener URL y anon key
   - Configurar en `.env.local`

4. Ejecutar en desarrollo:
```bash
npm run dev
```

## 📁 Estructura del Proyecto

```
├── app/                    # Next.js App Router
│   ├── (auth)/            # Rutas de autenticación
│   ├── (dashboard)/       # Panel de administración
│   ├── api/               # API routes
│   └── layout.tsx         # Layout principal
├── components/             # Componentes React
│   ├── ui/                # Componentes UI base
│   ├── rifas/             # Componentes de rifas
│   ├── compras/           # Componentes de compras
│   └── admin/             # Componentes de admin
├── lib/                    # Utilidades y configuraciones
│   ├── supabase/          # Cliente Supabase
│   ├── firebase/          # Configuración Firebase
│   └── utils/             # Funciones utilitarias
├── types/                  # Tipos TypeScript
└── public/                 # Archivos estáticos
```

## 🔐 Variables de Entorno

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_storage_bucket

WHATSAPP_API_URL=your_whatsapp_api_url
WHATSAPP_API_TOKEN=your_whatsapp_token
```

## 📝 Licencia

MIT

