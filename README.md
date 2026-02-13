# 0213-keep-learning-list-
1. for i in range(N) loop
A loop is used to repeat code multiple times.
range(N) creates numbers from 0 to N-1, telling the loop how many times to run.
Example:
for i in range(3):
    print("Step", i)
Output:
Step 0
Step 1
Step 2
_ can be used instead of i if you don’t need the number, just want to repeat N times.
2. Lists in Python
A list is like a container that can hold numbers, text, or other items.
Example: lst = [] → creates an empty list.
You can add, remove, sort, reverse, or print items in a list.
3. Reading user input
input() → lets the user type something.
int(input()) → converts input into a number.
4. Updating a list with commands
Commands like append, insert, remove, pop, sort, reverse, and print change the list or show it.
Example workflow:
Start with lst = []
Read N → number of commands
Loop N times:
Read a command
Apply the command to the list
Example commands:
append 1
append 2
insert 1 3
print
Output:
[1, 3, 2]
5. How Steps connect
Step 1: Create the empty list → container ready.
Step 2: Read N → tells Python how many commands to expect.
Step 3: Loop N times → read each command and actually update the list.
Important: Step 2 itself doesn’t put numbers into the list; Step 3 does.
✅ Big takeaway
You now understand loops, lists, reading input, and following commands to manipulate a list.
You also practiced thinking step by step, which is exactly what programmers do when solving problems.
