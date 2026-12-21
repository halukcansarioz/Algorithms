# 🧮 Algorithms
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Language: C](https://img.shields.io/badge/Language-C-blue.svg)
### (Fundamental Algorithm Implementations & Analysis)

A curated collection of fundamental algorithm implementations in C. This repository serves as both a personal practice log and a quick reference for classic computer science algorithms.

## 📚 Table of Contents
- [About the Project](#about-the-project)
- [Algorithms Included](#algorithms-included)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [Contact](#contact)
- [License](#license)

---

## About the Project
This project was built to deepen my understanding of algorithmic thinking and to practice implementing well-known algorithms from scratch in C.

- **Developer:** Haluk Can SARIÖZ
- **Purpose:** Practice, reference, and interview preparation
- **Language:** C

---

## Algorithms Included

| Category | Algorithm | File |
|---|---|---|
| **Graph Algorithms** | Breadth-First Search (BFS) | [`Breath_First_Search.c`](./Breath_First_Search.c) |
| **Graph Algorithms** | Depth-First Search (DFS) | [`Depth_First_Search.c`](./Depth_First_Search.c) |

---

## Tech Stack

- **Language:** C
- **Compiler:** GCC (`gcc`)
- **Version Control:** Git & GitHub

---

## Getting Started

To run these algorithms locally:

### Prerequisites
- GCC (or any standard C compiler)
- Git

### Steps
1. **Clone the repository**
   ```bash
   git clone https://github.com/halukcansarioz/Algorithms
   cd Algorithms
   ```

2. **Compile and run a C file**
   ```bash
   # Breadth-First Search
   gcc Breath_First_Search.c -o bfs
   ./bfs

   # Depth-First Search
   gcc Depth_First_Search.c -o dfs
   ./dfs
   ```

---

## Project Structure

```
Algorithms/
│
├── .gitattributes
├── Breath_First_Search.c
├── Depth_First_Search.c
├── LICENSE
└── README.md
```

---

## Contributing
Contributions, suggestions, and improvements are welcome!
If you want to contribute:
1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add new algorithm"`)
4. Push to your branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## Contact
- **GitHub:** [halukcansarioz](https://github.com/halukcansarioz)
- **Email:** halukcansarioz@gmail.com

---

## License
Distributed under the MIT License. See [`LICENSE`](./LICENSE) for more information.
