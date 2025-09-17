# Ayurveda Prakriti Questionnaire

This is a simple web-based questionnaire that estimates your Prakriti (Vata / Pitta / Kapha) based on 18 short questions.  
It also stores responses directly into **Google Sheets** using a Google Apps Script backend.

---

## 🚀 Features
- 18-question Ayurveda Prakriti test
- Beautiful UI with HTML + CSS
- Generates a quick report with progress bars & interpretation
- Saves responses automatically to Google Sheets

---

## 📂 Project Structure
```
index.html   -> Main form & layout
styles.css   -> Styling (modern responsive design)
script.js    -> Handles scoring, report, and Google Sheets integration
```

---

## 🔗 Setup Instructions

### 1. Create a Google Sheet
1. Go to [Google Sheets](https://sheets.google.com/) → Create a new sheet.
2. Name it e.g. `Prakriti Responses`.

### 2. Add Apps Script
1. In the sheet → **Extensions → Apps Script**.
2. Paste this code:

```javascript
function doPost(e) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  const data = JSON.parse(e.postData.contents);

  const headers = [
    "Timestamp", "Name", "DOB", "Gender",
    ...Array.from({ length: 18 }, (_, i) => "Q" + (i + 1)),
    "Vata", "Pitta", "Kapha", "Primary", "Secondary"
  ];

  if (sheet.getLastRow() === 0) {
    sheet.appendRow(headers);
  }

  const row = [
    new Date(),
    data.name || "",
    data.dob || "",
    data.gender || "",
    ...data.answers,
    data.v,
    data.p,
    data.k,
    data.primary,
    data.secondary
  ];

  sheet.appendRow(row);

  return ContentService
    .createTextOutput(JSON.stringify({ status: "success" }))
    .setMimeType(ContentService.MimeType.JSON);
}
```

3. Save → **Deploy → New Deployment** → Type = **Web app**.  
4. Set **Who has access = Anyone**.  
5. Copy the Web App URL.

### 3. Connect Your Webpage
- In `script.js`, update the line:

```javascript
const url = "YOUR_WEB_APP_URL";
```

with your actual Web App URL.

### 4. Host on GitHub Pages
1. Upload these files (`index.html`, `styles.css`, `script.js`) to a new GitHub repository.  
2. In repo settings → Pages → Enable GitHub Pages from `main` branch `/root`.  
3. Open your site at: `https://your-username.github.io/repository-name/`.

---

## 🧘 Notes
- This tool is for **educational purposes only**.  
- For medical guidance, always consult a qualified Ayurvedic practitioner.
