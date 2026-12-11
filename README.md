# Campus Navigator – GWCET Nagpur

A responsive campus information portal with a vanilla HTML/CSS/JavaScript
frontend, Express REST API, MongoDB Atlas database, and JWT-based access
controls. The existing website is kept in `frontend/`; Express serves it and
the API from the same origin.

## Features

- Campus overview, global database search, live record totals, and announcements.
- Department and faculty directory with server-side search.
- Google Maps JavaScript API map with roadmap, satellite, terrain and supported
  3D views, plus 2D/3D markers for campus records with coordinates.
- Separate Three.js campus model with OrbitControls, top/isometric camera
  presets, day/night lighting, compass, searchable building blocks, building
  information and a sample floor/room selector.
- Demo Dijkstra routing with an animated route, text directions and an
  accessible-path filter. Its distances are illustrative scene units, not
  surveyed metres.
- Google Places (New) autocomplete and nearby-place search, and Routes API
  directions for supported travel modes. Internal walking paths appear only
  when an administrator enters a verified path from the Main Gate.
- OpenStreetMap remains available as a no-key fallback, with campus location
  details and the existing approximate reference point clearly labeled.
- The Three.js model uses separate `frontend/campus-data.json` data. Its 12
  example building positions, room names, dimensions and paths are explicitly
  placeholders and must not be used as real campus directions.
- The demo seed includes one clearly labeled approximate campus reference
  point from OpenStreetMap; it is not a verified building entrance. Admins can
  add accurate building coordinates after confirming them.
- Emergency contacts appear publicly only after an administrator marks them
  verified and supplies a phone number. Demo contacts remain hidden.
- Contact form stores name, email, subject, message, and creation time.
- Admin tools for departments, faculty, locations, verified contacts,
  announcements, users, and contact messages.
- Public registration creates a `student` account only. Only an existing admin
  can grant staff/admin roles or manage records.

Google Fonts, Font Awesome, Three.js (from esm.sh), map imagery and Places/Routes
are loaded online.
The rest of the site remains usable if those services are unavailable; the map
will explain when the map library or verified location coordinates are missing.

## Project layout

```text
frontend/
  index.html
  style.css
  script.js
  google-maps.js
  campus-3d.js
  campus-data.json
backend/
  config/db.js
  controllers/
  middleware/
  models/
  routes/
  scripts/
  server.js
  .env.example
package.json
tests/
```

## 1. Install Node.js

Install Node.js LTS version 20 or newer. Open a new PowerShell window and check:

```powershell
node --version
npm --version
```

If either command is not recognized, complete the Node.js installer and reopen
PowerShell.

## 2. Create a MongoDB Atlas database

1. Sign in to MongoDB Atlas and create a cluster.
2. Under **Database Access**, create a database user and save its password.
3. Under **Network Access**, allow your current IP for local development.
   Avoid an allow-from-anywhere rule for production.
4. Choose **Connect → Drivers**, copy the Node.js connection string, then replace
   the username, password, cluster and database name. URL-encode special
   characters in the database password.

Mongoose creates collections and indexes when the application first writes
records; no manual collection setup is needed.

## 3. Configure secrets

From the project directory:

```powershell
Copy-Item backend\.env.example backend\.env
```

Open `backend\.env` and set your private `MONGODB_URI`, `ADMIN_NAME`,
`ADMIN_EMAIL`, and `ADMIN_PASSWORD`. The first admin password must be at least
12 characters and no more than 72 UTF-8 bytes.

Generate a private JWT secret in PowerShell:

```powershell
$bytes = New-Object byte[] 48
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
[Convert]::ToBase64String($bytes)
```

Copy the printed value to `JWT_SECRET`. Keep `PORT=3000` and `HOST=127.0.0.1`
for local use. Leave `FRONTEND_ORIGIN` blank for this same-origin application.
If you explicitly configure a different trusted browser origin, list its exact
origin(s); never use `*` for an admin API.

Do not share or commit `backend\.env`. It is ignored by `.gitignore`. MongoDB
credentials and the JWT secret are used only by the backend and never appear in
frontend JavaScript.

### Configure Google Maps (optional)

1. In Google Cloud Console, select a project and enable billing.
2. Enable **Maps JavaScript API**, **Places API (New)** and **Routes API**.
   The Routes JavaScript library uses Routes API; no server-side Routes key is
   needed for this integration.
3. Create a browser API key. Restrict its application type to **Websites** and
   add the exact local referrer `http://127.0.0.1:3000/*` (and/or
   `http://localhost:3000/*` if you use that hostname). Restrict the key to
   only the three APIs above.
