1️⃣ Install Git (If Not Installed)
Check if Git is installed by running this in Command Prompt (cmd):

bash
Copy
Edit
git --version
If Git is not installed:

Download and install it from [git-scm.com](https://git-scm.com/downloads).
During installation, select "Use Git from the Windows Command Prompt".

2️⃣ Configure Git in PyCharm
Open PyCharm.
Go to File → Settings → Version Control → Git.
In the Path to Git executable, browse to:
makefile
Copy
Edit
C:\Program Files\Git\bin\git.exe
Click Test → You should see a success message.
Click Apply and OK.

3️⃣ Initialize Git in Your Project
Open your project in PyCharm.
Go to VCS (Version Control System) in the top menu.
Click Enable Version Control Integration.
Select Git and click OK.


start Commit & Push Code to GitHub (incase you dont have the existing repository, you might have to create new)