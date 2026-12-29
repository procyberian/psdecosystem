# PSD Ecosystem Documentation

This repository collects project, software, infrastructure, and licensing
documents related to the PSD Ecosystem. It currently consists primarily of
PDF publications, with a small number of editable ODT documents, a PPTX
presentation, and a plain-text proposal. The [Turkish README](<README.tr.md>)
is also available.
This edition uses American English with a light, conversational New York feel:
plainspoken and direct, never dressed up in forced slang.

## Document Library

### PSD Ecosystem and GNU/Linux

- [PSD Ecosystem, document 1](<ecosystem/PSD_Ecosystem.pdf>)
- [PSD Ecosystem, document 2](<ecosystem/PSD_Ecosystem2.pdf>)
- [PSD Ecosystem, document 3](<ecosystem/PSD_Ecosystem3.pdf>)
- [What Is PSD?](<ecosystem/psdnedir.pdf>)
- [Civilian PSD GNU/Linux Copyleft](<ecosystem/psdgnulinux_sivil_copyleft.pdf>)
- [Companies that modify the Linux kernel and why (Turkish)](<ecosystem/linux_kernel_modifikasyonlari.pdf>)
- [Well-known software manifestos (Turkish)](<ecosystem/Yazılım Dünyasının Bilinen Manifestoları.md>): a survey of Agile, the Unix philosophy, GNU, The Cathedral and the Bazaar, Reactive, DevOps and CAMS, Software Craftsmanship, The Conscience of a Hacker, No Silver Bullet, and Cluetrain, plus a suggested top-five reading list.
- [Office software release strategy (Turkish)](<ecosystem/Ofis Yazılımı Sürüm Stratejisi.pdf>): a staged release model from dogfooding and pilot institutions through beta, release candidates, and stable LTS releases, with Microsoft 365-style canary, insider, current, enterprise, and LTSC channels.
- [GNU/Linux distribution repository and architecture policies (Turkish)](<ecosystem/policies.pdf>): Debian's main, contrib, non-free, and non-free-firmware categories, the Debian and Ubuntu repository models, a hybrid core, community, and third-party governance structure, and a GCC-focused GNOME distribution architecture with near-zero dependencies.
- [Base repository architecture and license policy (Turkish)](<ecosystem/base.pdf>): an initial two-tier free and non-free repository model, one-way dependency rules, strategic advantages, and a path to splitting into core, community, firmware, and commercial branches as the distribution grows.

### Software Development and Open Source

- [Software development and open-source roadmap (Turkish)](<development/openfirst.pdf>): a guide from core practices to shipping your own product and gaining visibility in open source, covering deliberate practice, code review, pair programming, system design, test-driven development, open-core and MVP strategy, good first issues, documentation, and building in public.
- [Valgrind code quality and architecture analysis (Turkish)](<development/valgrind_kod_kalitesi.pdf>): a systems-programming review of Valgrind's self-contained design, VEX intermediate representation, and dynamic binary instrumentation, plus its coding standards, regression testing, thread serialization limits, and the shift toward compiler sanitizers.
- [Assembly, C, and C++ comparison and an AGPLv3-or-later package manager architecture (Turkish)](<development/assembly_c_cpp_ve_paket_yoneticisi.pdf>): a two-part systems paper comparing Assembly, C, and C++ across abstraction, portability, memory management, compilation, and use cases, then designing a self-hosting C/C++ package manager built on the GNU Toolchain with source builds, isolated chroot/namespace builds, cross-compilation, SPDX license enforcement, automatic source bundling for AGPLv3-or-later compliance, ELF/ABI checks, and atomic rollback.

### User Interfaces and Development

