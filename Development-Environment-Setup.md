## Cloning Repo
The easiest way to start development is to clone the repo:
```
git clone https://github.com/Luis-Licea/nifti.git
```
This will create the `nifti` folder in the current folder.

## Required Software
The website will be built using the following software:
- Python
- Django 

## Python Setup
Python version 3.8 or higher will be necessary for working with Django 4.0.2.

Check the currently installed version by running this on Windows:
```
python --version
```
On Linux:
```
python3 --version
```

## Django Setup
Before installing Django, it is necessary to setup a virtual environment. The
virtual environment will prevent conflicts between packages.

### Virtual Environment
On Windows:
```
cd nifti
python -m venv env
cd env
Scripts\activate.bat
```
On Linux:
```
cd nifti
python3 -m venv env
source env/bin/activate
```

Install Django version 4.0.2 on Windows.
```
pip install Django==4.0.2
```

Install Django version 4.0.2 on Linux.
```
pip3 install Django==4.0.2
```

To deactivate on Windows and Linux.
```
deactivate
```


