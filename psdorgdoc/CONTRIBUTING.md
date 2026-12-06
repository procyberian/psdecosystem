# Contributing to Procyberian Systems Distribution (PSD)

We welcome contributions from individuals, communities, and organizations across the globe. In line with our philosophy (*"We are a community for other communities, we are a company for other companies"*), every contribution is reviewed transparently and on technical merit.

---

## 1. Code Submission Workflow
1. **Repository Target:** Verify whether your change belongs to `free` (100% FOSS) or `non-free` (proprietary drivers, firmware, libraries, or external service connectors).
2. **Fork & Branch:** Create a topic branch from the latest `main` branch (`git checkout -b fix/component-issue` or `feat/package-name`).
3. **Minimal Dependencies:** Ensure your code or package recipe introduces zero unnecessary external dependencies and compiles cleanly with the PSD **GCC toolchain**.

---

## 2. Patch Format & Commit Standards
PSD accepts contributions via pull/merge requests as well as standard email patches (`git format-patch` / `git send-email`).

* **Atomic Commits:** Each commit must represent a single logical change. Do not mix formatting changes with functional modifications.
* **Commit Message Format:**
  ```text
  subsystem: concise summary in imperative mood (max 50 chars)

  Detailed explanation of why this change is needed, what problem it
  solves, and how it reduces dependencies or improves system behavior.

  Signed-off-by: Full Name <email@domain.com>
  ```
* **Developer Certificate of Origin (DCO):** Every commit **must** include a `Signed-off-by` line certifying that you have the right to submit the code under the target repository's license.

---

## 3. Cryptographic Commit Signing (Mandatory)
To guarantee 100% supply-chain integrity and transparency, **all commits and tags must be cryptographically signed** using OpenPGP (GPG) or SSH keys.

* Configure Git to sign all commits automatically:
  ```bash
  git config --global commit.gpgsign true
  git config --global tag.gpgSign true
  git config --global user.signingkey <YOUR_KEY_ID>
  ```
* Unsigned commits will be automatically rejected by our CI/CD pipeline.

---

## 4. Build & Hermetic Testing Requirements
Before submitting a patch or pull request:
1. **Hermetic Build Check:** Build the package inside a clean PSD chroot/container environment where only explicitly declared recipe dependencies exist (preventing automagic linking).
2. **Compiler Flags:** Verify that the build succeeds with strict GCC warnings enabled (`-Wall -Wextra -Werror` where applicable) without relying on non-standard compiler extensions.
3. **One-Way Dependency Verification:** Run the repository audit script to confirm that no `free` package links against any `non-free` library or header.
4. **Runtime Verification:** Boot or test the resulting artifact in an isolated VM/container and include test logs in your patch description.
