# Nutrify Frontend

React + Vite frontend for the existing Nutrify Express/MongoDB backend.

## Run
1. `npm install`
2. Copy `.env.example` to `.env` (default API URL: `http://localhost:3000`).
3. `npm run dev`
4. `npm run build` for production build verification.

## Included
- React Router pages: Home, Login, Register, Foods, My Track, Admin Dashboard.
- Axios client with Bearer token and 401 logout/redirect.
- JWT payload stored as `nutrify_user`; token stored as `nutrify_token`.
- Homepage food-image carousel, desktop-first responsive layout.
- Warm alabaster, white cards, charcoal text, restrained emerald green.
- Readable navigation and headings, compact spacing, no alert/toast popups.
- Inline form/action status messages and right-side slide-in detail panels.
- Custom CSS files; no Tailwind.

## Backend compatibility notes from your shared source
1. Your login controller returns `Token` (capital T), so the frontend accepts `Token` and `token`.
2. Your food route is `POST /api/foods/addNewFood` (capital N/F); the frontend uses that exact path.
3. Your track date route is `/mytrack/:id/:date`; frontend sends user ID first and date second. The controller parses `new Date(req.params.date)`, so frontend sends the ISO date in this route. For track creation, it sends `D/M/YYYY`.
4. Your register schema requires `role`, so frontend registration supplies `role: "user"`.
5. In the provided user controller, you import `usermodel` but call `userModel`; make the identifier consistent or registration/login will fail.
6. Your shared user routes do not currently include `GET /api/users/users`. Admin users table and user count require that endpoint and a matching controller. Until it exists, the dashboard displays an inline backend error.
7. Your food schema categories are restricted to `Fruits`, `Indian Dishes`, and `Grains`; admin form follows those values.
8. Ensure Express CORS allows the Vite origin (normally `http://localhost:5173`) and auth middleware accepts `Authorization: Bearer <token>`.

The frontend does not modify your backend. Track count analytics are shown as unavailable because the supplied routes do not provide an all-tracks endpoint.
