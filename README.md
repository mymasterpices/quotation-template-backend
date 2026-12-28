# Quotation Template Backend

REST API for RK Jewellers' jewellery quotation app. Sales staff use the app to price a piece (metal, diamonds, stones, making charge), save it with the customer's details and photos, and produce a branded A4 PDF quotation. This server also serves the Angular frontend. If it goes down, staff can't create quotations, open saved ones or download PDFs.

- Register ID: TO FILL (DEV-xx)
- Live address: TO FILL
- Owner of the role: Developer
- Last checked: TO FILL (date, name)
- Frontend repo: 

## Where the data comes from

| Data | Source | How and how often | Stored where |
| --- | --- | --- | --- |
| Metal purities (e.g. 18K) | `/api/metal-purities` | When a record is added or edited | MongoDB, `metalpurities` |
| Metal rates per gram | `/api/metal-rates` | When a rate is added; there is no automatic rate feed in this code | MongoDB, `metalrates` |
| Diamond and stone prices | `/api/stone-price-charts` | When a chart is added or edited | MongoDB, `stonepricecharts` |
| Country factors (India, rest of world) | `/api/c-numbers` | When edited | MongoDB, `cnumbers` |
| Quotations and customer details | `POST /api/orders` | Each time a quotation is saved | MongoDB, `orders` |
| Product photos | Uploaded with the quotation | Each time a quotation is saved | Server disk, `src/uploads/` |
| PDF quotations | Built from the saved order | On every request | Not stored |

This server doesn't call the ERP or any other outside system.

## How it is built

- Node.js **20.19 or newer** (required by Mongoose 9)
- Express 5, CommonJS modules
- MongoDB with Mongoose 9
- Multer for image uploads, PDFKit for PDFs
- Helmet, CORS and Morgan (request logs)

```text
app.js               Entry point: middleware, routes, frontend, errors
src/
  config/            Database connection and upload folder path
  controllers/       Request handling, stone pricing and PDF layout
  middleware/        Image uploads, 404 and error handling
  models/            Mongoose schemas
  routes/            API routes
  uploads/           Uploaded photos (created on start, not in Git)
public/browser/      Built Angular frontend (not in Git)
```

## Hosting and accounts

| Item | Details |
| --- | --- |
| Server or host | TO FILL |
| Domain and DNS | TO FILL |
| MongoDB host | TO FILL |
| Who pays | TO FILL |
| Company account that owns each | TO FILL |

## Run it locally

You need Node.js 20.19+, Git and a MongoDB database.

Clone both repos side by side, using these folder names. The frontend build writes to `../server/public`, so the backend folder must be called `server`.

```bash
git clone https://github.com/rk-jewellers/quotation-template-backend.git server
git clone https://github.com/rk-jewellers/quotation-template-frontend.git client
```

Install the backend:

```bash
cd server
npm ci
```

Create a `.env` file in `server` (see the next section), then start it:

```bash
npm run dev
```

Check that it works at `/api/health`. It should return:

```json
{ "success": true, "message": "API running" }
```

To serve the frontend from this server too, build it once:

```bash
cd ../client
npm ci
npm run build
```

Then open ``. Use your own port if you set `PORT`.

A new database is empty. Add metal purities, metal rates, stone price charts and one country-factor record before creating quotations.

## Settings and keys

Never commit `.env`. Real values belong in the company password vault.

| Variable | Required | Purpose | Vault item |
| --- | --- | --- | --- |
| `MONGO_URI` | Yes | MongoDB connection string. `MONGO_URL` also works | TO FILL |
| `PORT` | No | Server port. Default `5900` | Not secret |
| `CLIENT_URL` | No | Website address allowed by CORS. Default `*` (any site) | Not secret |
| `NODE_ENV` | In production | Set to `production` to hide error stack traces | Not secret |

Template for `.env.example`:

```dotenv
MONGO_URI=
PORT=5900
CLIENT_URL=
NODE_ENV=development
```

## API

All paths start with `/api`. Most responses look like `{ "success": true, "data": ... }`. The `/c-numbers` routes return the record directly.