- [PSD TUI](<interfaces/psdtui.pdf>) and [PSD TUI, document 2](<interfaces/psdtui2.pdf>)
- [C++ Kernel](<kernel/cppkernel.pdf>)
- [Kernel Programming 101](<kernel/kernel_programming_101.pdf>)
- [UEFI bootloader design with a graphical interface and Scheme support (Turkish)](<kernel/bootloader.pdf>): an architecture and starter-code guide for a UEFI bootloader with a Windows Boot Manager-style GUI, an interactive recovery REPL, embedded s7 Scheme, and NixOS/Guix-style generation management with rollback.
- [GTK4, Phosh, C/C++/assembly, and Guile Scheme on ARM embedded systems (Turkish)](<gtk/gnome_phosh.pdf>): a full-stack architecture analysis for Debian GNU/Linux on ARM, covering Phosh and GTK4/libadwaita interfaces, GNU Assembler and C/C++ system layers, embedded Guile REPL live scripting, and Emacs/Geiser tooling.
- [Polyglot GTK4 and Debian application architecture (Turkish)](<gtk/polyglot_gtk_mimari.pdf>): a universal desktop, server, and Phosh mobile architecture that treats GTK as a presentation layer, with GObject Introspection bindings across systems and scripting languages, C ABI, D-Bus, and socket bridges, and one codebase for desktop, mobile, and headless servers.
- [Framework-based AI versus OS-integrated AI (Turkish)](<kernel/work.pdf>)
- [Linux and GNU developers: forking the Linux kernel and licensing (Turkish)](<kernel/linuxgnudevelopers.pdf>)
- [Can I Write Userspace Drivers with C++ for Hurd?](<kernel/C++ Can I write userspace drivers with C++ for hurd.pdf>)
- [Hurd](<kernel/hurd.pdf>)
- [Linux and C++](<kernel/linuxcpp.pdf>)
- [Memory Management with C++](<kernel/memcpp.pdf>)
- [Linux kernel security learning roadmap: from kernel development to responsible research (Turkish)](<kernel/psdexploit.pdf>) ([editable ODT](<kernel/psdexploit.odt>))
- [Network Subsystem for Linux](<networking/network subsystem for linux.pdf>)
- [Federated text-based chat network architecture and IRC automation guide (English)](<networking/federated-irc-architecture-guide.pdf>)
- [Private Matrix and Element deployment guide (English)](<networking/matrix.pdf>): covers server isolation, client customization, LDAP and Active Directory integration, and multiplatform clients.
- [matrix-rust-sdk presentation (English)](<networking/matrix_rust_sdk_nyc_presentation.pptx>): a presentation on the SDK's architecture, encryption, async bot example, operations, and cross-platform use.
- [The evolution of the Internet, network engineering, and the GNU Emacs ecosystem (Turkish)](<networking/evo.pdf>): traces the history of the Internet and network engineering, how network stacks are coded across BSD, macOS, Linux, and Windows, and the parallel evolution of GNU Emacs.
- [Unix Development](<unix/unixdev.pdf>) ([editable ODT](<unix/unixdev.odt>))

### Lisp and Shell Languages

- [QShell repository exploration guide (Turkish)](<lisp/bu depoda dikkat etmem gereken yerler nelerdir qsh.pdf>) ([Markdown](<lisp/bu depoda dikkat etmem gereken yerler nelerdir qsh.md>)): an overview of the Guile-based architecture and areas to examine when developing QShell for system scripting.
- [If software is eating the world, Emacs manages the software (Turkish)](<lisp/gnuemacs.pdf>): a technology-philosophy essay that connects human needs, computers, software, Emacs, and Emacs Lisp in a four-link argument.
- [QShell Lisp DSL architecture and design guide (Turkish)](<lisp/qshell_lisp.pdf>): a design guide for a Lisp-based DSL for system and configuration management, covering embedded versus standalone interpreters, a GNU Guile example, C/C++ interpreter components, sandboxing, atomic updates, and static zero-dependency packaging.
- [GNU Emacs ecosystem and Visual Studio Enterprise comparison (Turkish)](<lisp/gnuemacs01.pdf>): a technical comparison for GNU Assembler, C, and C++ systems programming, with practical guidance on building a game engine on Ubuntu with an open-source toolchain.

