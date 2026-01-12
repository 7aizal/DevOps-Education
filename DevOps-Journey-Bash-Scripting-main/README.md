**🖥️ DevOps Journey – Bash Scripting**
Bash scripting has been one of the most valuable tools in my DevOps learning journey so far.
It’s like giving instructions to your computer in its own language — creating scripts that can automate tasks, respond to conditions, and process data without constant manual input.

Bash scripting not only makes repeated tasks faster but also allows for a lot of creativity and customization.

**🚀 Why Bash Scripting Matters**
One of the key advantages of Bash scripting is automation.
By combining multiple commands into a single file, I can:

Handle complex processes

Reduce human error

Increase efficiency

Parameters allow one script to handle multiple scenarios without rewriting the code.

**📜 Example: Running a Script with Parameters**
```bash

./script.sh parameter1 parameter2
```
**➗ Arithmetic in Scripts**
```bash
area=$((length * width))
```
**📝 Readability & Collaboration**
Comments (#) are more than just notes — they:

Improve readability

Help future readers (or my future self) understand the script

Make debugging easier

**🌍 PATH Variable & Script Execution**
The $PATH environment variable shows directories the shell searches for executables.

Check it:

```bash

echo $PATH
Add a custom path so a script can run globally:
```
```bash

export PATH=$PATH:/your/custom/path
🔀 Conditional Logic (If, Else, Elif)
Bash can make decisions using if statements.
```
```bash

if [ condition ]; then
    # Code block if true
elif [ another_condition ]; then
    # Code block if elif true
else
    # Code block if all else fails
fi
```
*Common Operators:*

-eq → equal

-ne → not equal

-lt → less than

-gt → greater than

-le → less than or equal

-ge → greater than or equal

Combine conditions:

&& (AND)

|| (OR)

**🔁 Loops in Bash**
While Loop:
```bash

count=1
while [ $count -le 3 ]; do
    echo "Count: $count"
    ((count++))
done
```
While Loop with Arrays:
```bash
Copy
Edit
fruits=("apple" "banana" "orange")
index=0
while [ $index -lt ${#fruits[@]} ]; do
    echo "Fruit: ${fruits[$index]}"
    ((index++))
done
```
For Loop:
```bash
Copy
Edit
for (( i=1; i<=5; i++ )); do
    echo "Number: $i"
done
```
**⚠️ Error Handling & Exit Codes**
Check the exit status of the last command:

```bash
Copy
Edit
echo $?
```
0 → success

1 → error

Useful flags:

```bash
Copy
Edit
set -e    # Exit if any command fails
set -u    # Exit if using an undefined variable
set -x    # Print commands as they’re executed (debugging)
set -eux  # Enable all three
set -o pipefail  # Fail if any command in a pipeline fails
```
Example:

```bash
Copy
Edit
if [ ! -f "$filename" ]; then
    echo "File not found!"
    exit 1
fi
```
**📂 Reading Files in a Script**
Option 1:

```bash
Copy
Edit
read_file() {
    local file_path="$1"
    while IFS= read -r line; do
        echo "$line"
    done < "$file_path"
}
```
Option 2:

```bash
Copy
Edit
process_file() {
    local file_path="$1"
    cat "$file_path" | while IFS= read -r line; do
        echo "$line"
    done
}
```
**🔒 Checksums & File Integrity**
Checksums are unique cryptographic hashes that verify a file’s integrity.
They ensure a file hasn’t been tampered with or corrupted.

**📌 Final Thoughts**
Bash scripting has shown me how powerful simple tools can be.
It’s not just about writing commands — it’s about building intelligent, reusable, and flexible systems.

This module has laid a strong foundation for future automation work in my DevOps path.

