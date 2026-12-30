# ✈️ Travelcito

Asistente de viaje para organizar lo que necesitás llevar. Permite crear múltiples listas de equipaje según el tipo de viaje, con categorías predefinidas y seguimiento de ítems.

## Propósito

Simplificar la preparación del equipaje con listas reutilizables y categorizadas, disponibles offline y persistidas entre sesiones.

## Tecnologías

- **React 19** — UI con hooks y Context API
- **TypeScript 5.6** — tipado estricto, sin `any`
- **Vite 6** — build tool y dev server
- **Tailwind CSS v4** — estilos utility-first con dark mode
- **React Router DOM v7** — navegación entre pantallas
- **lucide-react** — íconos

## Funcionalidades

- Selección de tipo de viaje: Mochilero o Con Valija
- Hasta 5 listas por tipo, con nombre personalizado
- Categorías predefinidas (ropa, documentos, higiene, etc.)
- Agregar y eliminar ítems por categoría
- Marcar ítems como empacados con barra de progreso
- Dark mode automático (detecta preferencia del sistema)
- Persistencia en `localStorage`

## Correr el proyecto

```bash
# Instalar dependencias
npm install

# Dev server
npm run dev

# Build de producción
npm run build
```

Requiere Node.js 18+.