### Distribution Planning

- [PSD repository assessment and architecture outlook (Turkish)](<distributions/bu depoda dikkat etmem gereken yerler nelerdir qsh 1.pdf>) ([Markdown](<distributions/bu depoda dikkat etmem gereken yerler nelerdir qsh 1.md>)): an assessment of the repository as design documentation, the envisioned Kernel, UMFS, Guile, and QShell layering, and suggested priorities.
- [Git platform release workflows, APIs, and open-source status (Turkish)](<distributions/release_tools.pdf>): an overview of release processes on GitHub, GitLab, Forgejo, and Codeberg, the APIs used by CLI tools, platform licensing, and OpenAPI specifications.

### MassForge

- [Git and CI/CD platform architecture design (Turkish)](<massforge/git_platform_mimari_tasarimi.pdf>) ([Markdown](<massforge/git_platform_mimari_tasarimi.md>)): an architecture roadmap for a high-performance Git and CI/CD platform using C/C++ and GNU Assembler, covering the core, storage, CI/CD engine, web stack, and scaling.
- [Forgejo registration approval and administrator notification settings (Turkish)](<massforge/forgejo-kayit-onay-ayarlari.pdf>): a guide to configuring registration approval and email notifications, restarting Forgejo, and testing mail delivery.
- [Forgejo and Woodpecker CI infrastructure and budget plan (Turkish)](<massforge/forgejo_infrastructure.pdf>): a proposed multi-architecture build and hardware testing infrastructure, with hardware, data center capacity, and cost estimates.
- [MassForge architecture assessment: the "Centrum & Next" global federation model (Turkish)](<massforge/massforge.pdf>) ([plain text](<massforge/massforge.txt>)): an assessment of single-domain versus independent-domain federation, ActivityPub and ForgeFed links, geographic layers, and petabyte-scale redundancy.
- [MassForge project details: technical architecture, migration, and licensing (Turkish)](<massforge/massforgedetails.pdf>): covers AGPL-3.0-or-later license compatibility with Forgejo and Woodpecker CI, the Strangler Fig transition, the monorepo layout, and clean-room rewrite rules.
- [MassForge architecture and federation management summary (Turkish)](<massforge/massforge_mimarisi_ozeti.pdf>): a summary report on the C/C++23 and GNU Assembler transition, the "Centrum & Next" layers, the technology stack, and Forgejo and Woodpecker CI migration.
- [Git hosting platforms and infrastructure guide (Turkish)](<massforge/gitservers.pdf>): a wide-ranging guide to cloud, self-hosted, P2P, federated, Tor/I2P, mailing-list, and low-level Git hosting approaches.
- [Automatically deleting pull request branches after merge (English)](<massforge/pullrequestdeletebranch.pdf>): compares the available settings and workarounds on GitHub, GitLab, Azure DevOps, and Bitbucket.
- [MassForge and the future of an independent Git ecosystem (Turkish video)](<massforge/MassForge_ve_Bağımsız_Git_Ekosisteminin_Geleceği.mp4>): a video discussion of the MassForge vision and an independent Git ecosystem.
- [Git forge and instance comparison guide (English)](<massforge/forgejos.pdf>): compares Forgejo with SourceHut, then reviews the Codeberg, Disroot Git, and Masscollabs hosted Forgejo instances in terms of governance, privacy, scale, and CI/CD.

### Amassivus

