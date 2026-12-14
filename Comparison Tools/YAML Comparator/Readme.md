<div align="center">

# ⚙️ YAML Configuration Comparator

**Validate configuration differences between production and performance environments.**

![YAML](https://img.shields.io/badge/YAML-Configuration-CB171E?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square)
![Output](https://img.shields.io/badge/Export-CSV-218838?style=flat-square)

[Comparison tools](../) · [Download tool ZIP](YAML_Config_Compare_Tool.zip)

</div>

---

## ✨ Features

| Capability | Description |
| :--- | :--- |
| Delta Only | Show configuration differences |
| Full Validation | Include unchanged values |
| Quick and Custom Filters | Search relevant settings, including values such as JAVA_OPTS |
| Detailed comparison | Inspect complete baseline and comparison values |
| CSV export | Save comparison results for review |

## 📊 Result categories

| Status | Meaning |
| :--- | :--- |
| 🟠 Value Changed | Key exists in both files but values differ |
| 🔴 Missing in PERF | Baseline key is absent in the comparison file |
| 🟢 Added in PERF | Key exists only in the comparison file |
| ⚪ Same | Values match (Full Validation) |

## 🚀 Getting started

1. Download and extract [YAML_Config_Compare_Tool.zip](YAML_Config_Compare_Tool.zip).
2. Open the extracted folder.
3. Launch `Start_YAML_Compare_V5.bat` (as named in the existing tool instructions).
4. Select the production file under **PROD (Baseline)**.
5. Select the corresponding performance file under **PERF**.
6. Click **Compare**.
7. Select Delta Only or Full Validation.
8. Apply filters or inspect individual results as needed.
9. Export the results to CSV.

## 📂 Inputs

```text
PROD configuration  → PROD (Baseline)
PERF configuration  → PERF
```

Use two corresponding YAML or configuration files. Example filter terms: `cassandra`, `parallel`, `java`, `memory`.

> [!NOTE]
> Review differences before applying any configuration changes. Use sanitized input files and avoid exposing credentials or secrets in exported reports.

---

<div align="center">

Compare · Inspect · Validate

</div>
