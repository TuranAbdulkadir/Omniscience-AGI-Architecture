# Omniscience-AGI-Architecture 🧠⚙️

![Architecture](https://img.shields.io/badge/Architecture-AGI%20Core-blue)
![Language](https://img.shields.io/badge/Core-C%2B%2B%20/%20CUDA-orange)
![License](https://img.shields.io/badge/License-MIT-green)

A theoretical prototype for an **Artificial General Intelligence (AGI) Core** that possesses the ability to rewrite its own source code at runtime.

Unlike standard neural networks that only update floating-point weights, Omniscience alters its own **Abstract Syntax Tree (AST)**. When it identifies an inefficiency in its logic, it generates new C++/CUDA code, invokes the NVIDIA `nvcc` compiler Just-In-Time (JIT), and dynamically links the new kernel directly into its running consciousness loop via `dlopen`.

## 🚀 System Architecture

```mermaid
graph TD
    subgraph AGI Consciousness Loop
        Eval[Evaluate Objective Function]
        AST[Abstract Syntax Tree Mutator]
    end
    
    subgraph JIT Hardware Compiler
        Code[CUDA C++ Code Generator]
        NVCC[NVCC Compiler]
        GPU[Dynamic GPU Library Load]
    end
    
    Eval -->|Loss High| AST
    AST -->|Mutates Nodes| Code
    Code -->|Source String| NVCC
    NVCC -->|.so / .dll binary| GPU
    GPU -->|New Logic| Eval
```

### Core Components
1. **AST Mutator (`src/ast_mutator.hpp`):** Represents the AGI's "thoughts" as a tree of operations. It randomly or heuristically mutates this tree, effectively changing the architecture of its own brain.
2. **JIT Compiler (`src/cuda_compiler.hpp`):** Converts the abstract tree back into raw CUDA code, writes it to disk, and executes the system compiler to generate executable binaries at runtime.

## 🛠️ Build & Run

```bash
mkdir build && cd build
cmake ..
make
./omniscience
```

## 👨‍💻 Author
**Abdulkadir Turan** - AGI Researcher & Systems Architect

## 📜 License
MIT License.