- [10-Location Data Center Budget (Turkish)](<amassivus/On Lokasyonlu Veri Merkezi Bütçesi.pdf>) ([Markdown](<amassivus/On Lokasyonlu Veri Merkezi Bütçesi.md>)): a pre-feasibility plan for QB Networks to build 10 greenfield data centers around the world, assuming about 1 MW of IT capacity per site, 600 physical servers, and a 300-person operating team. It covers the six hosted service groups, candidate locations, redundant power and cooling, a 3-2-1 backup design, a staged Proxmox to OpenStack to custom cloud path, a five-phase rollout, and a cautious $300-600 million investment range.
- [10-Location Data Center Budget, Part 1: Ten-Year Plan (Turkish)](<amassivus/On Lokasyonlu Veri Merkezi Bütçesi 1.pdf>) ([Markdown](<amassivus/On Lokasyonlu Veri Merkezi Bütçesi 1.md>)): a 2027-2036 budget model built on the same 10-site, 600-server, 300-person baseline, covering $220 million in initial CAPEX, $62.26 million in first-year OPEX, hardware refreshes in years 5 and 8, and a 15% risk reserve, for roughly $1.14 billion total. It also lists what the model leaves out, including taxes, financing costs, large GPU clusters, and an international telecom backbone.

### Service and Reliability Engineering

- [Mission-critical service manifesto (English)](<serve/mission_critical_service_manifesto.pdf>) ([Markdown](<serve/mission_critical_service_manifesto.md>)): engineering principles for coding as a service to humanity, 24/7/365 reliability, zero single points of failure, defensive engineering, observability, and rapid recovery.
- [Manifesto for service to humanity (Turkish)](<serve/insanliga_hizmet_manifestosu.pdf>) ([Markdown](<serve/insanliga_hizmet_manifestosu.md>)): the Turkish-language edition of the same manifesto, centered on service, trust, and excellence in mission-critical and life-critical systems.

### Community, Organizations, and Services

- [KamuNet](<networking/kamunet.pdf>)
- [DAO](<organizations/dao.pdf>) ([editable ODT](<organizations/dao.odt>))
- [QB Networks startup proposal](<organizations/qbnetworks_startup.pdf>) ([editable ODT](<organizations/qbnetworks_startup.odt>); [plain text](<organizations/qbnetworks_startup.txt>))
- [Serebral](<organizations/serebral.pdf>)
- [MassCollabs services](<organizations/mass.tr.pdf>)
- [Open-source and outsourcing partnership growth strategy (Turkish)](<organizations/partnersecosystem.pdf>) ([Markdown](<organizations/partnersecosystem.md>)): a partner-led growth paper on a lean core team, alliances with commercial technology vendors and open-source foundations, sector verticals, and the risks of lock-in, quality, and revenue sharing.

### PSD Organization and Governance

- [PSD founding guide (English)](<psdorgdoc/PSD_EN.md>) ([PDF](<psdorgdoc/psd_en.pdf>); [Turkish Markdown](<psdorgdoc/PSD_TR.md>), [PDF](<psdorgdoc/psd_tr.pdf>); [full integrated Turkish guide](<psdorgdoc/psd.pdf>)): the manifesto, free and non-free repository architecture, GCC-centric dependency policies, and the code of conduct in one place.
- [PSD philosophical and structural manifesto (Turkish)](<psdorgdoc/we.pdf>): the four pillars of materialist and pragmatic UNIX engineering, Ubuntu philosophy and mutual aid, egalitarian and transparent governance, and an open-source business model.
- [Code of Conduct (English)](<psdorgdoc/COC_EN.md>) ([PDF](<psdorgdoc/coc_en.pdf>); [Turkish Markdown](<psdorgdoc/COC_TR.md>), [PDF](<psdorgdoc/coc_tr.pdf>); [full Turkish version](<psdorgdoc/coc.pdf>)): Ubuntu and mutual aid, non-hierarchical governance, materialist communication, unacceptable behavior, license compliance, and responsible disclosure.
- [Contributing guide (English)](<psdorgdoc/CONTRIBUTING.md>) ([PDF](<psdorgdoc/contributing.pdf>)): repository targeting, branch and commit standards, the Developer Certificate of Origin, mandatory cryptographic signing, and hermetic build checks.
- [Security policy (English)](<psdorgdoc/SECURITY.md>) ([PDF](<psdorgdoc/security.pdf>); [version 2](<psdorgdoc/SECURITY (2).md>), [PDF](<psdorgdoc/security-v2.pdf>)): private reporting to `abuse@qbnetworks.xyz`, the PGP key hierarchy, response SLAs, and safe harbor. Version 2 adds the official GPG key ID `0xA45FAA3685170E38` and key verification commands.

