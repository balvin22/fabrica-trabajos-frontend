# 💸 Fábrica de Trabajos — Frontend

Cliente web en **Angular 18** para gestionar transacciones de ingreso y egreso. Consume la API con autenticación JWT.

> Backend: [fabrica-trabajos-backend](https://github.com/balvin22/fabrica-trabajos-backend) (Laravel)

## ✨ Funcionalidades

- **Login** con JWT; el token se guarda en `localStorage`.
- **Interceptores HTTP** que agregan la URL base de la API y el token `Authorization` a cada petición.
- **Gestión de transacciones:** listar, crear, editar y eliminar.
- Tipos de transacción (ingreso / egreso) cargados desde la API.
- Componentes standalone y **carga diferida de rutas** (`loadComponent`).

## 🛠️ Stack

Angular 18 · TypeScript · RxJS · componentes standalone · HttpClient con interceptores

## 🗂️ Estructura

```
src/app/
├── pages/
│   ├── login/            # inicio de sesión
│   └── transacciones/    # CRUD de transacciones
└── shared/
    ├── services/         # auth, token, transacción, tipo de transacción
    ├── interceptors/     # api.interceptor (URL base), token.interceptor (JWT)
    ├── models/           # modelos de dominio
    └── dto/              # objetos de entrada para crear, actualizar y hacer login
```

## 🚀 Cómo ejecutarlo

Necesitas el [backend](https://github.com/balvin22/fabrica-trabajos-backend) corriendo en `http://127.0.0.1:8000`.

```bash
git clone https://github.com/balvin22/fabrica-trabajos-frontend.git
cd fabrica-trabajos-frontend
npm install
npx ng serve
```

Abre `http://localhost:4200`. La URL de la API se configura en `src/environments/environment.ts`.

## 👤 Autor

**Sebastián Balvín** · [GitHub](https://github.com/balvin22)
