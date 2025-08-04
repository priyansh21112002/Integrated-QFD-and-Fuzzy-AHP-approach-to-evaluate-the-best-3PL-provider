# 🚚 Strategic Logistics Outsourcing: QFD + Fuzzy AHP

A complete Python implementation of the integrated Quality Function Deployment (QFD) and Fuzzy Analytic Hierarchy Process (Fuzzy AHP) approach proposed in:

> **Ho, W., He, T., Lee, C.K.M., & Emrouznejad, A. (2012)**  
> *Strategic logistics outsourcing: An integrated QFD and fuzzy AHP approach*.  
> Expert Systems with Applications, 39(12), 10841–10850.  
> [DOI: 10.1016/j.eswa.2012.03.009](https://doi.org/10.1016/j.eswa.2012.03.009)

---

## 📌 Overview

This repository models the decision process of selecting the most suitable third-party logistics (3PL) provider by incorporating stakeholder requirements, evaluating factors, and fuzzy logic. The method is ideal for strategic sourcing in complex logistics environments.

### 🔧 Methodology

- **Fuzzy AHP** is used to derive:
  - Importance of stakeholder groups
  - Weightings between stakeholder requirements and evaluation criteria
  - Rankings of 3PL alternatives
- **QFD (House of Quality)** is used to:
  - Link stakeholder voice to logistics evaluation metrics
  - Propagate relative importance through multi-level mapping

---

## 🧠 Key Components

- `TFN`: Triangular fuzzy number class with arithmetic operations and defuzzification
- `FuzzyAHP`: Modular fuzzy AHP with consistency-preserving logic
- `qfd_propagate`: Hierarchical importance propagation
- Step-by-step implementation of the 13-step methodology from the paper

---

## 📈 Features

✅ Triangular fuzzy number support  
✅ Defuzzification using center of gravity  
✅ Stakeholder-to-requirement and requirement-to-factor mapping  
✅ Evaluation and ranking of 3PL providers  
✅ Fully customizable decision matrices  
✅ Clear CLI output for decision support


