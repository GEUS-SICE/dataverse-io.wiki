See a solution in Python in [dataverse-export.py](https://github.com/GEUS-SICE/dataverse-io/blob/main/dataverse-export.py)

```python
import json
import requests  # http://docs.python-requests.org/en/master/
import os
from pyDataverse.api import NativeApi, DataAccessApi
from pyDataverse.models import Dataverse

dataverse_server = 'https://dataverse01.geus.dk'
api_key = '***' # need to get one from dataverse website if planning to edit/create datasets

persistentId = 'doi:10.22008/FK2/B674AR' # toa dataset
# persistentId = 'doi:10.22008/FK2/OIAJVO' # snow characteristics

api = NativeApi(dataverse_server,api_key)

#%% Exemple 1: getting list of files in dataset
dataset = api.get_dataset(persistentId)
files_DV_list = []

for file in dataset.json()['data']['latestVersion']['files']:
    if file["dataFile"]["filename"] !='height.tif':
        files_DV_list.append(file["directoryLabel"]+'/'+file["dataFile"]["filename"] )
```