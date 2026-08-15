# Backend CORS setup

1. Replace `src/main/java/com/bytebattalion/hackathon/config/CorsConfig.java` with the file here.
2. Add to `src/main/resources/application.properties`:

```
app.cors.allowed-origins=http://localhost:5173,http://localhost:3000
```

3. `SecurityConfig` already wires the `CorsConfigurationSource` bean and disables CSRF, so nothing
   else changes. Preflight `OPTIONS` requests are permitted by Spring Security's CORS filter, which
   runs before the JWT filter.
4. For production, add your deployed frontend origin to the same property (comma separated).

If you cannot change the backend right now, set `VITE_USE_PROXY=true` in the frontend `.env`:
the Vite dev server then proxies `/api` to `http://localhost:8080`, so the browser never makes a
cross-origin request.
