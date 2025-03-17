Welcome to the Python wiki!

Resolve pyvenv.cfg file issue - 
still getting same error - "C:\Users\Test_Python\PycharmProjects\Python\venv\Scripts\python.exe" "C:\Users\Test_Python\PycharmProjects\Python\print_star.py" 
No pyvenv.cfg file


this happens when the virtual env variable is somehow deleted. 
to resolve this have to re-create the virtual env 
goto to cmd prompt - 
C:\Users\Test_Python>python -m venv venv
create new dir - 
C:\Users\Test_Python>dir venv

you'll see new file created - pyvenv.cfg
![image](https://github.com/user-attachments/assets/04b7c5ef-5e48-4330-b332-f340d181913e)

then activate the virtual env - by this cmd - venv\Scripts\activate
C:\Users\Test_Python>venv\Scripts\activate

then you shd be able to see newwly created pyenv file by this cmd - 
>where python
(venv) C:\Users\Test_Python>where python
C:\Users\Test_Python\venv\Scripts\python.exe
C:\Users\Test_Python\AppData\Local\Microsoft\WindowsApps\python.exe

then copy the newly python.exe file to the project path 
from - C:\Users\Test_Python\venv\Scripts
to   - C:\Users\Test_Python\PycharmProjects\Python\venv\Scripts
