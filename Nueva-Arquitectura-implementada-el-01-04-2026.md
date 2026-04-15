## 🏗️ Estructura del Proyecto (Arquitectura)

Se utiliza una arquitectura basada en **Features** y el **App Router** de Next.js para mantener una separación clara entre la lógica de negocio, los componentes de UI y las rutas.

```text
app/
├── admin/               # Rutas de administración
├── api/                 # API Routes (Backend handling)
│   ├── auth/
│   ├── cobros/
│   └── ...
├── (routes)/            # Rutas de la aplicación (home, perfil, etc.)
└── layout.tsx           # Root layout y Providers

components/              # Componentes compartidos y reutilizables
├── ui/                  # Componentes base (Botones, inputs, etc.)
├── admin/               # Componentes exclusivos de admin
└── search/              # Componentes específicos de búsqueda

features/                # Lógica pesada y módulos de negocio
├── cobros/              # Lógica, hooks y servicios de pagos
├── filter_search_page/  # Lógica de filtrado complejo
└── publicacion/         # Gestión de publicaciones

lib/                     # Configuraciones de terceros y utilidades
├── prisma.ts            # Cliente de base de datos
└── utils.ts             # Funciones auxiliares

types/                   # Definiciones de TypeScript globales
public/                  # Assets estáticos (imágenes, SVGs)