4. Put the key in `GOOGLE_MAPS_BROWSER_API_KEY` in `backend\.env`. This is a
   browser key and will be visible to website users; protect it with those
   referrer and API restrictions. Never put a server-side key in this field.
5. Optionally add a Google Cloud map ID as `GOOGLE_MAPS_MAP_ID`, then restart
   the server. Leave it blank to use Google's demo map ID for the 2D view.

Google Maps Platform usage may incur charges under your Cloud billing account.
Set a budget alert and review current Maps Platform pricing and quotas before
sharing the app. If the key is blank or Google Maps cannot load, the page
explains the setup issue and keeps the OpenStreetMap fallback and campus list
available. Use the site over the Express HTTP server; opening `index.html`
directly as a `file://` URL will not work with referrer-restricted keys.

The 3D map uses Google's available imagery and terrain. Photorealistic 3D
building coverage is not guaranteed in Nagpur; this project does not fabricate
or display a custom building model. Google-provided geographic search results
may include nearby places that are not on college grounds.

## 3D campus model: first steps

The map page now has a separate Three.js model alongside the geographic map.
It is a local illustrative scene, not a measured GWCET site plan. The sample
data has 12 example blocks, sample rooms, paths, roads and green patches so the
interaction works before verified campus measurements are available.

- Use the mouse/touch to rotate, pan and zoom. Double-click a building to focus.
- Search full names or aliases such as `CSE` and `Lib`; select a building to see
  its placeholder details and sample floor/room labels.
- Choose `From` and `To` to run a weighted shortest-path search. Enable
  `Accessible paths only` to omit edges not marked accessible in the sample
  graph. Route lengths are in scene units and directions are not real-world
  instructions.
- Edit `frontend\campus-data.json` to adjust the scene without changing the
  renderer. Replace every placeholder with college-confirmed positions,
  dimensions, floor counts, accessible paths, room data, hours and photos
  before using it for navigation.

The browser downloads Three.js and OrbitControls from esm.sh, so the first
render needs internet access. No npm install is needed for Three.js. The server
CSP allows only that module host. A WebGL-capable browser is required.

### Real measurements, GPS and 3D assets

The sample model uses a local x/z coordinate system, not latitude/longitude.
Do not turn on GPS-to-model navigation until a verified campus origin and
coordinate transform have been added to the data. A later phase can add live
GPS, verified custom paths, richer floor plans and real room photos.

To add a `.glb` building later, place the reviewed asset under `frontend/`,
load Three.js `GLTFLoader`, and set the model's scale and position from verified
survey data. Check asset licensing and mobile performance. Do not model or label
real campus buildings from guesses.

Three.js is used here because this first version is a small custom campus scene
with local coordinates and clickable objects. Mapbox GL JS is a better fit when
you have verified geospatial layers and want map-style/terrain interaction;
CesiumJS is more suitable for globe-scale, 3D Tiles or large geospatial
datasets. Neither can provide a reliable building-level site plan without
verified campus coordinates or 3D assets.

## 4. Install dependencies and prepare records

```powershell
npm install
npm run seed:demo
npm run admin:create
```

