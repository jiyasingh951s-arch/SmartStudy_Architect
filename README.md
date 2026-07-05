# SmartStudy Architect 🎓🧠

An autonomous agent engineered to build specialized learning curricula and markdown textbooks for students.

## How It Works
1. **Input:** The student requests a topic (e.g., C++ Pointers, Python Generators).
2. **Reasoning Loop:** The agent references its system template to break the topic down logically.
3. **Action:** The agent invokes a local file tool to save the customized study asset.

## Course Concepts Implemented
* **Agent Architecture:** Implemented via Gemini functional calling reasoning loops.
* **Model Context Protocol (MCP) Pattern:** Connected via an execution tool bridge to mutate local states securely.
* **Environment Security:** Uses `.env` configuration file decoupling to guard secret API variables.
