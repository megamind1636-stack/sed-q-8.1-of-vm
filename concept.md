### sed `q` command + command separator (`;`) — Quick Notes (Hinglish)

#### 1. `q` command kya karta hai

`q` = **quit**

Matlab:

* sed **turant script stop kar deta hai**
* aage ki lines process nahi hoti

Syntax:

```bash
q
q1
q0
```

Example:

```bash
sed '3q' file.txt
```

Meaning:

* line 3 par pahuchte hi sed **exit**

Output → sirf first 3 lines.

---

# 2. Exit code kya hota hai

`q` ke saath number dene se **exit status set hota hai**.

Example:

```bash
q1
```

Matlab:

```
sed exit code = 1
```

Example:

```bash
q0
```

Matlab:

```
sed exit code = 0
```

Bash me check hota hai:

```bash
$?
```

---

# 3. sed command separator `;`

`sed` me `;` ka matlab:

```
next sed command
```

Example:

```bash
sed 's/a/b/; s/c/d/'
```

Flow:

```
command1
command2
```

---

# 4. Important behavior

Sed commands **sequence me check hoti hain**.

But agar **`q` execute ho gaya**:

```
sed immediately stop
```

Aage ki commands run nahi hongi.

---

# 5. Example jo tumhare question me hai

```bash
/.\{51\}/q1;$q0
```

Yeh **2 commands** hain:

```
1️⃣ /.\{51\}/ q1
2️⃣ $ q0
```

---

## Command 1

```
/.\{51\}/
```

Meaning:

```
line with ≥51 characters
```

Action:

```
q1
```

Matlab:

```
sed exit
exit code = 1
```

---

## Command 2

```
$ q0
```

Meaning:

```
agar last line aa gayi
```

Matlab:

```
file me koi long line nahi mili
exit code = 0
```

---

# 6. Full logic

Sed file scan karta hai:

```
agar line length ≥51
    exit code = 1
else agar file end
    exit code = 0
```

---

# 7. Bash ka role

Bash check karta hai:

```bash
if [ $? -eq 1 ]
```

Matlab:

```
long line mili
```

Tab:

```
filename print karo
```

---

# 8. Visualization

```
sed start
   │
   ├─ long line mili ?
   │      │
   │      YES → q1 → exit
   │
   └─ file end ?
          │
          YES → q0 → exit
```

---

# One-line memory trick

```
q1 → problem found
q0 → problem nahi mila
```

---

Agar chaho to mai **sed ka 7-rule mental model** bhi bana deta hoon (pattern space, hold space, cycle, commands).
Uske baad **90% sed scripts automatically samajh aa jati hain.**
