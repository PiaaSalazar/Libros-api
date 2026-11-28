# Ejecutar

```bash
cd Libros-api
npm install
npm run dev
```
http://localhost:3000/api/libros


```bash
npm ci && npm run build
PORT=3000 CORS_ORIGIN=http://IP_FRONT pm2 start dist/index.js --name libros-api
```
