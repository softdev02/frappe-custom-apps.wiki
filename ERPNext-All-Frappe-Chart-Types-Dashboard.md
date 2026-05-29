
## Overview

This guide explains how to use all native Frappe Chart types inside ERPNext Custom HTML Block.

Supported Charts:

- Bar Chart
- Line Chart
- Pie Chart
- Percentage Chart
- Heatmap Chart
- Axis Mixed Chart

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

# Step 2 — Add Custom HTML Block

Click:

```text
Edit Workspace
```

Then:

```text
+ Add Block
```

Choose:

```text
Custom HTML Block
```

---

# Step 3 — Add HTML

Inside HTML section:

```html
<!-- Dashboard Title -->

<div class="mb-4">

    <h4 class="fw-bold mb-1">
        Product Analytics Dashboard
    </h4>

    <p class="text-muted mb-0">
        AW Product Reports by Category
    </p>

</div>
<div class="d-flex align-items-end gap-3 flex-wrap mb-4">

    <!-- From Date -->

    <div>

        <label class="mb-1 fw-bold">
            From Date
        </label>

        <input
            type="date"
            class="form-control from-date mr-2"
            style="
                width:160px;
                border-radius:8px;
            ">
    </div>

    <!-- To Date -->

    <div>

        <label class="mb-1 fw-bold">
            To Date
        </label>

        <input
            type="date"
            class="form-control to-date mr-2"
            style="
                width:160px;
                border-radius:8px;
            ">
    </div>

    <!-- Category -->

    <div>

        <label class="mb-1 fw-bold">
            Category
        </label>

        <select
            class="form-control category-filter mr-2"
            style="
                width:200px;
                border-radius:8px;
            ">

            <option value="">
                All Categories
            </option>

        </select>

    </div>

    <!-- Button -->

    <div>

        <button
            class="btn btn-primary filter-btn">

            Apply Filter

        </button>

    </div>

</div>

<hr>

<div class="bar-chart"></div>

<br><br>

<div class="line-chart"></div>

<br><br>

<div class="pie-chart"></div>

<br><br>

<div class="percentage-chart"></div>

<br><br>

<div class="heatmap-chart"></div>

<br><br>

<div class="axis-mixed-chart"></div>
```

---

# Step 4 — Add Javascript

Paste full code:

