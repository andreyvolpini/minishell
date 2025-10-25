# minishell

## 🧠 Project Overview
`minishell` is a Unix shell developed as part of the 42 curriculum.  
It reproduces the basic behavior of Bash — reading, parsing, and executing commands — entirely in C.

The main goal is to understand **how a real shell works internally**, including process creation, I/O redirections, pipes, and signal handling.

---

## 🧩 Features
- Command parsing with support for:
  - Pipes (`|`)
  - Redirections (`>`, `>>`, `<`)
  - Quotes (`'` and `"`)
  - Environment variables (`$VAR`, `$?`)
- Built-in commands:
  - `echo`, `cd`, `pwd`, `export`, `unset`, `env`, `exit`
- Proper handling of:
  - `Ctrl+C`, `Ctrl+D`, `Ctrl+\`
  - Return codes consistent with Bash
- Memory fully managed (no leaks, verified with Valgrind)

---

## 🔧 Technical Details
- **Language:** C  
- **System calls:** `fork`, `pipe`, `dup2`, `execve`, `waitpid`, `signal`, `readline`
- **Parsing:** tokenization, syntax validation, AST building
- **Error handling:** defensive checks and clear messages
- **Debugging tools:** Valgrind (memory leak detection and runtime analysis)


---

## 🏗️ Build & Run
```bash
make
./minishell
```
or

If you prefer to run the program under **Valgrind** to check for memory leaks, use:
```bash
make valgrind
```
