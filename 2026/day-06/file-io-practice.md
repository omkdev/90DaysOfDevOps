# Day 06 – Linux Fundamentals: Read and Write Text Files

## 1. Objective

Practise creating, writing, appending, and reading text files using basic Linux commands.

## 2. Commands Practised

| Command | Purpose |
|---|---|
| `touch notes.txt` | Create an empty file. |
| `echo "text" > notes.txt` | Write text into a file. |
| `echo "text" >> notes.txt` | Append text to a file. |
| `cat notes.txt` | Display the complete file. |
| `head -n 2 notes.txt` | Display the first two lines. |
| `tail -n 2 notes.txt` | Display the last two lines. |
| `tee -a notes.txt` | Display and append text simultaneously. |
| `wc -l notes.txt` | Count the number of lines. |

## 3. Hands-on Practice

### Step 1: Create a working directory

```bash
mkdir -p ~/day06-lab
cd ~/day06-lab
```

### Step 2: Create a file

```bash
touch notes.txt
```

### Step 3: Write the first line

```bash
echo "Day 06 - Linux File Operations" > notes.txt
```

### Step 4: Append the second line

```bash
echo "Learning Linux read and write commands" >> notes.txt
```

### Step 5: Append the third line using tee

```bash
echo "Practising Linux for DevOps" | tee -a notes.txt
```

### Step 6: Read the complete file

```bash
cat notes.txt
```

### Step 7: Read selected lines

```bash
head -n 2 notes.txt
tail -n 2 notes.txt
```

### Step 8: Count lines

```bash
wc -l notes.txt
```

## 4. Expected File Content

```text
Day 06 - Linux File Operations
Learning Linux read and write commands
Practising Linux for DevOps
```

## 5. My Observations

- Created `notes.txt` successfully.
- Used `>` to write content.
- Used `>>` to append content.
- Used `tee -a` to display and append text.
- Used `cat`, `head`, and `tail` to read file content.
- Used `wc -l` to count lines.

## 6. What I Learned

- How to create text files in Linux.
- Difference between `>` and `>>`.
- How to read complete and partial file content.
- How to use `tee` for writing and displaying text.

## My Day 06 Takeaway

Today I practised basic Linux file operations. These commands will help me work with configuration files, logs, and scripts during DevOps tasks.

**Learn. Practise. Improve.**

#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham