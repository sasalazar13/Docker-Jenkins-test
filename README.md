# 🐳 Docker Demo — Tablero de Mensajes + Jenkins

Proyecto con tres contenedores Docker:
- **`api`** — API REST con Node.js + Express (puerto 3001, solo interno)
- **`frontend`** — nginx sirviendo una página HTML (puerto 8080)
- **`jenkins`** — servidor CI/CD para correr pruebas automáticas (puerto 8090)

---

## 📁 Estructura del Proyecto

```
docker-project/
├── docker-compose.yml
├── Jenkinsfile
├── api/
│   ├── index.js
│   ├── package.json
│   ├── Dockerfile
│   └── test/
│       └── api.test.js
└── frontend/
    ├── index.html
    ├── nginx.conf
    └── Dockerfile
```

---

## 🚀 Cómo ejecutar el proyecto

```bash
docker compose up --build
```

| Servicio  | URL                    |
|-----------|------------------------|
| App web   | http://localhost:8080  |
| Jenkins   | http://localhost:8090  |

---

## 🧪 Correr pruebas localmente (sin Jenkins)

```bash
cd api
npm install
npm test
```

---

## ☁️ Subir a GitHub

```bash
git add .
git commit -m "agrega jenkins y pruebas automáticas"
git push
```
