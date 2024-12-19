# Introduction
This tutorial provides information to parse structured XML file and load it into Polarion using Polarion.

# Python prerequisites
Make sure the following python code can be run which require the following to be configured with pip:
- requests
- json
- pandas
- tk
- elementtree

To test the configuration, please test the following code:
```python
import requests
import json
import pandas as pd
from tkinter import *
from datetime import datetime
from tkinter import filedialog as fd
import os.path
import json
import xml.etree.ElementTree as ET
import urllib3
import os.path
```

# Initial Graphical User Interface
The following code provides a user interface to select the xml file to import:
```python
import requests
import json
import pandas as pd
from tkinter import *
from datetime import datetime
from tkinter import filedialog as fd
import os.path
import json
import xml.etree.ElementTree as ET
import urllib3
import os.path

urllib3.disable_warnings()

polarionUrl = 'https://polarionserver.com/polarion/rest/v1'

projectsUrl =  '/projects'

accesstoken = '<my access token>'
selectedFile = 'C:/Users/myuser/Downloads/sample.xml'

projectId = '<polarion project>'

prefix = 'special parameter value'
trName = 'Test Run Unit X'

    
from tkinter import messagebox
tk = Tk(className='Import Unit testing xml file')
tk.resizable(True, True)

tk.geometry('800x300') 
pane = Frame(tk)
pane.pack(fill = BOTH, expand = True)
label = Label(pane,text='Polarion Rest Server:')
label.pack(fill = BOTH,side = LEFT, expand = False)
serverEntry = Entry(pane, text = "server")
serverEntry.pack(fill = BOTH,side = LEFT, expand = True)

pane = Frame(tk)
pane.pack(fill = BOTH, expand = True)
label = Label(pane,text='Access Code:')
label.pack(fill = BOTH,side = LEFT, expand = False)
accessEntry = Entry(pane)
accessEntry.pack(fill = BOTH,side = LEFT, expand = True)

pane = Frame(tk)
pane.pack(fill = BOTH, expand = True)
label = Label(pane,text='Project Id:')
label.pack(fill = BOTH,side = LEFT, expand = False)
projectEntry = Entry(pane)
projectEntry.pack(fill = BOTH, side = LEFT, expand = True)

pane = Frame(tk)
pane.pack(fill = BOTH, expand = True)
label = Label(pane,text='Prefix:')
label.pack(fill = BOTH,side = LEFT, expand = False)
prefixEntry = Entry(pane)
prefixEntry.pack(fill = BOTH, side = LEFT, expand = True)

pane = Frame(tk)
pane.pack(fill = BOTH, expand = True)
label = Label(pane,text='Test Run Name:')
label.pack(fill = BOTH,side = LEFT, expand = False)
trNameEntry = Entry(pane)
trNameEntry.pack(fill = BOTH, side = LEFT, expand = True)

pane = Frame(tk)
pane.pack(fill = BOTH, expand = True)
label = Label(pane,text='Selected File:')
label.pack(fill = BOTH, side = LEFT, expand = False)
selectedFileEntry = Entry(pane)
selectedFileEntry.pack(fill = BOTH, side = LEFT, expand = True)
selectedFileEntry.insert(0,selectedFile)
result = ""
  
def init():
    serverEntry.insert(0,polarionUrl)
    accessEntry.insert(0,accesstoken)
    projectEntry.insert(0,projectId)
    prefixEntry.insert(0,prefix)
    trNameEntry.insert(0,trName)

    
def executeButtonCB():
    print("execute")

def select_file():
    filetypes = (
        ('xml files', '*.xml'),
        ('All files', '*.*')
    )

    filename = fd.askopenfilename(
        title='Select a Unit XML file',
        initialdir='/',
        filetypes=filetypes)
    print('Selected File: ' + filename)
    if(filename != ""):
        selectedFileEntry.delete(0,END)
        selectedFileEntry.insert(0,filename)



# open button
pane = Frame(tk)
pane.pack(fill = BOTH, expand = True)
open_button = Button(
    pane,
    text='Select a File',
    command=select_file
)

open_button.pack(fill=BOTH, expand=True)
    
pane = Frame(tk)
pane.pack(fill = BOTH, expand = True)    
button = Button(pane,text = 'Execute', command=executeButtonCB)
button.pack(fill = BOTH, expand = True)

init()
tk.mainloop()
```

REST code
```python
def getWithoutBody(url):
    return requests.get(serverEntry.get() + url, headers={'Content-Type': 'application/json','Authorization': 'Bearer ' + accesstoken},verify = False)

def postWithBody(url,bodyJson):
    bodyStr = json.dumps(bodyJson)
    return requests.post(serverEntry.get() + url,data=bodyStr, headers={'Content-Type': 'application/json','Authorization': 'Bearer ' + accesstoken},verify = False)

def patchWithBody(url,bodyJson):
    bodyStr = json.dumps(bodyJson)
    return requests.patch(serverEntry.get() + url,data=bodyStr, headers={'Content-Type': 'application/json','Authorization': 'Bearer ' + accesstoken},verify = False)


def getRestProject(polarionUrl, accesstoken, projectId):
    return(getWithoutBody('/projects/' + projectId ))

def createRest(polType,attrs):
    createWIDataBody = {'data': [{
          'type' : polType,
          'attributes': attrs
              }]}

    response = (postWithBody('/projects/' + projectId + '/' + polType ,createWIDataBody))
    return (response.json().get('data')[0].get('id'))
```