### Licensing

- [Licensing 101](<licensing/lisanslama-101.pdf>) and [Licensing 101, document 2](<licensing/lisanslama-101-2.pdf>)
- [BSD 3-Clause and BNGPL comparison](<licensing/bsd3clause_vs_bngpl.pdf>)
- [Framework under BNGPL 1.0 or later](<licensing/framework_bngpl.pdf>)
- [Military BNGPL licensing](<licensing/askerilisans.pdf>)
- [BNGPL 1.0](<licensing/bngpl-1.0.md>), [BNGPL 2.0](<licensing/bngpl-2.0.md>), and [BNGPL 3.0](<licensing/bngpl-3.0.md>)
- [GNU Affero General Public License 3.0](<LICENSE>)
- [Creative Commons Attribution-ShareAlike 4.0](<by-sa.markdown>)

### File Systems

- [File system and Linux file system development guide (Turkish)](<filesystems/dosya_sistemi_rehberi.pdf>) ([Markdown](<filesystems/dosya_sistemi_rehberi.md>))
- [Disk security, file systems (ZFS and Ceph focus), and digital forensics guide (Turkish)](<filesystems/disk_ve_veri_guvenligi_rehberi.pdf>) ([Markdown](<filesystems/disk_ve_veri_guvenligi_rehberi.md>))
- [Debian PSD UMFS guide](<filesystems/debianpsdumfs.pdf>) ([Markdown](<filesystems/debianpsdumfs.md>))
- [UMFS theory (Turkish)](<filesystems/umfs/umfs_theory.pdf>) ([Markdown](<filesystems/umfs/umfs_theory.md>))
- [UMFS bindings (Turkish)](<filesystems/umfs/bu yapida bindings ne anlama gelir.pdf>) ([Markdown](<filesystems/umfs/bu yapida bindings ne anlama gelir.md>))
- [UMFS bindings, part 1: Guile (Turkish)](<filesystems/umfs/bu yapida bindings ne anlama gelir 1.pdf>) ([Markdown](<filesystems/umfs/bu yapida bindings ne anlama gelir 1.md>))
- [UMFS bindings, part 2: licensing (Turkish)](<filesystems/umfs/bu yapida bindings ne anlama gelir 2.pdf>) ([Markdown](<filesystems/umfs/bu yapida bindings ne anlama gelir 2.md>))
- [ext2/ext3 code analysis](<filesystems/ext2-3/ext2fs_kod_analizi.pdf>) ([Markdown](<filesystems/ext2-3/ext2fs_kod_analizi.md>))
- [Hurd file system guide](<filesystems/hurd/hurd_filesystem_guide.pdf>) ([Markdown](<filesystems/hurd/hurd_filesystem_guide.md>))
- [PSD file system guide](<filesystems/psdfs/psd_dosya_sistemi_kilavuzu.pdf>) ([Markdown](<filesystems/psdfs/psd_dosya_sistemi_kilavuzu.md>))
- [ReFS and Windows file systems report](<filesystems/windowsfs/refs_ve_windows_dosya_sistemleri_raporu.pdf>) ([Markdown](<filesystems/windowsfs/refs_ve_windows_dosya_sistemleri_raporu.md>))

### Society and Licensing Analysis