### Quotations

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/orders` | List all quotations, newest first |
| GET | `/orders/:id` | Get one quotation |
| POST | `/orders` | Create a quotation, with optional photos |
| GET | `/orders/:id/pdf` | Open the PDF in the browser |
| GET | `/orders/:id/pdf?download=true` | Download the PDF |

To send photos, use `multipart/form-data` with:

- `data`: the quotation as a JSON string
- `images`: up to 10 JPG or PNG files, 5 MB each

Without photos, you can send plain JSON.

Required fields:

- `basicInfo`: `customerName`, `phoneNumber`, `salesPerson`
- `metal`: `purity`, `weight`
- Each diamond: `shape`, `quality`, `weight`, `pieces`, `rate`, `amount`
- Each stone: `type`, `quality`, `weight`, `pieces`, `rate`, `amount`

`category` can be `necklace`, `ring`, `earrings`, `bracelet`, `bangles` or `other`. `estimate.country` can be `india` or `restOfWorld`.

### Metal purities

| Method | Path |
| --- | --- |
| GET, POST | `/metal-purities` |
| GET, PUT, DELETE | `/metal-purities/:id` |

### Metal rates

| Method | Path | Notes |
| --- | --- | --- |
| GET, POST | `/metal-rates` | |
| GET | `/metal-rates/current?purity=18K` | Latest active rate. Optional: `metalType` (default `GOLD`) and `color` |
| GET, PUT, DELETE | `/metal-rates/:id` | |

`metalType` can be `GOLD`, `SILVER` or `PLATINUM`.

### Country factors

| Method | Path | Notes |
| --- | --- | --- |
| GET, POST, PUT | `/c-numbers` | GET and PUT use the first record found |
| DELETE | `/c-numbers/:id` | |

Default values are 130 for India and 150 for the rest of the world. The PDF shows them as multipliers, such as × 1.30.

### Stone price charts

| Method | Path | Notes |
| --- | --- | --- |
| GET, POST | `/stone-price-charts` | GET filters: `stoneCode`, `shape` |
| GET, PUT, DELETE | `/stone-price-charts/:id` | |
| POST | `/stone-price-charts/:id/bands` | Add a size band |
| PUT, DELETE | `/stone-price-charts/:id/bands/:bandIndex` | Index starts at 0 |
| POST | `/stone-price-charts/calculate` | Calculate a stone price |

Example `calculate` request:

```json
{
  "stoneType": "Diamond White",
  "shape": "Round",
  "weight": 0.03,
  "grade": "G-H_VS"
}
```

The server finds the active chart for that stone and shape, picks the band that covers the weight, and returns `rate × weight`, rounded to 2 decimals.

| Pricing model | Rate used |
| --- | --- |
| `GRADE_BANDED` | The band's rate for the given `grade` (required) |
| `SIZE_BANDED_FLAT` | The band's `flatRate` |
| `SINGLE_FLAT` | The band's `flatRate` |

### Other

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/api/health` | Confirms the server is running. Doesn't check the database |
| GET | `/uploads/:filename` | Returns an uploaded photo (no `/api` in front) |

## Deploy

TO CONFIRM: the repo has no deploy script or hosting settings. Based on the code, a deploy needs these steps:

1. Pull the latest `main` on the server.
2. Run `npm ci --omit=dev`.
3. Set the variables listed above, with `NODE_ENV=production`.
4. Build the frontend and make sure its files are in `public/browser/`.
5. Keep the existing `src/uploads/` folder. Deleting it loses the quotation photos.
6. Restart the app. The start command is `node app.js`.
7. Check `/api/health`, then open a saved quotation and its PDF.

## Roll back

TO CONFIRM. Suggested steps:

1. Find the last working commit with `git log --oneline`.
2. Check it out with `git checkout <commit>`.
3. Run `npm ci --omit=dev`.
4. Restore the matching frontend build in `public/browser/`.
5. Restart the app and check `/api/health`.

This doesn't undo database changes.

## Scheduled jobs

None in this code.

## Backups

Back up both of these. The photos aren't in the database.

| What | How often | Where to | Last tested restore |
| --- | --- | --- | --- |
| MongoDB database | TO FILL | TO FILL | TO FILL |
| `src/uploads/` folder | TO FILL | TO FILL | TO FILL |

## Known issues

| Symptom | Cause | Fix |
| --- | --- | --- |
| Anyone who can reach the API can read customer details and change rates | No login or permission check on any route | Add authentication. Until then, don't expose the server to the public internet |
| Any website can call the API from a browser | CORS defaults to `*` | Set `CLIENT_URL` |
| Saved totals could be wrong | The server stores the amounts it receives without recalculating them | Recalculate on the server before saving |
| PDFs show `Rs.` instead of `₹` | The font files aren't in the repo | Add `NotoSerif-Regular.ttf`, `NotoSerif-Bold.ttf`, `NotoSans-Regular.ttf` and `NotoSans-Bold.ttf` to `src/assets/fonts/` |
| `npm start` doesn't run the app | No `start` script, and `main` points to a missing `index.js` | Add `"start": "node app.js"` and set `main` to `app.js` |
| `calculate` gives "No active price chart" or "No price band" when `stoneType` or `weight` is missing | The check `!stoneType === null` is never true | Use `if (!stoneType \|\| weight == null)` |
| Updating country factors returns the old values | The update doesn't ask for the new record | Add `{ new: true, runValidators: true }` in `updateCNumber` |
| Invalid or duplicate purities, rates and charts return "Server error" (500) | Validation errors aren't handled in those controllers | Return 400 with a clear message |
| No automated tests | `npm test` is only a placeholder | Add tests, starting with `calculate` and creating orders |
