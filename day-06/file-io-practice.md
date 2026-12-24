# Day 06 – Linux Fundamentals: Read and Write Text Files

Today I practiced basic Linux file operations using commands like `touch`, `echo`, `cat`, `head`, `tail`, and `tee`.

## 1. Create a File

**Command:**

```bash
touch notes.txt
```

**Purpose:**

- Creates an empty file named `notes.txt`.
- If the file already exists, it does not delete its contents.

**Check the file:**

```bash
ls -l notes.txt
```

**Output (example):**

```text
-rw-r--r-- 1 user user 0 Dec 24 20:00 notes.txt
```

**Observation:** The file was created successfully. Its size is 0 bytes because it is empty.

---

## 2. Write Text into a File ( > )

**Command:**

```bash
echo "Line 1: Learning Linux" > notes.txt
```

**Purpose:**

- Writes text into the file.
- The `>` operator creates a file if it does not exist.
- If the file already contains text, `>` overwrites the existing content.

**Output:**

```text
(No output)
```

**Observation:** The text was written into `notes.txt`.

---

## 3. Append Text into a File ( >> )

**Command:**

```bash
echo "Line 2: Practicing file commands" >> notes.txt
```

**Purpose:**

- Adds new text at the end of the file.
- The `>>` operator does not remove existing content.

**Output:**

```text
(No output)
```

**Observation:** The second line was added without deleting the first line.

---

## 4. Use tee to Write and Display Text

**Command:**

```bash
echo "Line 3: Understanding Linux redirection" | tee -a notes.txt
```

**Purpose:**

- `tee` displays the text in the terminal and writes it into a file.
- `-a` appends the text instead of overwriting the file.
- The `|` symbol passes the output of one command to another.

**Output:**

```text
Line 3: Understanding Linux redirection
```

**Observation:** The third line appeared in the terminal and was also added to `notes.txt`.

---

## 5. Read the Complete File (cat)

**Command:**

```bash
cat notes.txt
```

**Output:**

```text
Line 1: Learning Linux
Line 2: Practicing file commands
Line 3: Understanding Linux redirection
```

**Purpose:**

- Displays the complete contents of a file.

**Observation:** All three lines are present in the file.

---

## 6. Read the First Two Lines (head)

**Command:**

```bash
head -n 2 notes.txt
```

**Output:**

```text
Line 1: Learning Linux
Line 2: Practicing file commands
```

**Purpose:**

- `head` displays the beginning of a file.
- `-n 2` displays the first two lines.

**Observation:** I can read only the first two lines without displaying the entire file.

---

## 7. Read the Last Two Lines (tail)

**Command:**

```bash
tail -n 2 notes.txt
```

**Output:**

```text
Line 2: Practicing file commands
Line 3: Understanding Linux redirection
```

**Purpose:**

- `tail` displays the end of a file.
- `-n 2` displays the last two lines.

**Observation:** I can read the latest lines of a file.

---

## 8. Verify the File Content

**Command:**

```bash
wc -l notes.txt
```

**Output:**

```text
3 notes.txt
```

**Purpose:**

- `wc -l` counts the number of lines in a file.

**Observation:** The file contains three lines.

---

## Important Commands Summary

| Command | Purpose |
|---|---|
| `touch notes.txt` | Creates an empty file. |
| `echo "text" > notes.txt` | Writes text and overwrites existing content. |
| `echo "text" >> notes.txt` | Appends text to a file. |
| `cat notes.txt` | Displays the complete file. |
| `head -n 2 notes.txt` | Displays the first two lines. |
| `tail -n 2 notes.txt` | Displays the last two lines. |
| `tee -a notes.txt` | Displays and appends text to a file. |
| `wc -l notes.txt` | Counts the lines in a file. |

## Conclusion

Today I learned how to create text files, write content, append new lines, and read file contents using basic Linux commands.

I also understood the difference between `>` and `>>` redirection operators.

These commands are useful for working with Linux configuration files, logs, and scripts.

## Hashtags

#90DaysOfDevOps #TrainWithShubham #Linux #LinuxCommands #FileManagement #DevOps #LearningInPublic