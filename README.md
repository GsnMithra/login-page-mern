<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="Login: Login and registration on the MERN stack, with JWT." src=".github/readme/hero-light.svg">
</picture>

User registration and login on the MERN stack, with JWT authentication.

## Stack

- **Server:** Express, MongoDB through Mongoose, Passport with `passport-jwt`, `bcryptjs` for password hashing, and `validator` for input checks.
  - `routing/api/users.js`: register and login routes.
  - `schemas/User.js`: the user model.
  - `validation/`: register and login validation.
  - `configuration/`: database and Passport settings.
- **Client:** React with Material UI, React Router and `jwt-decode`, in `client/`.

## Run

```bash
npm install
npm run client-install
npm run dev            # server (nodemon) and client together
```

Set your MongoDB connection string and JWT secret in `configuration/mongoURI.js` first.