- [Comparison of AGPL and BNGPL from a Marxist perspective (Turkish)](<society/lisans_society.pdf>) ([Markdown](<society/lisans_society.md>))
- [Marxist comparison of AGPL and BNGPL licenses (Turkish)](<society/lisanslarin_marksist_karsilastirmasi.pdf>) ([Markdown](<society/lisanslarin_marksist_karsilastirmasi.md>))
- [Expanded Marxist comparison of AGPL and BNGPL licenses, version 2 (Turkish)](<society/lisanslarin_marksist_karsilastirmasi_v2.pdf>) ([Markdown](<society/lisanslarin_marksist_karsilastirmasi_v2.md>))
- [Marxist-Leninist/Socialist/Communist perspective and analysis of a business](society/merkez.pdf)
- [Decentralized AGPLv3-or-later focused business and organization model](society/merkeziyetsiz.pdf)

### Memory

- [Memory overview](<memory/bellek.pdf>)
- [Memory allocation, document 1](<memory/malloc_1.pdf>)
- [Memory allocation, document 2](<memory/malloc_2.pdf>)
- [What is a segmentation fault? (Turkish)](<memory/segmentation_fault_nedir.pdf>): an overview of common causes, memory protection, and debugging with GDB and Valgrind.

## Project History

The repository's development, from its first commit onward, is summarized
below:

- **October 7, 2026:** Started the collection with three PSD Ecosystem
  publications and added two PSD TUI publications.
- **October 8, 2026:** Added documents on C++ kernels, Hurd, C++ userspace
  drivers, Linux, memory management, Linux networking, and KamuNet.
- **October 9, 2026:** Added licensing guides, DAO publications, an
  introduction to PSD, and the QB Networks startup proposal. Established
  repository basics with `.gitignore`, `README.md`, and an initial MIT
  `LICENSE`.
- **October 10, 2026:** Added Unix development material and published BNGPL
  1.0, updating the root license and README.
- **October 11, 2026:** Added publications comparing BSD 3-Clause and BNGPL,
  presenting a BNGPL framework, documenting LibreOffice support for
  Serebral, and describing MassCollabs services.
- **October 12, 2026:** Published BNGPL 2.0 and 3.0 and updated the root
  license and README; added military BNGPL material and recorded an
  AGPLv3-or-later exception for the civilian PSD GNU/Linux copyleft
  publication.
- **October 18, 2026:** Added three memory publications.
- **October 18, 2026:** Added the AGPL 3.0 license text and documented the
  complete project history and license terms in this repository.
- **October 18, 2026:** Added the *Kernel Programming 101* publication.
- **October 18, 2026:** Added `work.pdf` on framework-based versus
  OS-integrated AI, and `linuxgnudevelopers.pdf` on forking the Linux kernel
  and its GPLv2, GPLv3, and AGPLv3 licensing implications.
- **October 24, 2026:** Added a file system documentation section under
  `filesystems/` covering ext2/ext3, Hurd, PSD, and ReFS/Windows file systems, each in
  Markdown and PDF formats.
- **October 25, 2026:** Added `society/`, a Turkish-language comparison of the
  AGPL and BNGPL licenses from a Marxist perspective, in Markdown and PDF
  formats.
- **October 25, 2026:** Added two more Turkish-language Marxist comparisons of
  the AGPL and BNGPL licenses under `society/`, including an expanded second
  version, in Markdown and PDF formats.
- **October 26, 2026:** Organized publications into topic folders while
  retaining the existing file-system and society documentation folders.
- **October 26, 2026:** Added `filesystems/umfs/umfs_theory`, a Turkish-language UMFS
  design discussion covering the kernel and system scripting layers and AI
  considerations, in Markdown and PDF formats.
- **October 26, 2026:** Added three Turkish-language UMFS notes under
  `filesystems/umfs/` on language bindings, embedding Guile as a Lisp engine, and
  AGPL v3 or later licensing, in Markdown and PDF formats.
- **October 26, 2026:** Added a Turkish-language QShell repository guide in
  Markdown and PDF formats, covering the Guile-based architecture, key
  directories, and system scripting considerations.
