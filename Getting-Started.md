Linux:
```
git clone https://github.com/cmureadme/readme-website  # get code
cd readme-website  # enter the repo directory 
git checkout dev  # use the /dev branch
python3 -m venv venv  # create a virtual environment
source venv/bin/activate  # activate the virtual environment
pip install -r requirements.txt  # install libraries into the activated venv
python3 manage.py migrate  # create the blank database file
python3 manage.py loaddata db_sample.json  # populate it with sample data
unzip media_sample.zip  # creates and populate the media folder
python3 manage.py runserver  # start the server
```

Windows:
```
git clone https://github.com/cmureadme/readme-website  # get code
cd readme-website  # enter the repo directory 
git checkout dev  # use the /dev branch
python -m venv venv  # create a virtual environment
venv\Scripts\activate  # activate the virtual environment
pip install -r requirements.txt  # install libraries into the activated venv
python manage.py migrate  # create the blank database file
python manage.py loaddata db_sample.json  # populate it with sample data
unzip media_sample.zip  # creates and populate the media folder
python manage.py runserver  # start the server
```
Also join our discord to stay in contact with current/past website people. <br>
Also pls pls pls pls pls make your changes on dev first, and then when they work merge with main.
Merge issues are evil and if you create merge issues you are evil.