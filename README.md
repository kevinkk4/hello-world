"""ICT105 Weeks 1-3 code practice***
    #WEEK 1
  import subprocess
import os

# ---------- CHANGE THESE ----------
my_name = "Your Name"
my_email = "your_email@example.com"
folder = "ict105-week1"

# Change False to True as you finish each task
checklist = {
    "Command Line Interface identified": True,
    "GitHub account created and verified": False,
    "Git installed and name/email set": False,
    "Python installed (added to PATH)": False,
    "IDE installed (VS Code)": False,
    "hello.py created and run": False,
    "Git repo initialised and committed": False,
}
# ----------------------------------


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
if url != "":
    run("git branch -M main")
    run("git remote add origin " + url)
    run("git push -u origin main")
    print("Pushed to GitHub.")
else:
    print("Skipped push.")  
