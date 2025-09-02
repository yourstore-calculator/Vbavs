# Vbavs
<!DOCTYPE html>
<html lang="en" dir="ltr">

<head>
  <meta charset="UTF-8" />
  <title>Advanced Price Calculator</title>
  <style>
    body { font-family: 'Segoe UI', sans-serif; background-color: #1e1e1e; color: white; direction: ltr; padding: 30px; }
    select, input, textarea { padding: 8px; margin: 5px 0; width: 100%; border: none; border-radius: 4px; box-sizing: border-box; background-color: #333; color: white; }
    textarea { resize: vertical; min-height: 120px; font-family: monospace; font-size: 1.1em; }
    .section { background-color: #252526; padding: 15px; border-radius: 8px; margin-bottom: 20px; border: 1px solid #333; }
    label { font-weight: bold; color: #00e676; }
    button { background-color: #007acc; color: white; padding: 12px 22px; border: none; margin-top: 10px; border-radius: 5px; cursor: pointer; font-size: 16px; transition: background-color 0.3s; }
    button:hover { background-color: #005a9e; }
    .btn-secondary { background-color: #555; }
    .btn-secondary:hover { background-color: #777; }
    .btn-danger { background-color: #c0392b; }
    .btn-danger:hover { background-color: #a52f22; }
    .btn-success { background-color: #27ae60; }
    .btn-success:hover { background-color: #229954; }
    .results { background: #2b2b2b; padding: 20px; margin-top: 20px; border-radius: 8px; }
    .result-item { background-color: #252526; border: 1px solid #333; border-radius: 8px; padding: 15px; margin-bottom: 15px; }
    .summary { font-weight: bold; color: #00e676; padding-top: 15px; border-top: 2px solid #00e676; margin-top: 15px; }
    .item-header { display: flex; justify-content: space-between; align-items: center; }
    .item-header h4 { margin: 0; font-size: 1.2em; }
    .edit-form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 15px; margin-top: 10px; }
    #addonsHost div { margin-bottom: 10px; }
    details { border: 1px solid #555; border-radius: 4px; padding: 10px; }
    summary { font-weight: bold; cursor: pointer; color: #00e676; }
    .reference-table { width: 100%; margin-top: 10px; border-collapse: collapse; }
    .reference-table th, .reference-table td { border: 1px solid #555; padding: 8px; text-align: left; }
    .reference-table th { background-color: #333; }
  </style>
</head>
<body>
<h1 style="margin: 0; text-align: center; margin-bottom: 20px;">Price Calculator</h1>
<div class="section">
    <label for="customerName">Customer Name:</label>
    <input type="text" id="customerName" placeholder="e.g., John Doe" />
    <label for="customerPhone">Customer Phone:</label>
    <input type="text" id="customerPhone" placeholder="e.g., 99455082" />
</div>
<div class="section">
    <label for="bulkAddText">Bulk Add from Text</label>
    <p style="font-size: 0.9em; color: #ccc; margin-top: 0;">Paste items here using the format: <strong>NO - CODE - H - W - Q</strong> (one item per line)</p>
    <textarea id="bulkAddText" placeholder="Example: B1-2-2.1-0.9-1&#10;D5-D4-2.2-1.0-5"></textarea>
    <button onclick="processPastedText()" style="width: 100%;" class="btn-success">Add Items from Text</button>
</div>
<div class="section" id="referenceContainer">
    <!-- Reference guide will be inserted here by JavaScript -->
</div>
<div class="section">
  <p style="text-align: center; font-weight: bold; font-size: 1.2em; margin: 0;">-- OR Add Manually --</p>
</div>
<div class="section">
  <label for="mainCategory">Main Category:</label>
  <select id="mainCategory" onchange="loadSubTypes()"></select>
</div>
<div class="section">
  <label for="subType">Sub Type:</label>
  <select id="subType" onchange="renderAddons()"></select>
</div>
<div class="section">
  <label for="height">Height (meter):</label>
  <input type="number" id="height" step="0.01" value="1" />
  <label for="width">Width (meter):</label>
  <input type="number" id="width" step="0.01" value="1" />
  <label for="quantity">Quantity:</label>
  <input type="number" id="quantity" value="1" />
</div>
<div class="section" id="addonsHost"></div>
<button onclick="addItem()">➕ Add Item Manually</button>
<button onclick="clearAllResults()" class="btn-danger">🗑️ Clear All Results</button>
<button onclick="saveAsWord()" class="btn-secondary">💾 Save as Word</button>

<div class="results" id="results"></div>
<script>
const SHIPPING_RATE = 48;
const addonPrices = {
    curtain: 26,
    net: { door: 39, folding: 18, sliding: 14 }
};

const productData = {
    "Windows": {
        "Window Double Glass Double Frame Fixed": { price: 34, cbm: 0.13, method: 'per_meter', addons: 'curtain,net' },
        "Window Double Glass Double Frame 1-Way": { price: 34, fixed_component_cost: 39, cbm: 0.13, method: 'per_meter', addons: 'curtain,net' },
        "Window Double Glass Double Frame 2-Way": { price: 34, fixed_component_cost: 58, cbm: 0.13, method: 'per_meter', addons: 'curtain,net' },
        "Window Double Glass Single Frame Fixed": { price: 26, cbm: 0.07, method: 'per_meter', addons: 'curtain,net' },
        "Window Double Glass Single Frame 1-Way": { price: 26, fixed_component_cost: 20, cbm: 0.07, method: 'per_meter', addons: 'curtain,net' },
        "Window Double Glass Single Frame 2-Way": { price: 26, fixed_component_cost: 32, cbm: 0.07, method: 'per_meter', addons: 'curtain,net' },
        "Window Single Glass Single Frame Fixed": { price: 20, cbm: 0.07, method: 'per_meter', addons: 'net' },
        "Window Single Glass Single Frame 1-Way": { price: 20, fixed_component_cost: 13, cbm: 0.07, method: 'per_meter', addons: 'net' },
        "Window Single Glass Single Frame 2-Way": { price: 20, fixed_component_cost: 17, cbm: 0.07, method: 'per_meter', addons: 'net' },
        "Sliding Windows": { price: 41, fixed_component_cost: 10, cbm: 0.13, method: 'per_meter', addons: 'curtain' },
        "Electric Windows": { price: 102, cbm: 0.13, method: 'per_meter' },
        "Skylight without Motor": { price: 56, cbm: 0.13, method: 'per_meter' },
        "Skylight with Motor": { price: 145, cbm: 0.13, method: 'per_meter' },
        "Heavy Curtain Wall": { price: 56, cbm: 0.15, method: 'per_meter' },
        "Light Curtain Wall": { price: 45, cbm: 0.15, method: 'per_meter' },
    },
    "Doors": {
        "Entrance Door - Zinc": { price: 66, cbm: 0.20, method: 'per_meter', special: 'add_10' },
        "Entrance Door - Stainless Steel": { price: 120, cbm: 0.20, method: 'per_meter', special: 'add_10' },
        "Entrance Door - Cast Aluminum": { price: 168, cbm: 0.20, method: 'per_meter', special: 'add_10' },
        "WPC Door": { price: 45, cbm: 0.11, method: 'per_unit', std_h: 2.2, std_w: 1.0 },
        "WPC Door - with Wood": { price: 50, cbm: 0.11, method: 'per_unit', std_h: 2.2, std_w: 1.0 },
        "WPC Door - with Soundproof Filling": { price: 60, cbm: 0.11, method: 'per_unit', std_h: 2.2, std_w: 1.0 },
        "WPC Door - with Aluminum Frame": { price: 67, cbm: 0.11, method: 'per_unit', std_h: 2.2, std_w: 1.0 },
        "Aluminum Door": { price: 65, cbm: 0.11, method: 'per_unit', std_h: 2.2, std_w: 1.0 },
        "Aluminum Door - with Wood": { price: 75, cbm: 0.11, method: 'per_unit', std_h: 2.2, std_w: 1.0 },
        "Aluminum Door - Full": { price: 85, cbm: 0.11, method: 'per_unit', std_h: 2.2, std_w: 1.0 },
        "Aluminum Door - Hidden": { price: 110, cbm: 0.11, method: 'per_unit', std_h: 2.2, std_w: 1.0 },
        "Aluminum Door - Exterior": { price: 61, cbm: 0.11, method: 'per_unit', std_h: 2.2, std_w: 1.0 },
        "Bathroom Door - New Type": { price: 55, cbm: 0.11, method: 'per_unit', std_h: 2.2, std_w: 0.8 },
        "Bathroom Door - Old Type": { price: 45, cbm: 0.11, method: 'per_unit', std_h: 2.2, std_w: 0.8 },
        "Bathroom Door - Hidden Glass": { price: 65, cbm: 0.11, method: 'per_unit', std_h: 2.2, std_w: 0.8 },
    },
    "Sliding Doors": {
        "Interior Sliding Door - Glass": { price: 38, cbm: 0.15, method: 'per_meter', addons: 'curtain' },
        "Interior Sliding Door - Solid": { price: 41, cbm: 0.15, method: 'per_meter' },
        "Exterior Sliding Door - 1 Panel Open": { price: 55, cbm: 0.15, method: 'per_meter' },
        "Exterior Sliding Door - 2 Panels Open": { price: 58, cbm: 0.15, method: 'per_meter' },
        "WPC Sliding Door": { price: 61, cbm: 0.15, method: 'per_meter' },
    },
    "Folding Doors": {
        "Interior Folding Door": { price: 39, cbm: 0.15, method: 'per_meter' },
        "Exterior Folding Door": { price: 56, cbm: 0.15, method: 'per_meter' },
    },
    "Exterior Shutters": {
        "Rolling Shutter": { price: 28, cbm: 0.20, method: 'per_meter' },
    },
    "Garden Gates": {
        "Cast Aluminum Garden Gate": { price: 91, cbm: 0.20, method: 'per_meter' },
    },
    "Barriers": {
        "Stair Barrier": { price: 43, cbm: 0.05, method: 'per_meter' },
        "Bathroom Barrier": { price: 32, cbm: 0.05, method: 'per_meter' },
    }
};

const productCodes = {
    '1': "Window Double Glass Double Frame Fixed", '2': "Window Double Glass Double Frame 1-Way", '3': "Window Double Glass Double Frame 2-Way",
    '4': "Window Double Glass Single Frame Fixed", '5': "Window Double Glass Single Frame 1-Way", '6': "Window Double Glass Single Frame 2-Way",
    '7': "Window Single Glass Single Frame Fixed", '8': "Window Single Glass Single Frame 1-Way", '9': "Window Single Glass Single Frame 2-Way",
    '10': "Sliding Windows", '11': "Electric Windows", '12': "Skylight without Motor", '13': "Skylight with Motor", '14': "Heavy Curtain Wall", '15': "Light Curtain Wall",
    'D1': "Entrance Door - Zinc", 'D2': "Entrance Door - Stainless Steel", 'D3': "Entrance Door - Cast Aluminum",
    'D4': "WPC Door", 'D5': "WPC Door - with Wood", 'D6': "WPC Door - with Soundproof Filling", 'D7': "WPC Door - with Aluminum Frame",
    'D8': "Aluminum Door", 'D9': "Aluminum Door - with Wood", 'D10': "Aluminum Door - Full", 'D11': "Aluminum Door - Hidden", 'D12': "Aluminum Door - Exterior",
    'D13': "Bathroom Door - New Type", 'D14': "Bathroom Door - Old Type", 'D15': "Bathroom Door - Hidden Glass",
    'S1': "Interior Sliding Door - Glass", 'S2': "Interior Sliding Door - Solid", 'S3': "Exterior Sliding Door - 1 Panel Open", 'S4': "Exterior Sliding Door - 2 Panels Open", 'S5': "WPC Sliding Door",
    'F1': "Interior Folding Door", 'F2': "Exterior Folding Door",
    'E1': "Rolling Shutter", 'G1': "Cast Aluminum Garden Gate",
    'B1': "Stair Barrier", 'B2': "Bathroom Barrier"
};

let resultsList = [];

function initializeApp() {
    const mainCat = document.getElementById("mainCategory");
    mainCat.innerHTML = `<option value="">-- Select Category --</option>`;
    Object.keys(productData).forEach(cat => mainCat.innerHTML += `<option value="${cat}">${cat}</option>`);
    loadSubTypes();
    renderReferenceGuide();
}

function loadSubTypes() {
    const mainCatVal = document.getElementById("mainCategory").value;
    const subType = document.getElementById("subType");
    subType.innerHTML = "";
    if (mainCatVal && productData[mainCatVal]) {
        Object.keys(productData[mainCatVal]).forEach(sub => subType.innerHTML += `<option value="${sub}">${sub}</option>`);
    }
    renderAddons();
}

function renderAddons() {
    const subVal = document.getElementById("subType").value;
    const addonsHost = document.getElementById("addonsHost");
    addonsHost.innerHTML = "";
    const data = findProductData(subVal);
    if (data && data.addons) {
        const availableAddons = data.addons.split(',');
        if (availableAddons.includes('curtain')) {
            addonsHost.innerHTML += `<div><label><input type="checkbox" id="addon_curtain"> Add Curtain (+${addonPrices.curtain} OMR/m²)</label></div>`;
        }
        if (availableAddons.includes('net')) {
            addonsHost.innerHTML += `<div><label for="addon_net_type">Add Net:</label><select id="addon_net_type"><option value="">-- None --</option><option value="door">Door (+${addonPrices.net.door} per 0.5m²)</option><option value="folding">Folding (+${addonPrices.net.folding} per 0.5m²)</option><option value="sliding">Sliding (+${addonPrices.net.sliding} per 0.5m²)</option></select></div>`;
        }
    }
    setDefaultDimensions();
}

function setDefaultDimensions() {
    const subVal = document.getElementById("subType").value;
    const data = findProductData(subVal);
    if (data && data.method === 'per_unit') {
        document.getElementById("height").value = data.std_h || 2.2;
        document.getElementById("width").value = data.std_w || 1.0;
    } else {
        document.getElementById("height").value = 1;
        document.getElementById("width").value = 1;
    }
}

function findProductData(productName) {
    for (const category in productData) {
        if (productData[category][productName]) {
            return productData[category][productName];
        }
    }
    return null;
}

function findProductByCode(code) {
    const upperCode = code.toUpperCase();
    const fullName = productCodes[upperCode];
    return fullName ? { name: fullName, data: findProductData(fullName) } : null;
}

function calculateItemPrice(item) {
    const data = item.data;
    if (!data) return { unitPrice: 0, totalPrice: 0 };
    const area = item.h * item.w;
    let basePrice = 0, sizePenalty = 0, addonCost = 0;

    if (data.method === 'per_unit') {
        basePrice = data.price || 0;
        const stdArea = (data.std_h || 0) * (data.std_w || 0);
        if (stdArea > 0 && area > stdArea) {
            sizePenalty = Math.ceil((area - stdArea) / 0.1) * 2;
        }
    } else {
        basePrice = area * (data.price || 0);
    }

    if (item.selectedAddons.curtain) {
        addonCost += area * addonPrices.curtain;
    }
    if (item.selectedAddons.netType && addonPrices.net[item.selectedAddons.netType]) {
        addonCost += (area * 0.5) * addonPrices.net[item.selectedAddons.netType];
    }

    const fixedCost = data.fixed_component_cost || 0;
    const specialCost = data.special === 'add_10' ? 10 : 0;
    const shippingCost = area * (data.cbm || 0) * SHIPPING_RATE;
    const unitPrice = basePrice + sizePenalty + fixedCost + specialCost + shippingCost + addonCost;
    return { unitPrice, totalPrice: unitPrice * item.qty };
}

function addItem(manualData = null) {
    let newItem;
    if (manualData) {
        newItem = {
            id: Date.now(),
            name: manualData.name,
            qty: manualData.qty,
            h: manualData.h,
            w: manualData.w,
            itemNotes: manualData.label || "",
            selectedAddons: {},
            data: manualData.data,
            isEditing: false
        };
    } else {
        const subVal = document.getElementById("subType").value;
        if (!subVal) { alert("Please select a sub-type."); return; }

        const data = findProductData(subVal);
        newItem = {
            id: Date.now(),
            name: subVal,
            qty: parseInt(document.getElementById("quantity").value) || 1,
            h: parseFloat(document.getElementById("height").value) || 1,
            w: parseFloat(document.getElementById("width").value) || 1,
            itemNotes: "",
            selectedAddons: {
                curtain: document.getElementById("addon_curtain")?.checked || false,
                netType: document.getElementById("addon_net_type")?.value || null
            },
            data: JSON.parse(JSON.stringify(data)),
            isEditing: false
        };
    }

    const prices = calculateItemPrice(newItem);
    newItem.unitPrice = prices.unitPrice;
    newItem.totalPrice = prices.totalPrice;
    resultsList.push(newItem);
    renderResults();
}

function processPastedText() {
    const text = document.getElementById("bulkAddText").value;
    const lines = text.split('\n');
    let addedCount = 0;
    let skippedCount = 0;

    lines.forEach(line => {
        line = line.trim();
        if (!line) return;

        const parts = line.split('-').map(p => p.trim());
        if (parts.length < 2) {
            skippedCount++;
            return;
        }

        const label = parts[0];
        const typeCode = parts[1];
        const h = parseFloat(parts[2]) || 1;
        const w = parseFloat(parts[3]) || 1;
        const qty = parseInt(parts[4]) || 1;

        const productInfo = findProductByCode(typeCode);
        if (productInfo) {
            addItem({ name: productInfo.name, h, w, qty, data: productInfo.data, label });
            addedCount++;
        } else {
            skippedCount++;
        }
    });
    alert(`${addedCount} items added successfully. ${skippedCount} lines were skipped due to incorrect format or unknown type code.`);
}


function deleteItem(id) {
    resultsList = resultsList.filter(item => item.id !== id);
    renderResults();
}

function clearAllResults() {
    resultsList = [];
    renderResults();
}

function enterEditMode(id) {
    resultsList.forEach(item => item.isEditing = (item.id === id));
    renderResults();
}

function cancelEdit(id) {
    const item = resultsList.find(i => i.id === id);
    if (item) {
        item.isEditing = false;
        renderResults();
    }
}

function saveItemEdit(id) {
    const item = resultsList.find(i => i.id === id);
    if (item) {
        item.name = document.getElementById(`edit-name-${id}`).value;
        item.qty = parseFloat(document.getElementById(`edit-qty-${id}`).value) || 0;
        item.h = parseFloat(document.getElementById(`edit-h-${id}`).value) || 0;
        item.w = parseFloat(document.getElementById(`edit-w-${id}`).value) || 0;
        item.itemNotes = document.getElementById(`edit-notes-${id}`).value;
        // Optionally, recalculate unitPrice and totalPrice based on edited h, w, qty
        // For simplicity, directly using input values for now
        item.unitPrice = parseFloat(document.getElementById(`edit-unitprice-${id}`).value) || 0;
        item.totalPrice = parseFloat(document.getElementById(`edit-totalprice-${id}`).value) || 0;
        item.isEditing = false;
    }
    renderResults();
}

function renderResults() {
    const container = document.getElementById("results");
    container.innerHTML = "";
    let subtotal = 0;

    resultsList.forEach(item => {
        subtotal += item.totalPrice;
        if (item.isEditing) {
            container.innerHTML += `
                <div class="result-item">
                    <div class="edit-form-grid">
                        <div><label>Name</label><input type="text" id="edit-name-${item.id}" value="${item.name}"></div>
                        <div><label>Qty</label><input type="number" id="edit-qty-${item.id}" value="${item.qty}"></div>
                        <div><label>Height</label><input type="number" step="0.01" id="edit-h-${item.id}" value="${item.h}"></div>
                        <div><label>Width</label><input type="number" step="0.01" id="edit-w-${item.id}" value="${item.w}"></div>
                        <div><label>Unit Price</label><input type="number" step="0.01" id="edit-unitprice-${item.id}" value="${item.unitPrice.toFixed(2)}"></div>
                        <div><label>Total Price</label><input type="number" step="0.01" id="edit-totalprice-${item.id}" value="${item.totalPrice.toFixed(2)}"></div>
                    </div>
                    <div style="margin-top: 15px;"><label>Item Notes</label><textarea id="edit-notes-${item.id}">${item.itemNotes}</textarea></div>
                    <button onclick="saveItemEdit(${item.id})" class="btn-success">✅ Save</button>
                    <button onclick="cancelEdit(${item.id})" class="btn-secondary">✖️ Cancel</button>
                </div>
            `;
        } else {
            container.innerHTML += `
                <div class="result-item">
                    <div class="item-header">
                        <h4>${item.itemNotes ? item.itemNotes + ' - ' : ''}${item.name} (H:${item.h}m x W:${item.w}m x Qty:${item.qty})</h4>
                        <div>
                            <button onclick="enterEditMode(${item.id})" class="btn-secondary">✏️ Edit</button>
                            <button onclick="deleteItem(${item.id})" class="btn-danger">🗑️ Delete</button>
                        </div>
                    </div>
                    <p>Unit Price: ${item.unitPrice.toFixed(2)} OMR</p>
                    <p>Total Price: ${item.totalPrice.toFixed(2)} OMR</p>
                </div>
            `;
        }
    });

    if (resultsList.length > 0) {
        container.innerHTML += `
            <div class="summary">
                <h3>Total Estimated Price: ${subtotal.toFixed(2)} OMR</h3>
            </div>
        `;
    }
}

function renderReferenceGuide() {
    const container = document.getElementById("referenceContainer");
    let html = `<details><summary>Product Code Reference Guide</summary><div style="max-height: 300px; overflow-y: auto;"><table class="reference-table"><thead><tr><th>Code</th><th>Product Name</th><th>Category</th></tr></thead><tbody>`;

    for (const code in productCodes) {
        const productName = productCodes[code];
        let categoryName = "N/A";
        for (const cat in productData) {
            if (productData[cat][productName]) {
                categoryName = cat;
                break;
            }
        }
        html += `<tr><td>${code}</td><td>${productName}</td><td>${categoryName}</td></tr>`;
    }

    html += `</tbody></table></div></details>`;
    container.innerHTML = html;
}

function saveAsWord() {
    const customerName = document.getElementById('customerName').value || "Customer";
    const customerPhone = document.getElementById('customerPhone').value || "N/A";
    const today = new Date().toLocaleDateString('en-GB');

    let content = `
        <h1 style="text-align: center;">Price Quotation</h1>
        <p><strong>Customer Name:</strong> ${customerName}</p>
        <p><strong>Customer Phone:</strong> ${customerPhone}</p>
        <p><strong>Date:</strong> ${today}</p>
        <hr/>
        <h2>Items:</h2>
        <table border="1" style="width:100%; border-collapse: collapse;">
            <thead>
                <tr style="background-color: #f2f2f2;">
                    <th style="padding: 8px; text-align: left;">Item #</th>
                    <th style="padding: 8px; text-align: left;">Description</th>
                    <th style="padding: 8px; text-align: left;">H (m)</th>
                    <th style="padding: 8px; text-align: left;">W (m)</th>
                    <th style="padding: 8px; text-align: left;">Qty</th>
                    <th style="padding: 8px; text-align: left;">Unit Price (OMR)</th>
                    <th style="padding: 8px; text-align: left;">Total Price (OMR)</th>
                </tr>
            </thead>
            <tbody>
    `;
    let totalOverallPrice = 0;
    resultsList.forEach((item, index) => {
        totalOverallPrice += item.totalPrice;
        content += `
            <tr>
                <td style="padding: 8px;">${index + 1}</td>
                <td style="padding: 8px;">${item.itemNotes ? item.itemNotes + ' - ' : ''}${item.name}</td>
                <td style="padding: 8px;">${item.h}</td>
                <td style="padding: 8px;">${item.w}</td>
                <td style="padding: 8px;">${item.qty}</td>
                <td style="padding: 8px;">${item.unitPrice.toFixed(2)}</td>
                <td style="padding: 8px;">${item.totalPrice.toFixed(2)}</td>
            </tr>
        `;
    });

    content += `
            </tbody>
        </table>
        <h3 style="text-align: right; margin-top: 20px;">Total Quotation: ${totalOverallPrice.toFixed(2)} OMR</h3>
        <p style="margin-top: 30px;">Thank you for your business!</p>
    `;

    const header = "<html xmlns:o='urn:schemas-microsoft-com:office:office' "+
                   "xmlns:w='urn:schemas-microsoft-com:office:word' "+
                   "xmlns='http://www.w3.org/TR/REC-html40'>"+
                   "<head><meta charset='utf-8'><title>Document</title></head><body>";
    const footer = "</body></html>";
    const sourceHTML = header + content + footer;

    const file = new Blob([sourceHTML], { type: 'application/msword' });
    const url = URL.createObjectURL(file);
    const a = document.createElement('a');
    a.href = url;
    a.download = `Price_Quotation_${customerName.replace(/\s/g, '_')}_${today}.doc`;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
}

document.addEventListener("DOMContentLoaded", initializeApp);
</script>
</body>
</html>
