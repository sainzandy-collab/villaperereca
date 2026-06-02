# Villa Perereca — Mantenimiento del Hogar

App web PWA para gestionar el mantenimiento de la villa: trabajos, proveedores, presupuestos, gastos, agenda y más.

## 🏡 Funcionalidades

- **Dashboard** — Vista general con estadísticas y últimos trabajos
- **Trabajos** — Registro de trabajos con fotos, estado y prioridad
- **Historial** — Filtrado por categoría, estado y mes
- **Agenda** — Mantenimientos programados con frecuencia
- **Proveedores** — Directorio con calificación por estrellas
- **Presupuestos** — Múltiples presupuestos por trabajo, marca ganador
- **Gastos** — Gráfico por categoría y período
- **Gastos Extra** — Nafta tracto/bordeadora, tanza, aceite, repuestos
- **Notas** — Notas libres con código de colores
- **Categorías** — Categorías del sistema + personalizadas
- **Backup** — Export/import JSON completo

## 🚀 Deploy en Vercel

1. Subir este repositorio a GitHub
2. En [vercel.com](https://vercel.com), conectar con GitHub
3. Importar el repositorio
4. **Sin configuración adicional** — Vercel detecta automáticamente que es un sitio estático
5. Deploy

## 📱 PWA — Agregar a pantalla de inicio (iPhone)

1. Abrir la URL en Safari
2. Tocar el botón de compartir ⬆️
3. "Agregar a pantalla de inicio"
4. El ícono de la villa aparece en el home

## 🛠️ Desarrollo local

```bash
npm install
npm run dev
# → abre http://localhost:3000
```

## 📂 Estructura

```
villa-perereca/
├── index.html          # App completa (HTML + CSS + JS)
├── public/
│   ├── manifest.json   # PWA manifest
│   ├── favicon.ico     # Favicon navegador
│   ├── favicon-32x32.png
│   ├── favicon-16x16.png
│   ├── apple-touch-icon.png  # Ícono iPhone (1024px)
│   ├── icon-192.png    # PWA icon
│   └── icon-512.png    # PWA icon
├── vercel.json         # Config Vercel
├── package.json
├── .gitignore
└── README.md
```

## 💾 Datos

Todos los datos se guardan en `localStorage` del navegador bajo el prefijo `vp_`. Usar la sección **Backup** para exportar/importar datos entre dispositivos.

## 🔑 Storage keys

| Key | Contenido |
|-----|-----------|
| `vp_trabajos` | Lista de trabajos |
| `vp_proveedores` | Directorio de proveedores |
| `vp_eventos` | Agenda de mantenimientos |
| `vp_notas` | Notas libres |
| `vp_gastosextra` | Nafta, tanza, aceite, etc. |
| `vp_cats_custom` | Categorías personalizadas |
| `vp_logo` | Logo (base64) |
