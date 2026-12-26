"""ICT105 Weeks 1-3 code practice***
    WEEK 1
    FOLDER CREATION
 mkdir ict105-worksheets
cd ict105-worksheets
python -m venv my_env  
CHECKING TOOLS
python --version
git --version
SETTING MY GIT NAME AND EMAIL
git config --global user.name "Kevinkk4"
git config --global user.email "12046646@sche.edu.au"
CREATING hello.py
print("Hello, world!")
CREATING PROGRESS.PY
# ICT105 Week 1 progress tracker
# Change False to True when you finish a task

checklist = {
    "Command Line Interface identified": True,
    "GitHub account created and verified": False,
    "Git installed and name/email set": False,
    "Python installed (added to PATH)": False,
    "IDE installed (VS Code)": False,
    "hello.py created and run": False,
    "Git repo initialised and committed": False,
}

done = 0

print("ICT105 - Week 1 Progress")
print("------------------------")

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
SAVING WITH GIT
git init
git add hello.py progress.py
git commit -m "Week 1 - hello world and progress"
PUSHING TO GITHUB
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/ict105-week1.git
git push -u origin main
UPDATING EACH WEEK
git add .
git commit -m "Updated progress"
git push
    
