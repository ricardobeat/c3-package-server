# c3-package-server

A [bunny.net Edge Script](https://bunny.net/edge-scripting/) serving C3 libraries directly from GitHub via the `c3c fetch` / `c3c project fetch` protocol (c3c 0.8.6). The registry URL encodes the source repository:

```json
"dependencies": [
    "https://c3.ricar.do/github.com:ricardobeat/drie@main",
    "https://c3.ricar.do/github.com/floooh/sokol-c3:floooh/sokol@main"
]
```

| Form | Library |
|---|---|
| `/github.com:<owner>/<repo>` | the repository `<owner>/<repo>`, which is the library `<repo>` (`manifest.json` at its root) |
| `/github.com/<owner>/<repo>:<owner>/<name>` | the library `<name>` in the repository: at its root, or else in its folder `<name>.c3l/` |
| `/github.com/<owner>/<repo>/<folder>:<owner>/<name>` | the library in that folder |

Or set the registry once with `fetch-url` (`/github.com` is optional) and put the repository in
the dependency name:

```json
"fetch-url": "https://c3.ricar.do",
"dependencies": [
    "ricardobeat/drie@main",
    "floooh/sokol-c3/sokol@main"
]
```

| Dependency | Library |
|---|---|
| `<owner>/<repo>` | the repository, as `/github.com:<owner>/<repo>` |
| `<owner>/<repo>/<name>` | the library `<name>` in the repository, as `/github.com/<owner>/<repo>:<owner>/<name>` |
| `<owner>/<repo>/<folder>/<name>` | the library in that folder |

Running `c3c project fetch ricardobeat/drie floooh/sokol-c3/sokol` will unpack them into `lib/`.

> → With fetch-url set, you can fetch by bare name (`c3c project fetch drie sokol`) or by full name
(`floooh/sokol-c3/sokol`), but `floooh/sokol` will not match.

- **Versions**: repository tags, branches, and recent commits on the default branch. Latest is the highest tag, or the default branch if untagged.
- **Packages**: deterministic `.c3l` zips of the library folder at a commit (dotfiles, symlinks, and `export-ignore` files excluded), so SHA-256 pinning works (`".../<repo>@v0.3:<sha256>"`).
- **Home page**: lists fetched packages and fetch counts.

## Routes

| Route | |
|---|---|
| `GET …/info/<owner>/<name>` | the library and its versions; each version's `url` is the `.c3l` of the commit it names. c3c asks for this once per fetch, so it is counted and not cached by the CDN |
| `GET …/c3l/<sha>.c3l` | the package; immutable, cached by the CDN for a year |
| `GET …/download/<owner>/<name>@<version>` | redirects to the package of that version |
| `GET /` | the package list (HTML) |
| `GET /index.json` | an empty list, for `c3c fetch-list` |

## Code

- `src/registry.js`: the registry, with a `handle(request, env)` that runs under Node too.
- `src/main.js`: the Edge Script entry. It connects to the database and serves `handle`.
- `test/`: `npm test` for the unit tests. `npm run serve` serves the registry on
  `http://localhost:7373` (with no database, so nothing is counted), to try with c3c:
  `"http://localhost:7373/github.com:<owner>/<repo>"`.

## Deploy

You need the bunny CLI (`bunny login`) and Node.

The first time, create the database and the script, and give the script its environment:

```sh
bunny db create --name c3-registry --primary DE --link --token --save-env   # writes .env
bunny scripts create c3-registry --type standalone --link                   # and a pull zone
bunny scripts env set BUNNY_DATABASE_URL "<BUNNY_DATABASE_URL from .env>"
bunny scripts env set BUNNY_DATABASE_AUTH_TOKEN "<BUNNY_DATABASE_AUTH_TOKEN from .env>" --secret
bunny scripts env set GITHUB_TOKEN "<a GitHub token>" --secret
bunny scripts show                                                          # its id
```


To deploy from GitHub CI, add the script's id to the GitHub repository as the `SCRIPT_ID` secret
(`gh secret set SCRIPT_ID`), and push. To deploy from a laptop instead:
`npm run build && bunny scripts deploy dist/index.js`.

The table is created when the script starts (`SCHEMA` in `registry.js`).

**GITHUB_TOKEN:** Unauthenticated GitHub API limits are 60 req/hr per shared edge IP. A fine-grained token with no permissions raises this for public repos (separate from the Actions `GITHUB_TOKEN`).

**Domain:** `bunny scripts domains add [domain]` prints the pull zone hostname. Add a CNAME to `<pull zone>.b-cdn.net.`
to your DNS config. Once `dig +short CNAME [domain]` shows it, run `bunny scripts domains ssl [domain]`.

**Rollback:** `bunny scripts deployments list` lists the releases, and
`bunny scripts deployments publish <release-id>` publishes an earlier one.

**Stats:** `bunny db shell -e "SELECT * FROM packages ORDER BY fetches DESC"`.

## Cost

Within bunny's $1/month minimum at small scale. Packages are cached by the CDN after first download (~$0.01/GB in EU/NA); each fetch is one script request (~$0.20/M) and batched DB writes.