- **October 26, 2026:** Added a Turkish-language assessment of the repository
  and the envisioned Kernel, UMFS, Guile, and QShell architecture under
  `distributions/`, in Markdown and PDF formats.
- **October 28, 2026:** Added `massforge/`, a Turkish-language architecture
  design for a high-performance C/C++ and GNU Assembler Git and CI/CD
  platform, in Markdown and PDF formats.
- **October 31, 2026:** Added `filesystems/disk_ve_veri_guvenligi_rehberi`, a
  Turkish-language guide to disk security, file systems with a ZFS and Ceph
  focus, and digital forensics, in Markdown and PDF formats.
- **November 8, 2026:** Added `ecosystem/linux_kernel_modifikasyonlari.pdf`, a
  Turkish-language overview of the companies that modify the Linux kernel and
  their motivations, in PDF format.
- **November 10, 2026:** Added `kernel/psdexploit`, a Turkish-language Linux
  kernel security learning roadmap that favors kernel development, debugging,
  fuzzing, and responsible disclosure, in editable ODT and PDF formats.
- **November 11, 2026:** Added `networking/federated-irc-architecture-guide.pdf`,
  an English-language guide to federated text-based chat network architecture
  and IRC automation, in PDF format.
- **November 11, 2026:** Renamed `bellek/`, `distro/`, `fs/`, and `lısp/` to
  `memory/`, `distributions/`, `filesystems/`, and `lisp/`, respectively, and
  updated the README links. File names stayed the same.
- **November 12, 2026:** Added `distributions/release_tools.pdf`, a
  Turkish-language overview of Git platform release workflows, CLI APIs,
  licensing, and OpenAPI specifications.
- **November 12, 2026:** Added `massforge/forgejo-kayit-onay-ayarlari.pdf`,
  a Turkish-language guide to Forgejo registration approval and administrator
  email notifications.
- **November 12, 2026:** Added `memory/segmentation_fault_nedir.pdf`, a
  Turkish-language overview of segmentation faults, their causes, and
  debugging tools.
- **November 12, 2026:** Added `networking/matrix.pdf`, an English-language
  guide to private Matrix and Element deployment, authentication integration,
  server isolation, and client customization.
- **November 12, 2026:** Added `networking/matrix_rust_sdk_nyc_presentation.pptx`,
  an English-language presentation on matrix-rust-sdk architecture,
  encryption, an async bot example, and cross-platform use.
- **November 13, 2026:** Added `massforge/forgejo_infrastructure.pdf`, a
  Turkish-language Forgejo and Woodpecker CI infrastructure and budget
  planning report covering multi-architecture builds and hardware testing.
- **November 14, 2026:** Changed the program license from BNGPL 3.0-or-later
  to AGPL 3.0-or-later and set the documentation license to CC BY-SA 4.0 or
  later. Added the CC BY-SA 4.0 text, removed the separate AGPL text and
  former license exception file, and updated the README license notices.
- **November 14, 2026:** Added `society/merkez.pdf`, a Marxist-Leninist,
  socialist, and communist analysis of a business, and
  `society/merkeziyetsiz.pdf`, a decentralized AGPLv3-or-later business and
  organization model.
- **November 17, 2026:** Added the mission-critical service manifestos under
  `serve/` in English and Turkish, each in Markdown and PDF formats, covering
  24/7/365 reliability, defensive engineering, observability, and rapid
  recovery for life-critical systems.
- **November 23, 2026:** Added the MassForge architecture assessment in PDF and
  plain-text formats, covering the "Centrum & Next" federation model,
  ActivityPub links, geographic layers, and petabyte-scale redundancy.
- **November 29, 2026:** Added the MassForge technical architecture, migration,
  and licensing guide, covering license compatibility, the Strangler Fig
  transition, the monorepo layout, and clean-room rewrite rules.
- **November 30, 2026:** Added the MassForge architecture and federation
  management summary report and a video on MassForge and the future of an
  independent Git ecosystem.
