# Migraine Prevention Landscape: Repurposed Drugs vs Targeted CGRP Therapies

## Overview

This project explores how the preventive migraine treatment landscape is shifting from older repurposed drugs toward newer targeted CGRP-pathway therapies.

The analysis compares seven preventive options:

**Older / repurposed preventive drugs**
- Amitriptyline
- Duloxetine
- Candesartan
- Pizotifen

**Newer / targeted preventive therapies**
- Atogepant
- Eptinezumab
- Erenumab

Rather than using a large pharmacovigilance dump, the project uses a **curated research-style comparison framework** built from official labels, EMA/NICE materials, and structured adverse-event category coding.

---

## Research Question

**How do older repurposed preventive migraine drugs differ from newer targeted CGRP therapies in adverse-event burden structure and clinical positioning?**

---

## Why this project

Preventive migraine treatment is no longer defined only by older broad-spectrum options such as antidepressants or antihypertensive drugs. In current practice, newer targeted agents are increasingly important, especially CGRP-pathway therapies.

This raises a more interesting question than simply asking which drug has “more side effects.”

The more useful question is:

- what **kind** of burden older drugs carry,
- what **kind** of burden newer drugs carry,
- and whether the move to targeted therapies changes the **shape** of tolerability burden rather than simply reducing it.

---

## Drug Shortlist

| Drug | Group | Class |
|---|---|---|
| Amitriptyline | Older | TCA |
| Duloxetine | Older | SNRI |
| Candesartan | Older | ARB |
| Pizotifen | Older | Anti-migraine preventive |
| Atogepant | Newer | CGRP receptor antagonist (gepant) |
| Eptinezumab | Newer | Anti-CGRP monoclonal antibody |
| Erenumab | Newer | CGRP receptor monoclonal antibody |

---

## Data Sources

This project uses a curated evidence bundle rather than a raw large-scale adverse-event reporting dataset.

Primary sources include:

- FDA drug labels
- EMA product information
- NICE guidance
- eMC / guideline documents

The source bundle was used to extract, standardize, and compare:

- therapeutic class
- mechanism summary
- administration route
- preventive role in migraine
- common adverse reactions

---

## Method

The project was built in three stages.

### 1. Curated drug table
A structured master table was created for all seven drugs, including:
- class
- mechanism
- route
- migraine-prevention role
- common adverse-effect summary
- old vs new treatment bucket
- migraine specificity level

### 2. AE category coding
To make the comparison more interpretable, raw adverse-effect descriptions were grouped into broader analytical categories:

- sedation / fatigue
- GI burden
- constipation
- weight / appetite effects
- dizziness / BP effects
- anticholinergic burden
- injection / infusion burden
- hypersensitivity

This is a **project-defined analytical framework** intended for structured comparison, not a formal clinical classification system.

### 3. Visual comparison
The coded data was then used to build compact comparative visuals:
- AE burden heatmap
- AE burden breadth chart
- group-level radar profile

---

## Featured Visualization

## Old vs New Preventive Drugs: Average AE Burden Profile

![Old vs New Preventive Drugs: Average AE Burden Profile](outputs/radar_old_vs_new_ae_profile.png)

This radar chart compares the **average adverse-event burden structure** of older preventive drugs and newer targeted therapies.

It shows that:

- **older drugs** carry broader burden across sedation, weight/appetite effects, dizziness/BP, and anticholinergic dimensions
- **newer targeted therapies** show a narrower but more treatment-format-specific profile, with stronger signal in injection/infusion and hypersensitivity-related dimensions
- **constipation** appears in both groups, making it one of the few burden dimensions shared across treatment generations

---

## Main Findings

### 1. Older drugs showed broader multi-category burden
Within this shortlist, **amitriptyline, duloxetine, and pizotifen** showed the widest burden spread across multiple AE categories.

Their profiles were not limited to one adverse-effect domain, but extended across:
- sedation
- appetite/weight effects
- constipation
- dizziness/BP
- anticholinergic burden

### 2. New targeted therapies showed narrower but more format-specific burden
**Atogepant, eptinezumab, and erenumab** appeared more migraine-specific and less broadly distributed across burden categories.

Their burden was concentrated more strongly in:
- constipation
- injection / infusion-related burden
- hypersensitivity-related burden

### 3. Burden does not disappear — it changes shape
The comparison suggests that the transition from older to newer migraine prevention is **not simply a shift from “more side effects” to “fewer side effects.”**

A better interpretation is:

- older drugs → broader, multi-domain burden
- newer drugs → narrower, more mechanism- and administration-specific burden

---

## Interpretation

This curated comparison supports a broader research narrative:

**modern preventive migraine therapy is shifting from general-purpose repurposed pharmacology toward targeted mechanism-based treatment.**

Older drugs remain clinically relevant and may still be useful in practice, but they tend to come with more diffuse tolerability burden. Newer therapies increase migraine specificity, yet introduce a different burden logic tied to route, treatment format, and class-specific safety patterns.

In that sense, the project highlights not just a therapeutic evolution, but a **change in the architecture of side-effect burden**.

---

## Repository Structure

```text
migraine-prevention-landscape/
├── data/
│   ├── raw/
│   │   ├── ema/
│   │   ├── nice/
│   │   ├── labels/
│   │   └── guidelines/
│   ├── interim/
│   └── processed/
├── notebooks/
│   ├── 01_data_collection_and_structuring.ipynb
│   ├── 02_safety_coding_and_visuals.ipynb
│   └── 03_findings_and_positioning.ipynb
├── outputs/
│   ├── heatmap_ae_burden.png
│   ├── bar_ae_burden_breadth.png
│   └── radar_old_vs_new_ae_profile.png
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Key Outputs

- curated drug master table
- adverse-event category mapping
- processed comparison table with AE flags
- AE burden heatmap
- AE burden breadth chart
- old vs new radar profile

## Tech Stack

- Python
- pandas
- numpy
- matplotlib
- Jupyter

## Limitations

This is a curated comparative project, not a causal clinical analysis and not a full pharmacovigilance signal detection study.

Important limitations include:

- small manually selected drug shortlist
- category-based simplification of adverse-event data
- no direct efficacy comparison
- no denominator-based exposure normalization
- no large-scale adverse-event report analysis

The project is therefore best interpreted as a research-style comparative landscape analysis.

## Next Steps

Possible extensions include:

- adding a regulatory / evidence timeline
- expanding the shortlist with additional preventive therapies
- adding a lightweight exploratory pharmacovigilance layer
- comparing treatment route and convenience more explicitly

## Author Note

This project was designed as a compact portfolio-style analysis at the intersection of:

- pharmaceutical analytics
- safety profiling
- research-style comparative visualization

Its goal is not to replace clinical decision-making, but to show how structured analytical methods can be applied to a real therapeutic landscape.