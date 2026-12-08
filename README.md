# NativeScript + Angular — Módulo 3: API Express, persistencia y Redux

Proyecto del módulo 3 del curso **Desarrollo de Aplicaciones Mobile Multiplataforma con NativeScript, Angular y Redux** (Coursera – Universidad Austral).

Continúa el proyecto de los módulos 1 y 2 (template [`template-drawer-navigation-ng`](https://github.com/NativeScript/template-drawer-navigation-ng)). Ahora la búsqueda consume una API en Express expuesta con Ngrok, el usuario se guarda con `ApplicationSettings` y los favoritos / "Leer ahora" se manejan con Redux (NgRx).

## Cómo correrlo

1. API:
   ```bash
   cd server
   npm install
   npm start          # http://localhost:3000/api/noticias?q=ui
   ngrok http 3000    # copia la URL https que te da ngrok
   ```
2. Pega esa URL en `src/app/config.ts` (`apiUrl`).
3. App:
   ```bash
   npm install
   ns run android   # o: ns run ios
   ```

## Dónde está cada punto de la consigna

| # | Requisito | Archivo(s) |
|---|-----------|-----------|
| 1 | App Express con webservice GET y filtro por querystring | `server/app.js` → `GET /api/noticias?q=texto` (también `?categoria=`) |
| 2 | Listado con formulario de búsqueda (caja de texto + botón) que filtra | `src/app/search/search.component.html` (TextField + botón **Buscar**) y `search.component.ts` |
| 3 | Variable de configuración con la URL de Ngrok | `src/app/config.ts` (`apiUrl`), usada por el service; se muestra en Configuración |
| 4 | Service de Angular que hace la solicitud http | `src/app/domain/noticias-api.service.ts` (`HttpClient.get` con `HttpParams`), registrado global en `app.module.ts` |
| 5 | Settings que lee el nombre de usuario de forma persistente | `src/app/settings/settings.component.ts` + `src/app/domain/usuario.service.ts` (`ApplicationSettings.getString`) |
| 6 | Pantalla para editar el nombre y persistirlo | `src/app/settings/editar-usuario/` (`ApplicationSettings.setString`), ruta `/settings/editar` |
| 7 | Ícono de favorito en el listado de búsqueda | Botón ★ en cada ítem de `search.component.html` → despacha `agregarFavorito` |
| 8 | Favoritos listados en la sección Favoritos | `src/app/favoritos/` (módulo, ruteo y componente; ítem en el side drawer) |
| 9 | Botón "Leer ahora" que despacha un action a Redux | `favoritos.component.ts` → `store.dispatch(leerAhora({ noticia }))` |
| 10 | En la pantalla principal, listado reactivo con `select` del Store | `src/app/home/home.component.ts` → `store.select(selectLeerAhora)` + `async` en `home.component.html` |

Redux: `src/app/redux/` (actions, reducer y selectors) y `StoreModule.forRoot` en `src/app/app.module.ts`.
