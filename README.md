
# ARAR Collection 13 Scraper - Publications of the Institute of Arts of NAS RA

This repository contains a Python scraper designed to extract **metadata from the Pan-Armenian Digital Library (ARAR)**. The collection contains the publications of the Institute of Arts of NAS RA.

The project is part of **Open Data Armenia**, an initiative that aims to collect and document Armenian cultural heritage around the world.

---

## Open Data Armenia

Open Data Armenia is a digital humanities initiative focused on building structured datasets about Armenian cultural heritage preserved in institutions worldwide.

The initiative aims to:

- document Armenian heritage across global archives, libraries, and museums
- improve discoverability of Armenian collections
- support digital humanities research
- create reusable open datasets
- document Armenian cultural heritage preserved outside Armenia

Repositories in this initiative collect **metadata only** while original materials remain hosted by their custodial institutions.

---

## Data Source

Pan-Armenian Digital Library (ARAR)

https://arar.sci.am

Collection:

https://arar.sci.am/dlibra/results?q=&action=SimpleSearchAction&type=-6&p=0&qf1=collections:13

---

## What the Scraper Does

The script:

1. accesses ARAR collection pages  
2. retrieves item links  
3. visits each item page  
4. extracts structured metadata  
5. cleans metadata  
6. exports structured datasets  

The scraper collects **metadata only** and links back to the original records.

---

## Repository Structure

main.py  
arar_collection_13.csv  
arar_collection_13.jsonl  
README.md  
LICENSE  
requirements.txt  

---

## Installation

Clone the repository

git clone REPO_URL

Create virtual environment

python -m venv .venv

Activate environment

source .venv/bin/activate

Install dependencies

pip install -r requirements.txt

---

## Usage

Run the scraper

python main.py

The script exports

arar_collection_13.csv  
arar_collection_13.jsonl

---

## License

The **code in this repository** is released under the **MIT License**.

---

## Rights Notice

This repository is part of **Open Data Armenia**.

All copyrights to the original collection materials,
including books, manuscripts, images, scans, institutional descriptions,
and metadata records belong to **their respective owners and custodial institutions**.

This repository does **not claim ownership over the original materials**.

It only collects publicly available metadata for research and documentation purposes.

---

## Disclaimer

This project is an independent research effort and is not affiliated with ARAR unless explicitly stated.

---

## Author

Open Data Armenia
