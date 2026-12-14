<div align="center">

# 🗺️ Map Entry Comparator

**Compare map entry counts across regions using screenshot-based OCR.**

![Python](https://img.shields.io/badge/Python-3.13%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square)
![Output](https://img.shields.io/badge/Export-CSV-218838?style=flat-square)

[Comparison tools](../) · [Application source](app.py)

</div>

---

## ✨ Features

| Capability | Description |
| :--- | :--- |
| Screenshot input | Upload or paste screenshots with Ctrl+V |
| OCR extraction | Read map names and entry counts using Tesseract |
| Regional comparison | Compare two regions with customizable labels |
| Summary | Total maps, exact matches, differences and items needing review |
| Validation | Flag missing maps and unclear OCR results |
| Export | Copy results or download CSV; clear and start again |

## ⚙️ Setup

**Requirements:** Windows, Python 3.13 or newer, Tesseract OCR, Git Bash or PowerShell.

### 01 · Create a virtual environment

Run from this tool's directory using Git Bash:

```bash
python -m venv .venv
source .venv/Scripts/activate
```

### 02 · Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install streamlit pytesseract pillow pandas st-img-pastebutton
```

### 03 · Configure Tesseract

Install Tesseract OCR for Windows and update `TESSERACT_PATH` in [app.py](app.py) to match your local installation. The source currently contains a machine-specific path.

Verify the installation using its executable path, or run the following if Tesseract is on your PATH:

```bash
tesseract --version
```

### 04 · Launch

```bash
python -m streamlit run app.py
```

Open [localhost:8501](http://localhost:8501).

## 🔄 Usage

1. Enter the base and comparison region names.
2. Upload or paste screenshots for each region.
3. Select **Read screenshots and compare**.
4. Review the summary and comparison table.
5. Copy the results or export a CSV.

```text
Delta = Base region entries - Other region entries
```

## 📊 Example results

Illustrative data:

| Map name | Base entries | Other entries | Delta | Status |
| :--- | ---: | ---: | ---: | :--- |
| product_map | 120 | 100 | 20 | ✅ Read clearly |

The result includes map name, both regional entry counts, delta and status.

> [!IMPORTANT]
> Missing data is not treated as zero. Missing maps remain blank, and low-confidence OCR results are flagged. Review all items marked **Need Review**.

## 📸 Screenshot guidelines

- Keep the Name and Entries columns visible.
- Use clear screenshots with consistent zoom.
- Avoid cutting off map names or counts.
- For long tables, capture multiple screenshots with overlapping rows.

## 🛑 Stop the application

Press Ctrl+C in the terminal, then run `deactivate` to leave the virtual environment.

Keep the local `.venv/` directory out of version control.

---

<div align="center">

Capture · Compare · Validate

</div>
