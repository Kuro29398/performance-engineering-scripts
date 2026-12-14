<div align="center">

# ⚡ Performance Engineering Toolkit

**Practical tools for JVM diagnostics, reliability engineering and configuration validation.**

![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![JVM](https://img.shields.io/badge/JVM-Diagnostics-E76F00?style=flat-square)

[Tool catalog](#-tool-catalog) · [Quick start](#-quick-start) · [Operational notes](#-operational-notes)

</div>

---

## 🧰 Tool catalog

| Tool | What it does | Technology |
| :--- | :--- | :--- |
| [Thread Dump Collector](thread-dumps/multi_pid_threaddump.sh) | Collects repeated JVM thread dumps, CPU snapshots and process details across multiple PIDs. | Bash · JDK |
| [Heap Dump Collector](heapdump/heapdump.sh) | Captures a JVM heap dump for memory troubleshooting. | Bash · jcmd |
| [Map Entry Comparator](Comparison%20Tools/Map-Entry%20Count/) | Compares entry counts across regions using screenshot OCR and exports results as CSV. | Python · Streamlit · Tesseract |
| [YAML Comparator](Comparison%20Tools/YAML%20Comparator/) | Identifies changed, missing and added configuration values across environments. | Configuration comparison |

## 🚀 Quick start

```bash
git clone https://github.com/Kuro29398/performance-engineering-scripts.git
cd performance-engineering-scripts
```

### 01 · Thread dump collection

Collect five dumps for two JVMs, with a ten-second interval.

```bash
cd thread-dumps
chmod +x multi_pid_threaddump.sh
./multi_pid_threaddump.sh -p "1234 5678" -c 5 -i 10
```

| Option | Purpose |
| :--- | :--- |
| `-a` | Automatically discover Java PIDs |
| `-c` | Number of collection rounds |
| `-i` | Interval in seconds |
| `-z` | Compress collected files |

Outputs include timestamped thread dumps, CPU snapshots, process details and a collection summary. Requires Bash, standard Linux utilities and `jcmd` or `jstack`. The current script file includes Markdown fences; remove the opening and closing fences before running it.

### 02 · Heap dump collection

From the repository root:

```bash
cd heapdump
chmod +x heapdump.sh
./heapdump.sh 12345 /tmp
```

Requires `jcmd`. The output is a timestamped `.hprof` file. The default output directory is `/tmp`.

### 03 · Comparison tools

See the [comparison tools catalog](Comparison%20Tools/) for setup, supported inputs and usage instructions.

## 📂 Repository layout

```text
performance-engineering-scripts/
├── thread-dumps/
│   └── multi_pid_threaddump.sh
├── heapdump/
│   └── heapdump.sh
└── Comparison Tools/
    ├── Map-Entry Count/
    └── YAML Comparator/
```

## 🛡️ Operational notes

- Verify the target PID, permissions and available disk space before collecting diagnostic data.
- Heap dumps can consume significant storage and impact a running JVM; use approved maintenance procedures.
- Diagnostic output and configuration files may contain sensitive data. Review and sanitize before sharing.
- Review OCR results flagged as unclear or missing before relying on comparisons.

---

<div align="center">

Built for practical troubleshooting and continuous learning.

</div>