```javascript
const fromDateInput =
    root_element.querySelector(".from-date");

const toDateInput =
    root_element.querySelector(".to-date");

const categoryFilter =
    root_element.querySelector(".category-filter");

const filterBtn =
    root_element.querySelector(".filter-btn");

const barChart =
    root_element.querySelector(".bar-chart");

const lineChart =
    root_element.querySelector(".line-chart");

const pieChart =
    root_element.querySelector(".pie-chart");

const percentageChart =
    root_element.querySelector(".percentage-chart");

const heatmapChart =
    root_element.querySelector(".heatmap-chart");

const axisMixedChart =
    root_element.querySelector(".axis-mixed-chart");


// Default Dates

fromDateInput.value =
    frappe.datetime.month_start();

toDateInput.value =
    frappe.datetime.nowdate();


// Load Categories Dropdown

async function loadCategories() {

    let categories =
        await frappe.db.get_list(
            "AW Category",
            {
                fields: [
                    "name",
                    "category_name"
                ],
                limit: 1000
            }
        );

    categories.forEach(category => {

        let option =
            document.createElement("option");

        option.value = category.name;

        option.textContent =
            category.category_name;

        categoryFilter.appendChild(option);

    });

}


// Load Charts

async function loadCharts() {

    let from_date =
        fromDateInput.value;

    let to_date =
        toDateInput.value;

    let selected_category =
        categoryFilter.value;

    // Clear Charts

    barChart.innerHTML = "";
    lineChart.innerHTML = "";
    pieChart.innerHTML = "";
    percentageChart.innerHTML = "";
    heatmapChart.innerHTML = "";
    axisMixedChart.innerHTML = "";

    // Filters

    let filters = [
        [
            "creation",
            ">=",
            from_date
        ],
        [
            "creation",
            "<=",
            to_date
        ]
    ];

    // Category Filter

    if (selected_category) {

        filters.push([
            "category",
            "=",
            selected_category
        ]);

    }

    frappe.call({
        method: "frappe.client.get_list",
        args: {
            doctype: "AW Product",
            fields: [
                "category",
                "creation"
            ],
            filters: filters,
            limit_page_length: 1000
        },
        callback: async function(r) {

            let products = r.message;

            let category_count = {};

            for (const product of products) {

                let category_id =
                    product.category;

                if (!category_id) continue;

                let category_doc =
                    await frappe.db.get_doc(
                        "AW Category",
                        category_id
                    );

                let category_name =
                    category_doc.category_name
                    || category_id;

                if (!category_count[
                    category_name
                ]) {
                    category_count[
                        category_name
                    ] = 0;
                }

                category_count[
                    category_name
                ]++;
            }

            let labels =
                Object.keys(category_count);

            let values =
                Object.values(category_count);

            // BAR CHART

            new frappe.Chart(barChart, {
                title: "Bar Chart",
                data: {
                    labels: labels,
                    datasets: [
                        {
                            values: values
                        }
                    ]
                },
                type: 'bar',
                height: 300
            });

            // LINE CHART

            new frappe.Chart(lineChart, {
                title: "Line Chart",
                data: {
                    labels: labels,
                    datasets: [
                        {
                            values: values
                        }
                    ]
                },
                type: 'line',
                height: 300
            });

            // PIE CHART

            new frappe.Chart(pieChart, {
                title: "Pie Chart",
                data: {
                    labels: labels,
                    datasets: [
                        {
                            values: values
                        }
                    ]
                },
                type: 'pie',
                height: 300
            });

            // PERCENTAGE CHART

            new frappe.Chart(
                percentageChart,
                {
                    title:
                        "Percentage Chart",
                    data: {
                        labels: labels,
                        datasets: [
                            {
                                values: values
                            }
                        ]
                    },
                    type: 'percentage',
                    height: 300
                }
            );

            // HEATMAP CHART

            let heatmap_data = {};

            labels.forEach(
                (label, index) => {

                let date =
                    frappe.datetime.add_days(
                        frappe.datetime.nowdate(),
                        index
                    );

                heatmap_data[date] =
                    values[index];
            });

            new frappe.Chart(
                heatmapChart,
                {
                    title:
                        "Heatmap Chart",
                    data: {
                        dataPoints:
                            heatmap_data
                    },
                    type: 'heatmap',
                    height: 200
                }
            );

            // AXIS MIXED CHART

            new frappe.Chart(
                axisMixedChart,
                {
                    title:
                        "Axis Mixed Chart",
                    data: {
                        labels: labels,
                        datasets: [
                            {
                                name: "Bar",
                                chartType: 'bar',
                                values: values
                            },
                            {
                                name: "Line",
                                chartType: 'line',
                                values: values
                            }
                        ]
                    },
                    type: 'axis-mixed',
                    height: 300
                }
            );

        }
    });

}


// Filter Button

filterBtn.addEventListener(
    "click",
    function() {

    loadCharts();

});


// Initial Load

loadCategories();

loadCharts();
```

Save.

---

# Step 5 — Add Block to Workspace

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
AW Products Dashboard
```

Save.

---

# Step 6 — Publish Workspace

Click:

```text
Save
```

then:

```text
Publish
```

---

# Step 7 — Reload ERPNext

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

# Final Result

Your ERPNext Workspace now contains:

- Bar Chart
- Line Chart
- Pie Chart
- Percentage Chart
- Heatmap Chart
- Axis Mixed Chart

using dynamic data from `AW Product`.

---

# Supported Chart Types

| Chart Type | Usage |
|---|---|
| bar | Product comparison |
| line | Trend analysis |
| pie | Category distribution |
| percentage | Percentage view |
| heatmap | Activity calendar |
| axis-mixed | Combined line + bar |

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

# Final Result

You now have a complete ERPNext Analytics Dashboard with all native Frappe Chart types.