# UFAL Coursework

A consolidated monorepo centralizing academic projects, exercises, and study materials from the **Bachelor's Degree in Information Systems** (*Bacharelado em Sistemas de Informação*) at the **Federal University of Alagoas (UFAL)** — Campus Arapiraca (Penedo Unit).

All imported projects preserve their complete original Git commit histories.

## Coursework Index

### Matemática Discreta (Discrete Mathematics)

| Project | Language | Description |
| :--- | :--- | :--- |
| [KeyVault](./matematica-discreta/keyvault) | Python | Command-line password manager and educational cryptographic engine implementing the Affine Cipher from scratch using modular arithmetic, Euclid's Algorithm (GCD), and the Extended Euclidean Algorithm (modular multiplicative inverse). |

### Programação 1 (Programming 1)

| Project | Language | Description |
| :--- | :--- | :--- |
| [Sistema de Gestão de Biblioteca](./programacao-1/sistema-gestao-biblioteca) | C (CMake) | Modular CLI library management system developed as the final project for Programming 1, featuring user authentication, book inventory management, loan/return workflows, binary persistence (`.dat`), and chronological audit logging (`.log`). |
| [C-Study](./programacao-1/c-study) | C | Study collection covering C programming fundamentals, algorithm exercises, university assignment lists, The Huxley competitive programming solutions, and reference materials. |

### Programação 2 (Programming 2)

| Project | Language | Description |
| :--- | :--- | :--- |
| [Sistema de Controle Aeroportuário](./programacao-2/sistema-controle-aeroportuario) | C99 (Make) | Modular airport control system (`aerocontrol`) implementing airport, aircraft (linked list with multi-criteria sorting), runway, and FIFO takeoff queue management. |

## Repository Structure

```text
ufal-coursework/
├── README.md
├── matematica-discreta/
│   └── keyvault/
├── programacao-1/
│   ├── c-study/
│   └── sistema-gestao-biblioteca/
└── programacao-2/
    └── sistema-controle-aeroportuario/
```

## Viewing Per-Project History

Because each project's full Git history was preserved within its designated directory, you can inspect the history of any individual project using:

```bash
git log -- <path-to-project>
```

For example:

```bash
git log -- programacao-1/sistema-gestao-biblioteca
```
