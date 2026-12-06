# Procyberian Systems Distribution (PSD) — Founding Guide

## Part 1: Manifesto and Philosophy (WE)
**Procyberian Systems Distribution (PSD)** is a holistic computing initiative combining modernized **UNIX principles** and materialist engineering pragmatism with the African philosophy of **Ubuntu ("I am because we are")**.

* **We are a community for other communities, we are a company for other companies:** We build software not merely for isolated profit, but to empower all open-source communities, Linux distributions, educational initiatives, and proprietary vendors through mutual aid.
* **Democratic, Non-Hierarchical Governance:** While holding no formal political affiliation, PSD operates in practice through collectivist solidarity, 100% transparency, and zero privileged offices.

---

## Part 2: Base Repository Architecture (BASE)
At its foundational stage, PSD divides its software repositories into two clear layers to preserve philosophical and legal clarity:

| Repository Layer | Licensing & Ownership | Scope |
| :--- | :--- | :--- |
| **`free`** | 100% Free / Open Source | Core system, GCC toolchain, GNOME components, and all software that the community can freely modify and redistribute. |
| **`non-free`** | Proprietary / Closed Source | Linux kernel firmware blobs, proprietary hardware drivers, closed-source frameworks/libraries, commercial apps, and cloud/internet services. |

* **One-Way Dependency Rule:** No package in the `free` repository may depend on any component in the `non-free` repository.

---

## Part 3: Technical Principles and Dependency Policies (POLICIES)
* **GCC-Centric Minimal Core:** The entire base system is designed to be self-hosting and compiled cleanly with the GCC toolchain.
* **Near-Zero Dependencies:** Every commit aims to reduce external dependencies using static linking and isolated (hermetic) build recipes.
* **Decoupled Targets (`core-base` & `core-desktop`):** The pure C/GCC base OS (`core-base`) is cleanly separated from the GNOME graphical stack (`core-desktop`) to ensure minimal footprints across servers and workstations.
* **Atomic Delivery:** Packages built per commit are verified via content-addressed binary caches and deployed atomically.

---

## Part 4: Code of Conduct (COC)
* All contributors share equal standing with zero privileged hierarchy.
* Constructive, materialist, and supportive communication is mandatory.
* Security vulnerabilities must be disclosed privately to `abuse@qbnetworks.xyz`.
