# HOWTO
## Running in virtualenv
It seems `ptpython` keeps using host libraries even if virtual environment is activated. To work around this one may
```
virtualenv venv
. venv/bin/activate
python install ptpython
python -m ptpython
```
