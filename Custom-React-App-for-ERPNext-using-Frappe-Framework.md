

# Step 1 — Create Custom App

Go to bench folder:

```bash
cd ~/frappe-bench
```

Create app:

```bash
bench new-app ascentware_app
```

Install app to site:

```bash
bench --site company.localhost install-app ascentware_app
```

---

# Step 2 — Create React Frontend

Go to app folder:

```bash
cd apps/ascentware_app
```

Create React app using Vite:

```bash
npx create-vite frontend --template react
```

Go to frontend folder:

```bash
cd frontend
```

Install packages:

```bash
npm install
```

Run React app:

```bash
npm run dev
```

---

# Step 3 — Configure Vite Manifest

Go to frontend folder:

```bash
cd ~/frappe-bench/apps/ascentware_app/frontend
```

Edit Vite config:

```bash
nano vite.config.js
```

Replace with:

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/assets/ascentware_app/frontend/',
  build: {
    manifest: true
  }
})
```

---

# Step 4 — Build React App

Go to frontend folder:

```bash
cd ~/frappe-bench/apps/ascentware_app/frontend
```

Build project:

```bash
npm run build
```

---

# Step 5 — Copy Build Files to Frappe Public Folder

Create frontend public folder:

```bash
mkdir -p ~/frappe-bench/apps/ascentware_app/ascentware_app/public/frontend
```

Copy build files:

```bash
cp -r dist/* ~/frappe-bench/apps/ascentware_app/ascentware_app/public/frontend/
```

---

# Step 6 — Create Frappe Web Page

Create `www` folder:

```bash
mkdir -p ~/frappe-bench/apps/ascentware_app/ascentware_app/www
```

Create Python file:

```bash
nano ~/frappe-bench/apps/ascentware_app/ascentware_app/www/frontend.py
```

Add:

```python
import frappe
import json
from pathlib import Path

def get_context(context):
    context.no_cache = 1

    manifest_path = Path(
        frappe.get_app_path(
            "ascentware_app",
            "public",
            "frontend",
            ".vite",
            "manifest.json"
        )
    )

    with open(manifest_path) as f:
        manifest = json.load(f)

    entry = manifest["index.html"]

    context.js_file = entry["file"]
    context.css_file = entry["css"][0]
```

---

# Step 7 — Create HTML File

Create HTML file:

```bash
nano ~/frappe-bench/apps/ascentware_app/ascentware_app/www/frontend.html
```

Add:

```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="/assets/ascentware_app/frontend/{{ css_file }}">
</head>

<body>
    <div id="root"></div>

    <script type="module" src="/assets/ascentware_app/frontend/{{ js_file }}"></script>
</body>
</html>
```

---

# Step 8 — Run Frappe

Go to bench folder:

```bash
cd ~/frappe-bench
```

Run server:

```bash
bench run
```

---

# Step 9 — Open in Browser

```text
http://company.localhost:8000/frontend
```
<img width="1879" height="992" alt="image" src="https://github.com/user-attachments/assets/7922d78c-a135-4338-93ab-419cde5b2adc" />

---
# Step 10 — Create Sample API in Frappe

Create API file:

```bash
nano ~/frappe-bench/apps/ascentware_app/ascentware_app/api.py
```

Add:

```python
import frappe

@frappe.whitelist(allow_guest=True)
def welcome():
    return {
        "message": "Welcome from Frappe Backend API"
    }
```

---

# Step 11 — Call API from React

Edit React app file:

```bash
nano ~/frappe-bench/apps/ascentware_app/frontend/src/App.jsx
```

Replace with:

```jsx
import { useEffect, useState } from "react";

function App() {
  const [message, setMessage] = useState("Loading...");

  useEffect(() => {
    fetch(
      "/api/method/ascentware_app.api.welcome"
    )
      .then((res) => res.json())
      .then((data) => {
        setMessage(data.message.message);
      })
      .catch(() => {
        setMessage("API Error");
      });
  }, []);

  return (
    <div>
      <h1>{message}</h1>
    </div>
  );
}

export default App;
```

---

# Step 12 — Build React Again

Go to frontend folder:

```bash
cd ~/frappe-bench/apps/ascentware_app/frontend
```

Build React app:

```bash
npm run build
```

Copy build files:

```bash
cp -r dist/* ~/frappe-bench/apps/ascentware_app/ascentware_app/public/frontend/
```



---

# Step 13 — Refresh Browser

```text
http://company.localhost:8000/frontend
```

Output:

```text
Welcome from Frappe Backend API
```
# Notes

- React build files are served through Frappe public assets.
- `manifest.json` is required for loading hashed Vite build files.
- Always run `npm run build` after frontend changes.
- After build, copy updated files again to `public/frontend`.

---

# Folder Structure

```text
ascentware_app/
│
├── frontend/                     # React App
│
├── ascentware_app/
│   ├── public/
│   │   └── frontend/             # Built React Files
│   │
│   ├── www/
│   │   ├── frontend.py
│   │   └── frontend.html
│   │
│   └── api.py                    # Frappe Backend API
```