#  Social Network Analysis Engine

![Java](https://img.shields.io/badge/Language-Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Algorithms](https://img.shields.io/badge/Focus-Graph%20Theory%20%26%20BFS-blue?style=flat-square)
![Data Structures](https://img.shields.io/badge/Implementation-From%20Scratch-success?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

A lightweight Social Network Analysis (SNA) engine developed in Java, modeling user relationships as an **Undirected Graph** and implementing core data structures (`CustomQueue`, `MinHeap`) and graph traversal algorithms completely from scratch without external data-structure libraries.

A lightweight **Social Network Analysis (SNA)** engine developed in **Java**, modeling user relationships as an **Undirected Graph** and implementing core data structures and graph traversal algorithms completely from scratch without external data-structure libraries.

## Core Data Structures (Built from Scratch)
* **`CustomQueue`:** A linked-list-based FIFO queue engineered for level-order traversal in Breadth-First Search (BFS).
* **`MinHeap`:** An array-based Binary Min-Heap achieving $O(\log n)$ time complexity to efficiently extract users with the fewest connections or lowest centrality.
* **Adjacency List Graph:** Memory-optimized undirected graph representation designed for sparse social networks.

## Key Features & Algorithms
* **Breadth-First Search (BFS):** Calculates shortest connection paths (degrees of separation) and explores network layers.
* **Depth-First Search (DFS):** Detects connected components, isolated sub-networks, and community clusters.
* **Influence & Connectivity Ranking:** Uses the custom `MinHeap` structure to rank nodes by degree centrality.
* **JSON Persistence & Web/Console Interface:** Supports saving/loading network states in JSON format alongside an interactive console menu and lightweight web handler.

## Contributors
* **Esma Nur Demirer**
* **Samet Dönmez**

## Tech Stack
* **Language:** Java (JDK 8+)
* **Concepts:** Graph Theory, Custom Data Structures, Time/Space Complexity Optimization, JSON Serialization

## Getting Started

### Compilation & Execution
1. Clone the repository:
   ```bash
   git clone [https://github.com/esmanurdemirer/social-network-analysis.git](https://github.com/esmanurdemirer/social-network-analysis.git)
   cd social-network-analysis
