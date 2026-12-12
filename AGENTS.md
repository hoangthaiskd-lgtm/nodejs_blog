# Repository Guidelines

## Project Structure

- `src/index.js` configures Express 5, serves static files, registers Handlebars, and defines the routes for `/`, `/news`, and `/search`.
- `src/resources/views/` holds page templates. Use `layouts/main.hbs` for the shared page structure and `partials/` for reusable elements such as the header and footer.
- `src/resources/scss/` contains `app.scss` and shared variables in `_variables.scss`. Put images in `src/public/img/`. Express serves this directory at `/img/`.

## Local Development

Run commands from the repository root.

- `npm ci` installs the dependencies pinned in `package-lock.json`.
- `npm start` starts the server at `http://localhost:3000` with the Node inspector enabled. Nodemon restarts it when JavaScript or JSON files change.
- `npm run watch` compiles Sass and watches for changes. Run it in a second terminal. Edit the SCSS sources and leave generated files in the Git-ignored `src/public/css/` directory.
- `npx sass src/resources/scss:src/public/css` compiles styles once.

## Coding Style and Naming

Use CommonJS `require()`, two-space indentation, double quotes, and semicolons in JavaScript. Use four spaces in Handlebars templates. Match lowercase page filenames to render calls, such as `search.hbs` and `res.render("search")`. Prefix Sass partials with an underscore. No formatter or linter is configured.

## Testing

The repository has no automated test suite or coverage threshold. `npm test` is a placeholder that exits with an error.

Before submitting changes, load all three routes and check the shared layout and styles. On `/search`, submit `hello world`. Verify that the browser opens `/news` with a `q` query parameter and the server logs `hello world`.

## Commits and Pull Requests

Follow the short, sentence-case subjects in Git history, such as `Form default behavior`. Keep each commit focused on one change.

In the pull request, describe the behavior change, list the routes you checked, and link any related issue. Include screenshots for visible layout or styling changes.