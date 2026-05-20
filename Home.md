# Create a custom app in ERPNext / Frappe Framework

Welcome to the **Frappe & ERPNext Custom Apps** documentation.

This repository contains custom applications developed using the ERPNext and Frappe Framework ecosystem.

---

# Contents

- [Create Custom App](#create-custom-app)
- [Install App](#install-app)
- [Create DocType](#create-doctype)
- [Create Workspace](#create-workspace)
- [Useful Bench Commands](#useful-bench-commands)

---

# Create Custom App

## Step 1 — Go to Bench Folder

```bash
cd ~/frappe-bench
```

Check existing apps:

```bash
ls apps
```

---

## Step 2 — Create New App

Run:

```bash
bench new-app ascentware_ecommerce
```

Fill details:

| Field | Value |
|---|---|
| App Title | Ascentware Ecommerce |
| App Description | Ecommerce System |
| App Publisher | Ascentware |
| App Email | admin@ascentware.com |
| App License | MIT |

---

# Install App

Install app into your site:

```bash
bench --site company.localhost install-app ascentware_ecommerce
```

Restart bench:

```bash
bench restart
```

Development mode:

```bash
bench start
```

---

# Login ERPNext

Open browser:

```text
http://company.localhost:8000
```

Login using Administrator account.

---

# Create DocType

Search:

```text
DocType
```
<img width="748" height="220" alt="image" src="https://github.com/user-attachments/assets/71d55f2b-9c43-4dd2-a90b-cb535606422a" />


Click:

```text
New
```

Fill details:

| Field | Value |
|---|---|
| Module | Ascentware Ecommerce |
| Name | AW Product |

Options:

- Custom ❌
- Is Submittable ❌

Add fields:

| Label | Type |
|---|---|
| Product Name | Data |

Save the DocType.

---

# Enable Features

Inside DocType settings enable:

- Track Changes ✅
- Quick Entry ✅

Save again.

---

# Create Workspace


Click:

```text
New Workspace
```
<img width="1435" height="156" alt="image" src="https://github.com/user-attachments/assets/7cfda227-db41-49df-abd9-2a28782124d6" />

Fill:

| Field | Value |
|---|---|
| Title | Ascentware Ecommerce |
| Public | ✅ |

Save workspace.

---

# Add Workspace Shortcut

Open workspace.

Click:

```text
Edit → + Add Shortcut
```
<img width="1365" height="268" alt="image" src="https://github.com/user-attachments/assets/2801021c-8a41-4c9e-a991-6ee4b5b6b80c" />


Fill:

| Field | Value |
|---|---|
| Label | AW Products |
| Type | DocType |
| Link To | AW Product |

Save shortcut.
<img width="1339" height="841" alt="image" src="https://github.com/user-attachments/assets/dfe54cc8-b0f3-41aa-b3e6-553a0a41151a" />

---

# Add Sample Product

Open:

```text
AW Products
```
<img width="1457" height="627" alt="image" src="https://github.com/user-attachments/assets/7818d18a-d7af-4838-af77-452e73101128" />

Click:

```text
Add AW Product
```

Fill:

| Field | Value |
|---|---|
| Product Name | iPhone 15 |

Save.
> You can continue creating more pages, DocTypes, Workspaces, Reports, Print Formats, and Modules using the same method for your custom ERPNext application.
---

# Useful Bench Commands

## List Installed Apps

```bash
bench list-apps
```

## Run Migration

```bash
bench migrate
```

## Restart Bench

```bash
bench restart
```

## Start Development Server

```bash
bench start
```

## Open Bench Console

```bash
bench console
```

---



