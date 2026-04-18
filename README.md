# 🖥️ Terminal Subshell Addon – Compatibility Test Suite

Test suite for verifying subshell command execution in our terminal addon. These commands ensure that `$()` substitution, stdout capture, piping, file operations, and text processing all work correctly inside the addon's execution layer.

---

## 📌 Purpose

This suite validates that the addon can:

- Execute subshell commands using `$()`
- Capture and substitute stdout correctly
- Handle pipes (`|`) between commands
- Process text using standard Unix utilities
- Preserve quoting and whitespace behavior
- Create, write, and combine files
- Perform basic network requests

---

## ▶️ How to Run

Run each command in the addon and compare the result with the expected output.

Mark results as:

- ✅ = Correct output  
- ❌ = Incorrect / error / no output  

---

## 🧪 Results Template

| # | Command | Expected Output | Status | Notes |
|---|--------|----------------|--------|-------|

---

## 🧾 Command Tests

### 1
```sh
echo $(echo hello)
