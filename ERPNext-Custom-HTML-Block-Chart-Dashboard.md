# ERPNext Custom HTML Block Chart Dashboard

## Overview

This guide explains how to create a native ERPNext Workspace chart using:

- Custom HTML Block
- Frappe Charts
- Dynamic Data from `AW Product`
- Workspace Dashboard


---

# Final Result

You will create:

```text
Workspace → Product Analytics Dashboard
```

with:

- Bar Chart
- Pie Chart
- Dynamic Product Category Counts

directly inside ERPNext Workspace.

---

# Step 1 — Open Workspace

Go to:

```text
Developer → Workspace
```

Open your workspace.

Example:

```text
AW Products Dashboard
```

---

# Step 2 — Edit Workspace

Click:

```text
Edit Workspace
```

top right corner.

---

# Step 3 — Add Custom HTML Block

Scroll down.

Click:

```text
+ Add Block
```

Choose:

```text
Custom HTML Block
```

---

# Step 4 — Create HTML Block

Create:

| Field | Value |
|---|---|
| Title | AW Products by Category |

Save.

---

# Step 5 — Add HTML

Inside HTML section paste:

```html
<div id="aw-product-chart"></div>
```

---

# Step 6 — Add Javascript

Inside Javascript section paste:

```javascript
frappe.call({
    method: "frappe.client.get_list",
    args: {
        doctype: "AW Product",
        fields: ["category"],
        limit_page_length: 1000
    },
    callback: async function(r) {

        let products = r.message;

        let category_count = {};

        for (const product of products) {

            let category_id = product.category;

            if (!category_id) continue;

            // Fetch linked category
            let category_doc = await frappe.db.get_doc(
                "AW Category",
                category_id
            );

            // Get category display name
            let category_name =
                category_doc.category_name || category_id;

            // Count products
            if (!category_count[category_name]) {
                category_count[category_name] = 0;
            }

            category_count[category_name]++;
        }

        // Convert object to arrays
        let labels = Object.keys(category_count);
        let values = Object.values(category_count);

        // Render Chart
        new frappe.Chart("#aw-product-chart", {
            title: "AW Products by Category",
            data: {
                labels: labels,
                datasets: [
                    {
                        name: "Products",
                        values: values
                    }
                ]
            },
            type: 'bar',
            height: 350,
            colors: ['#5e64ff']
        });

    }
});
```

Save.

---

# Step 7 — Add Block to Workspace

Return to Workspace.

Click:

```text
Edit Workspace
```

Click:

```text
+ Add Shortcut / Block
```

Choose:

```text
Custom HTML Block
```

Select:

```text
AW Products by Category
```

Save.

---

# Step 8 — Publish Workspace

Click:

```text
Save
```

then:

```text
Publish
```

---

# Step 9 — Reload ERPNext

Reload browser:

```text
Ctrl + Shift + R
```

or run:

```bash
bench clear-cache
bench restart
```

---

# Pie Chart Version

Replace:

```javascript
type: 'bar'
```

with:

```javascript
type: 'pie'
```

---

# Supported Chart Types

```text
bar
line
pie
percentage
heatmap
axis-mixed
```

---

# Example Result

```text
Electronics = 20
Mobiles = 15
Fashion = 10
```

displayed directly inside ERPNext Workspace.

---

# Requirements

## AW Product

Field:

| Fieldname | Type |
|---|---|
| category | Link |

---

## AW Category

Field:

| Fieldname | Type |
|---|---|
| category_name | Data |

---

# Troubleshooting

## Chart Not Showing

Check HTML:

```html
<div id="aw-product-chart"></div>
```

exists.

---

## Category Name Not Showing

Check:

```javascript
category_doc.category_name
```

matches actual fieldname.

---

## Console Errors

Open browser console:

```text
F12 → Console
```

Check errors.

---

# Final Result

You now have:

- Native ERPNext Workspace Dashboard
- Product Analytics Graph
- Dynamic Category Reports
- Custom HTML Block Chart
- No React Required