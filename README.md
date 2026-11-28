# Mutant Nation & Fit Foods — Open-Source Intelligence (OSINT) Investigation Vault

## 1. Purpose & Architecture
This repository is a structured, version-controlled **Open-Source Intelligence (OSINT) Vault** built for **Obsidian** (local graph editing) and **Quartz v4** (static web publishing via GitHub Pages). Every investigation file resides under `content/` with standardized YAML frontmatter so human researchers, static site generators, and automated search indexers can parse entities, court dockets, and physical artifacts without link rot.

## 2. Investigative Methodology: The EALT OSINT Framework
To maintain evidentiary rigor and prevent false-positive entity attribution, all dossiers in this vault follow the **Entity–Artifact–Litigation–Telemetry (EALT)** standard (adapted from Bellingcat's Open-Source Verification Guidelines and the NATO/Admiralty Source Grading Matrix):

1. **Entity Disambiguation & Corporate Mapping (`01_Entities/`):**
   * Maps exact legal names, general partners, holding companies, trademark numbers (CIPO/USPTO), regulatory facility licenses (Health Canada, CFIA, FDA), and beneficial owners/private equity sponsors.
   * Explicitly segregates unrelated same-name entities (e.g., distinguishing Port Coquitlam's *Fit Foods LP* from Ireland's *Fit Foods* ready-meal brand).
2. **Primary-Source Litigation & Regulatory Ledger (`02_Litigation_and_Filings/`):**
   * Logs exact court venues, docket numbers, 60-day statutory notice IDs, named plaintiff/defense law firms, cited SKUs, and Consent Judgment terms rather than relying on secondary summaries.
3. **Physical Artifact & Semiotic Forensics (`03_Artifacts/`):**
   * Documents physical merchandise, limited-edition runs, textile/embroidery markings, slogans, and release dates alongside locally archived visual media (`content/assets/`).
4. **Source Reliability & Information Credibility Grading:**
   * **A1 (Verified Primary Record):** Court complaints, Consent Judgments, CIPO/USPTO filings, Health Canada/CFIA licenses.
   * **B2 (Corroborated Commercial/News Record):** Audited press releases (CNW/Newswire), trade press (*Stack3d*, *Just Food*).
   * **C3 (Secondary / Resale / Community Observation):** Secondary marketplace listings, unverified production estimates.

## 3. Directory Tree
```text
Mutant_Nation_Investigation_Vault/
├── README.md                                  <-- Methodology & Quartz/Git guide
└── content/
    ├── index.md                               <-- Quartz web portal home page
    ├── assets/                                <-- Locally archived entity & artifact images
    ├── 01_Entities/
    │   └── Mutant_Nation_Fit_Foods_Dossier.md <-- Corporate structure, executives & PE owners
    ├── 02_Litigation_and_Filings/
    │   └── Prop65_and_IP_Litigation_Ledger.md <-- Law firms, Prop 65 dockets, FDA labelling & IP suits
    └── 03_Artifacts/
        └── LHB_Red_Leisure_Bag_Audit.md       <-- Forensic audit of the 2018 LHB Red Gym Bag
cd ~ && git clone https://github.com/jackyzha0/quartz.git mutant-nation-quartz && cd mutant-nation-quartz
npm install

# Copy your investigation vault content & assets into Quartz's content folder
rm -rf content/*
cp -r ~/Mutant_Nation_Investigation_Vault/content/* content/

# Build and start the local Quartz web server
npx quartz build --serve
cd ~/mutant-nation-quartz
mkdir -p .github/workflows
cat << 'EOF' > .github/workflows/deploy.yml
name: Deploy Quartz site to GitHub Pages
on:
  push:
    branches: [v4, main]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  build:
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npx quartz build
      - uses: actions/upload-pages-artifact@v3
        with:
          path: public
  deploy:
    needs: build
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
