# Magia Interna - Arnés Ritual

Landing page para la campaña de publicidad del producto Arnés Ritual.

## 🚀 Despliegue en Vercel

### Opción 1: Despliegue rápido (Recomendado)

Haz clic en el botón de abajo para desplegar directamente:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=URL_DE_TU_REPO)

### Opción 2: CLI de Vercel

1. Instala la CLI de Vercel:
   ```bash
   npm i -g vercel
   ```

2. Inicia sesión:
   ```bash
   vercel login
   ```

3. Despliega:
   ```bash
   vercel --prod
   ```

### Opción 3: Git Integration

1. Sube tu código a GitHub/GitLab/Bitbucket
2. Conecta tu repositorio en [Vercel Dashboard](https://vercel.com/dashboard)
3. Vercel desplegará automáticamente en cada push

## 🛠️ Desarrollo local

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo
npm run dev
```

La página estará disponible en `http://localhost:3000`

## 📁 Estructura del proyecto

```
landing-arnes/
├── magia-interna-arnes-landing.html  # Landing page principal
├── vercel.json                       # Configuración de Vercel
├── package.json                      # Dependencias y scripts
├── .gitignore                        # Archivos ignorados por git
└── README.md                         # Documentación
```

## 📝 Configuración personalizada

### Dominio personalizado

1. Ve a tu proyecto en [Vercel Dashboard](https://vercel.com/dashboard)
2. Click en "Settings" → "Domains"
3. Agrega tu dominio y sigue las instrucciones de DNS

### Variables de entorno

Si necesitas variables de entorno:

1. Ve a "Settings" → "Environment Variables"
2. Agrega tus variables o usa el CLI:
   ```bash
   vercel env add NOMBRE_VARIABLE
   ```

## 🐛 Solución de problemas

### La página no carga
- Verifica que `vercel.json` esté configurado correctamente
- Asegúrate de que el archivo HTML tenga el nombre correcto

### Cambios no reflejados
- Limpia el caché del navegador (Ctrl+Shift+R)
- Verifica que el despliegue haya sido exitoso en el dashboard

## 📄 Licencia

MIT - Libre para uso personal y comercial.
