# Doro

A Pomodoro study app for students: plan your tasks, run a focus timer and see a motivational quote.

Built with Vue 3, Pinia, Tailwind CSS, PHP and MariaDB.

## What it does

- Register and log in
- Add, edit, complete and delete tasks
- Set your own focus and break times
- Manage the quotes, as an admin

## What I built

I built Doro on my own from a starter project by my professor, which gave me the Docker setup, basic login and frontend configuration. The features above are my work, in both the Vue frontend and the PHP API.

[How I used AI](AIDisclosure.md)

## Run it yourself

You need Docker and Node.js 22.12 or newer.

1. Start the backend:

   ```sh
   cd backend
   docker compose up
   ```

2. Open http://localhost:8080 and log in with `developer` / `secret123`. Choose `developmentdb`, then import `backend/developmentdb.sql`.

3. In a second terminal, start the frontend:

   ```sh
   cd frontend
   npm install
   npm run dev
   ```

4. Open the address it shows and log in with a test account. The password is `password123` for both.
   - User: `amyra@example.com`
   - Admin: `mia.admin@example.com`