- **December 1, 2026:** Added a Git hosting platform and infrastructure guide,
  a note on automatic pull request branch deletion, and a guide to the
  evolution of the Internet, network engineering, and the GNU Emacs ecosystem.
- **December 6, 2026:** Added `ecosystem/Yazılım Dünyasının Bilinen
  Manifestoları.md`, a Turkish-language survey of well-known software
  manifestos and a suggested reading list, and `ecosystem/Ofis Yazılımı Sürüm
  Stratejisi.pdf`, a Turkish-language guide to office software release
  strategy and Microsoft 365-style release channels.
- **December 6, 2026:** Added `ecosystem/policies.pdf`, a Turkish-language
  guide to GNU/Linux distribution repository and architecture policies,
  covering Debian and Ubuntu repository models, a hybrid governance structure,
  and a GCC-focused GNOME distribution with near-zero dependencies.
- **December 6, 2026:** Added `ecosystem/base.pdf`, a Turkish-language guide to
  the base repository architecture and license policy, covering the initial
  free and non-free split, dependency rules, and a path to finer repository
  branches.
- **December 6, 2026:** Added the `psdorgdoc/` organization document set,
  including the PSD founding guide and manifesto in English and Turkish, the
  Code of Conduct, the contributing guide, and two revisions of the security
  policy with the official GPG key details.
- **December 6, 2026:** Added two Turkish-language GNU Emacs documents: a
  technology-philosophy essay on software and Emacs, and a technical comparison
  of the GNU Emacs ecosystem with Visual Studio Enterprise for systems
  programming and game engine development.
- **December 7, 2026:** Added `massforge/forgejos.pdf`, an English-language
  guide comparing Forgejo with SourceHut and reviewing the Codeberg, Disroot
  Git, and Masscollabs hosted Forgejo instances.
- **December 9, 2026:** Added `development/openfirst.pdf`, a Turkish-language
  software development and open-source roadmap covering engineering practice,
  product strategy, community contribution, and building in public.
- **December 10, 2026:** Added `lisp/qshell_lisp.pdf`, a Turkish-language
  design guide for a Lisp-based DSL for system and configuration management.
- **December 12, 2026:** Added `organizations/partnersecosystem.pdf` and its
  Markdown source, a Turkish-language strategy paper on partner-led growth
  through open-source and outsourcing partnerships.
- **December 13, 2026:** Added `development/valgrind_kod_kalitesi.pdf`, a
  Turkish-language review of Valgrind's code quality and architecture for
  systems programming.
- **December 14, 2026:** Added `kernel/bootloader.pdf`, a Turkish-language
  guide to designing a UEFI bootloader with a graphical interface, an
  interactive REPL, Scheme scripting, and generation management; moved the
  remaining root-level documents into topic folders.
- **December 14, 2026:** Added two Turkish-language GTK4 architecture papers in
  `gtk/`: an ARM, Phosh, C/C++/assembly, and Guile Scheme full-stack analysis,
  and a polyglot GTK4 application architecture for desktop, mobile, and
  headless Debian systems.
- **December 28, 2026:** Added two Turkish-language QB Networks data center
  budget studies under `amassivus/`, in Markdown and PDF formats: a 10-site
  pre-feasibility plan with a $300-600 million investment range, and a
  2027-2036 ten-year budget model totaling about $1.14 billion.
- **December 29, 2026:** Added `development/assembly_c_cpp_ve_paket_yoneticisi.pdf`,
  a Turkish-language comparison of Assembly, C, and C++ paired with an
  architecture for a self-hosting, AGPLv3-or-later focused C/C++ package
  manager.

The [ChangeLog](<ChangeLog>) records changes from the first commit through
the latest project commit and names the documents added at each stage.

## License

Copyright (c) 2026-2027 PSD Authors.

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published
by the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.

## Documentation License

[CC BY-SA 4.0 or later](by-sa.markdown)
