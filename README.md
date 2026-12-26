"""ICT105 Weeks 1-3 code practice***
    #WEEK 1
  import subprocess
import os

my_name = "KevinKK4"
my_email = "12046646@sche.edu.au"
folder = "ict105-week1"

def run(command):
    print(">", command)
    result = subprocess.run(command, shell=True, capture_output=True, text=True)
    print(result.stdout + result.stderr)
    return result.returncode == 0


# Step 1: make the folder
os.makedirs(folder, exist_ok=True)
os.chdir(folder)

# Step 2: check Python and Git
print("--- Step 2: Check installs ---")
python_ok = run("python --version") or run("python3 --version")
git_ok = run("git --version")
checklist["Python installed (added to PATH)"] = python_ok
checklist["Git installed and name/email set"] = git_ok

# Step 3: set Git name and email
if git_ok:
    print("--- Step 3: Git identity ---")
    run('git config --global user.name "' + my_name + '"')
    run('git config --global user.email "' + my_email + '"')

# Step 4: create and run hello.py
print("--- Step 4: hello.py ---")
with open("hello.py", "w") as file:
    file.write('print("Hello, world!")\n')
hello_ok = run("python hello.py") or run("python3 hello.py")
checklist["hello.py created and run"] = hello_ok

# Step 5: Git repo and commit
if git_ok:
    print("--- Step 5: Git repo ---")
    run("git init")
    run("git add hello.py")
    commit_ok = run('git commit -m "Initial commit - Hello World"')
    checklist["Git repo initialised and committed"] = commit_ok

# Step 6: show progress
print("--- Progress ---")
done = 0
for task in checklist:
    if checklist[task]:
        print("[x]", task)
        done = done + 1
    else:
        print("[ ]", task)

total = len(checklist)
percent = done * 100 // total
print()
print(done, "of", total, "tasks done (" + str(percent) + "%)")

if done == total:
    print("All done! Ready for Week 2.")

# Step 7: save progress to a file and commit it
with open("progress.txt", "w") as file:
    file.write("Week 1 progress: " + str(done) + " of " + str(total) + " (" + str(percent) + "%)\n")
if git_ok:
    run("git add progress.txt")
    run('git commit -m "Week 1 progress"')

# Step 8: push to GitHub (optional - press Enter to skip)
print("--- Push to GitHub ---")
url = input("Paste your GitHub repo URL (or press Enter to skip): ")
import os
import subprocess

my_name = "KevinKK4"
my_email = "12046646@sche.edu.au"
folder = "ict105-week1"


def save(path, text):
    os.makedirs(os.path.dirname(path), exist_ok=True)
    with open(path, "w") as file:
        file.write(text)


def run(command):
    print(">", command)
    result = subprocess.run(command, shell=True, capture_output=True, text=True)
    print(result.stdout + result.stderr)


os.makedirs(folder, exist_ok=True)
os.chdir(folder)

# ---------------- WEEK 1 ----------------
save("week1/session1_hello.py", """print("Hello, world!")
""")

save("week1/session2_variables.py", """a = 15
b = 12
print("Type of a:", type(a))
print("Type of b:", type(b))

print("a + b =", a + b)
print("a - b =", a - b)
print("a * b =", a * b)
print("a / b =", a / b)

c = int(a / b)
print("c =", c, type(c))
c = float(c)
print("c =", c, type(c))

message = "The result of a divided by b is?"
print(message + " " + str(c))

print("a > b:", a > b)
print("a == b:", a == b)
""")

# ---------------- WEEK 2 ----------------
save("week2/session3_lists.py", """original = ["Physics I", "Introduction to Programming", "Macroeconomics",
            "Calculus I", "History I", "Linear Algebra", "Biology I",
            "Psychology I", "Chemistry I", "Microeconomics"]
courses = list(original)
print("Original:", courses)

print("sorted A-Z:", sorted(courses))
print("sorted Z-A:", sorted(courses, reverse=True))

courses.reverse()
print("reverse():", courses)
courses.reverse()
print("reverse() again:", courses)

courses.sort()
print("sort():", courses)
courses.sort(reverse=True)
print("sort(reverse=True):", courses)

courses = list(original)
print()
print("The following courses are available for expression of interest if the students meet the prerequisites")
for name in sorted(courses):
    print("-", name)

