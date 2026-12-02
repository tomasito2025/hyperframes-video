# HyperFrames Project

Carpeta de trabajo para composiciones y renderizado de videos con HyperFrames.

## Estructura

```
hyperframes-project/
├── compositions/     ← Subí aquí tus archivos HTML/CSS/JS
├── assets/           ← Imágenes, fuentes y otros recursos
├── renders/          ← Los MP4 renderizados se guardan aquí
└── package.json
```

## Comandos

```bash
# Ver preview en el browser (con live reload)
npm run preview

# Renderizar un archivo específico
npx hyperframes render compositions/mi-video.html --output renders/mi-video.mp4

# Renderizar todos
npm run render:all

# Verificar errores en la composición
npm run check
```

## Requisitos
- Node.js v22+
- FFmpeg instalado y en el PATH
