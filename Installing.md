###Prerequisites
* Python version 3.4+
* Pip3

##For Use:
1. Clone the repository in a directory
2. Navigate to your directory in the terminal
3. Execute `python3 setup.py install`

##For Development:
1. We request all developers of watershed setup a virtual environment when developing
  - Install virtualenv using `pip3 install virtualenv`
2. Create a Virtual Environment using `virtualenv venv`. This outputs a folder _venv_ which contains the virtual environment files
3. Switch to the virtual environment using `source venv/bin/activate`
  - If you are using csh or fish, use `activate.csh` or `activate.fish`
4. Clone the repository in a separate directory from your virtual environment
5. Execute `python3 setup.py develop` inside the directory
6. You may now freely modify code within watershed