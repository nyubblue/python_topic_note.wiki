import json

1. read data:

`with open("data.json", "r") as file:`

`#Reading old data `

`data = json.load(file)`

`# type of data is <object dict>`

2. update data:

`new_data = {website: {`
        `"email": email,`
        `"password": password,`
    `}}`

`with open("data.json", "r") as file:`

`data = json.load(file)`

`#Updating old data with new data that appended to json`

`json.update(new_data)`


3. append data json to file .json 

`new_data = {website: {`
        `"email": email,`
        `"password": password,`
    `}}`

`with open("data.json", "r") as file:`

`data = json.load(file)`

`#Updating old data with new data that appended to json`

`json.update(new_data)`

`with open("data.json", "w") as file:`

`#saving update data to file`
`json.dump(data, file, indent=4)`