old = "Physics I"
new = "Calculus II"
courses[courses.index(old)] = new
print()
print("Withdrawn:", old)
print("Replaced by:", new)

courses.insert(0, "Data Structures and Algorithms")
courses.insert(len(courses) // 2, "English Composition I")
courses.append("Introduction to Philosophy")
print()
print("Three new courses added:", courses)

print()
print("These courses are unavailable due to technical and room availability issues:")
for i in range(4):
    print("-", courses.pop())
print("Still available:", courses)

pairs = [(1, "Introduction to Programming"), (2, "Calculus I"),
         (3, "Data Structures and Algorithms"), (4, "Linear Algebra"),
         (5, "Physics I"), (6, "Chemistry I"), (7, "Biology I"),
         (8, "Microeconomics"), (9, "Macroeconomics"), (10, "Psychology I"),
         (11, "History I"), (12, "English Composition I"),
         (13, "Introduction to Philosophy"), (14, "Calculus II"),
         (15, "Discrete Mathematics")]
names = []
for pair in pairs:
    names.append(pair[1])
print()
for i in range(len(names)):
    print("Course", i + 1, "-", names[i])
""")

save("week2/session4_departments.py", """departments = [[1, "Computer Science"], [2, "Mathematics"],
               [3, "Computer Science"], [4, "Mathematics"], [5, "Physics"],
               [6, "Chemistry"], [7, "Biology"], [8, "Economics"],
               [9, "Economics"], [10, "Psychology"], [11, "History"],
               [12, "English"], [13, "Philosophy"], [14, "Mathematics"],
               [15, "Computer Science"]]

found = False
while True:
    text = input("Enter a course ID (1-15), quit or 0: ")
    if text == "quit" or text == "0":
        print("The value", text, "has been used to exit.")
        break
    elif text.isdigit() and 1 <= int(text) <= 15:
        number = int(text)
        for item in departments:
            if item[0] == number:
                print("Course ID", number, "is in the", item[1], "department.")
                found = True
        break
    else:
        print("Course ID is out of range (1-15), try again.")

if not found:
    print("Course ID not found.")
""")

save("week2/session4_course_info.py", """units = [[1, "Introduction to Programming", "Computer Science", "None"],
         [2, "Calculus I", "Mathematics", "None"],
         [3, "Data Structures and Algorithms", "Computer Science", "Introduction to Programming"],
         [4, "Linear Algebra", "Mathematics", "None"],
         [5, "Physics I", "Physics", "None"],
         [6, "Chemistry I", "Chemistry", "None"],
         [7, "Biology I", "Biology", "None"],
         [8, "Microeconomics", "Economics", "None"],
         [9, "Macroeconomics", "Economics", "Microeconomics"],
         [10, "Psychology I", "Psychology", "None"],
         [11, "History I", "History", "None"],
         [12, "English Composition I", "English", "None"],
         [13, "Introduction to Philosophy", "Philosophy", "None"],
         [14, "Calculus II", "Mathematics", "Calculus I"],
         [15, "Discrete Mathematics", "Computer Science", "Introduction to Programming"]]

text = input("Enter a course ID (1-15): ")
if text.isdigit():
    number = int(text)
    found = False
    for course in units:
        if course[0] == number:
            print("Course name:", course[1])
            print("Department:", course[2])
            print("Prerequisites:", course[3])
            found = True
    if not found:
        print("Error: course ID not found.")
else:
    print("Error: please enter a whole number.")
""")

# ---------------- RUN AND SAVE WITH GIT ----------------
run("git init")
run('git config user.name "' + my_name + '"')
run('git config user.email "' + my_email + '"')

run("python week1/session1_hello.py")
run("python week1/session2_variables.py")
run("git add week1")
run('git commit -m "Week 1 - Worksheet 1"')

run("python week2/session3_lists.py")
run("git add week2")
run('git commit -m "Week 2 - Worksheet 2"')

print("Done. Test the two input programs yourself:")
print("python week2/session4_departments.py")
print("python week2/session4_course_info.py")

# ---------------- PUSH ----------------
url = input("Paste your GitHub repo URL (or press Enter to skip): ")
if url != "":
    run("git branch -M main")
    run("git remote add origin " + url)
    run("git push -u origin main")
if url != "":
    run("git branch -M main")
    run("git remote add origin " + url)
    run("git push -u origin main")
    print("Pushed to GitHub.")
else:
    print("Skipped push.")  