`npm run seed:demo` adds clearly marked demonstration departments, campus
locations, a fake faculty placeholder, an unverified emergency placeholder,
and a demo announcement. It also adds one approximate campus reference point
from the [public OpenStreetMap listing](https://www.openstreetmap.org/way/475908392)
for Govindrao Wanjari College of Engineering and Technology (21.0213372,
79.1302790). This is not a verified building entrance or room location. No
faculty identity or emergency phone number is invented. Replace demo entries
only with information confirmed by the college.

`npm run admin:create` creates the first admin using the values in `.env`.
Public signup cannot create an admin. The command refuses to overwrite an
existing account.

## 5. Start the website

```powershell
npm start
```

Open <http://127.0.0.1:3000>. Keep the terminal open while using the site;
press `Ctrl+C` to stop it. During development, `npm run dev` restarts the server
when backend files change.

Do not open `frontend\index.html` directly as a file. The site needs Express for
its API requests.

## API reference

All responses are JSON. Admin-protected endpoints need
`Authorization: Bearer <token>`. Record create/update/delete endpoints require
an admin role. Public account registration always creates a student role.

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET | `/api/health` | Public | Server/database status |
| GET | `/api/config/maps` | Public | Restricted browser Maps key and optional map ID |
| GET | `/api/dashboard/stats` | Public | Public overview counts |
| GET | `/api/search?q=library` | Public | Search departments, faculty, places and announcements |
| GET | `/api/departments[?q=...]`, `/api/departments/:id` | Public | List/search/get department |
| POST, PUT, DELETE | `/api/departments`, `/api/departments/:id` | Admin | Manage departments |
| GET | `/api/faculty[?q=...]`, `/api/faculty/:id` | Public | List/search/get faculty |
| POST, PUT, DELETE | `/api/faculty`, `/api/faculty/:id` | Admin | Manage faculty |
| GET | `/api/locations[?q=...]`, `/api/locations/:id` | Public | List/search/get location |
| POST, PUT, DELETE | `/api/locations`, `/api/locations/:id` | Admin | Manage locations |
| GET | `/api/announcements`, `/api/announcements/:id` | Public | Published announcements |
| GET | `/api/announcements/admin/all`, `/api/announcements/admin/all/:id` | Admin | View/edit unpublished announcements |
| POST, PUT, DELETE | `/api/announcements`, `/api/announcements/:id` | Admin | Manage announcements |
| GET | `/api/emergency-contacts` | Public | Verified official contacts only |
| GET | `/api/emergency-contacts/admin/all`, `/api/emergency-contacts/admin/all/:id` | Admin | View all contacts, including unverified |
| POST, PUT, DELETE | `/api/emergency-contacts`, `/api/emergency-contacts/:id` | Admin | Manage/verify contacts |
| POST | `/api/contact` | Public | Submit `{ "name", "email", "subject", "message" }` |
| GET | `/api/contact` | Admin | View contact messages |
| POST | `/api/auth/register` | Public | Create a student account |
| POST | `/api/auth/login` | Public | Sign in and receive a JWT |
| GET | `/api/auth/profile` | Signed-in user | Get the current account profile |
| POST | `/api/auth/logout` | Signed-in user | Revoke that account's active tokens |
| GET | `/api/admin/stats` | Admin | Admin dashboard totals |
| GET, POST | `/api/admin/users` | Admin | List/create accounts |
| GET, PUT, DELETE | `/api/admin/users/:id` | Admin | View/update/delete accounts |

Fields are validated by the API and Mongoose. Examples:

- Department: `name`, `description`, `departmentHead`, `building`, `roomNumber`,
  `contact`, and `facilities` (array of strings).
- Faculty: `name`, `designation`, `department` (a department MongoDB ID),
  `email`, `office`, and optional HTTPS `image` URL.
- Location: `name`, `category`, `building`, `floor`, `roomNumber`,
  `description`, and `mapCoordinates` with numeric `latitude` and `longitude`
  (provide both coordinates or leave both empty). Optional `walkingPath` is a
  sequence of at least two verified `{ "latitude", "longitude" }` points
  beginning at the Main Gate; use it only for internal walking directions.
- Announcement: `title`, `description`, `date`, `category`, `isPublished`.
- Emergency contact: `title`, `contactPerson`, `phoneNumber`, `department`,
  `isVerified`. A verified contact needs a phone number and cannot be demo data.

## Try the API from PowerShell

Start the server first. Test health, public records, and global search:

```powershell
Invoke-RestMethod http://127.0.0.1:3000/api/health
Invoke-RestMethod http://127.0.0.1:3000/api/departments
Invoke-RestMethod 'http://127.0.0.1:3000/api/search?q=library'
```

Create a regular student account:

```powershell
$newUser = @{
    name = "Test Student"
    email = "student@example.com"
    password = "replace-with-a-unique-12-character-password"
} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:3000/api/auth/register `
    -ContentType "application/json" -Body $newUser
```

Sign in using the admin credentials from `.env`, then call protected APIs:

```powershell
$credentials = @{
    email = "your-admin-email"
    password = "your-admin-password"
} | ConvertTo-Json
$session = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:3000/api/auth/login `
    -ContentType "application/json" -Body $credentials
$headers = @{ Authorization = "Bearer $($session.token)" }
Invoke-RestMethod -Headers $headers http://127.0.0.1:3000/api/auth/profile
Invoke-RestMethod -Headers $headers http://127.0.0.1:3000/api/admin/stats
Invoke-RestMethod -Headers $headers http://127.0.0.1:3000/api/contact
```

For CRUD testing, send JSON to the collection path with POST, then use the
returned `_id` in `GET`, `PUT`, or `DELETE` at `/api/<collection>/<id>`. Include
the bearer header for every write. Use an existing department `_id` when adding
faculty. Supply real, verified coordinates before expecting a location marker.
Do not use the contact form for an emergency.

JWTs stay in page memory, so refreshing signs the account out. Logout increments
the account's token version and invalidates its active JWTs. Login, signup, and
contact submission have rate limits. Passwords are bcrypt-hashed, and API
responses never return password fields.

## Tests

```powershell
npm test
```

This runs the local built-in Node tests for search escaping, query length
validation, invalid IDs, record updates, faculty/department references, and map
coordinates.
Full API/database testing requires Node.js dependencies, a reachable Atlas
cluster, and a configured `backend\.env`.
