# BankShield_AI
# 🛡️ BankShield AI
### Bank Lookalike Domain Early Warning System

## 📌 About the Project

BankShield AI is a Python-based web application designed to identify potentially suspicious banking lookalike domains.

Cybercriminals may create fake websites with domain names similar to genuine banking websites to deceive users. BankShield AI analyzes website URLs and provides early warnings by identifying suspicious domain patterns.

## 🎯 Objectives

- Identify potentially fake banking domains.
- Compare entered URLs with official bank domain references.
- Detect suspicious spelling variations and misleading subdomains.
- Identify unusual Unicode characters.
- Generate risk scores and classifications.
- Help users recognize potentially suspicious banking links.

## ⚙️ Key Features

- **URL Scanning:** Analyze user-entered website URLs.
- **Official Domain Matching:** Compare domains with configured official bank domains.
- **Lookalike Detection:** Identify suspicious domain similarities.
- **Unicode Detection:** Detect unusual characters in domain names.
- **Risk Scoring:** Assign numerical risk scores.
- **Risk Classification:** Categorize domains into Safe Match, Suspicious, High Risk, and Unverified.
- **Scan History:** Maintain a record of scanned URLs.
- **CSV Reports:** Download scan results for future reference.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Gradio | Interactive web interface |
| Pandas | Data processing and CSV reports |
| RapidFuzz | Domain similarity checking |
| tldextract | Domain extraction |
| Matplotlib | Data visualization |

## 🔄 Project Workflow

1. User enters a website URL.
2. The system extracts the domain name.
3. The domain is compared with the official bank reference dataset.
4. Suspicious patterns and Unicode characters are analyzed.
5. A risk score is generated.
6. The dashboard displays the classification and explanation.
7. Users can view scan history and download CSV reports.

## 🚦 Risk Classification

| Classification | Description |
|---|---|
| Safe Match | Matches a configured official bank domain |
| Suspicious | Contains warning indicators |
| High Risk | Contains strong suspicious patterns |
| Unverified | No strong match or suspicious pattern identified |

**Note:** Safe Match does not guarantee that an entire website is safe. Unverified does not mean that a website is malicious.

## 🧪 Testing and Results

The prototype was tested using 16 manually labelled domain examples:

- 8 genuine configured bank domains.
- 5 illustrative suspicious lookalike domains.
- 3 unrelated domains.

The system correctly classified all 16 examples, achieving 100% accuracy on this controlled test dataset.

This result does not represent real-world phishing detection accuracy.

## 💻 Installation

Install the required Python libraries:

```bash
pip install gradio pandas rapidfuzz tldextract matplotlib
```

Open the project notebook in Google Colab and execute the code cells in order.

## 🚀 Project Status

**Functional Working Prototype**

The current version provides URL analysis, risk classification, scan history, and CSV report generation.

## 🔮 Future Enhancements

- Integration with live phishing intelligence feeds.
- Machine learning-based detection.
- Browser extension for real-time warnings.
- Expansion of the official bank domain database.
- Improved detection using larger real-world datasets.

## ⚠️ Limitations

- Uses a limited reference dataset of official bank domains.
- False positives and false negatives are possible.
- Does not block suspicious websites.
- Does not provide continuous browser protection.
- Does not guarantee website safety.


## 🎓 Project Purpose

BankShield AI aims to improve awareness of suspicious banking domains and help users make safer decisions before trusting website links.

---

**Developed as a student project.**

🛡️ BankShield AI – Helping users identify suspicious banking domains.
