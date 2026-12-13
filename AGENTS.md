# Project Context: Custom mksh (MirBSD Korn Shell) + Lua & Ergonomic Enhancements

- **Goal:** Extend `mksh` with modern interactive features while keeping it ultra-lightweight and fast.
- **Environment:** Developed and compiled on **macOS** (Clang/GCC), deployed and used on **Linux** and **BSD** (FreeBSD/OpenBSD).
- **Target Features:**
  1. **TrueColor Gradient Prompt & Zero-Fork Git Branch (`dot.mkshrc`):**
     - Render 24-bit ANSI TrueColor gradients in `PS1` (properly wrapped in `mksh`'s non-printing delimiter `\x01...\x02` so line-wrapping/cursor math never breaks).
     - Resolve current Git branch by walking parent directories to read `.git/HEAD` using pure shell built-ins (zero `git`/`sed`/`awk` forks).
  2. **Zsh/Bash-style Cyclic Menu Completion (`edit.c`):**
     - Enhance the line editor (`edit.c`) so pressing `Tab` cycles through completion candidates inline (menu completion) rather than only listing them.
  3. **Embedded Lua 5.4 Extensibility (Optional/Modular):**
     - Design a clean C-to-Lua bridge (similar in philosophy to `kiru0414/klua`: fast C core + hackable Lua 5.4 init script) to allow custom keybindings, prompt hooks, and completion providers in Lua without bloating the core shell.
- **Constraints:**
  - Maintain strict C portability across macOS, Linux, and BSD (`Build.sh` compatibility).
  - Never introduce heavy external subprocess forks in interactive loops.

