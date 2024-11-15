This Python script can be dropped into a folder and executed to generate an NFT+ file for use in OGA development.

To get started, place your PNG container and asset files into a folder.  Name the PNG container as "container.png".  Place all of the assets into a folder called "files".  There can be sub-folders in the files folder which serves as the root folder of all assets in the file system.  Finally, place the generate-oga.py script alongside the container.png file.

![image](https://github.com/user-attachments/assets/4f4bf299-3ddb-4ca6-80c0-d26512c75edd)

![image](https://github.com/user-attachments/assets/a53488e0-a998-4764-80ee-ab7a59d89e82)

## generate-oga.py

```python
import os, stat
import json
import requests

APIGenerateNFTPlus = 'https://ogahub.com/API/GenerateNFTPlus/v1/'

def main():
  files = []
  fileInfo = []

  files.append(('file[]', open('container.png', 'rb')))
  fileInfo.append({})

  for walkRoot, walkDirs, walkFiles in os.walk('files', topdown = True):
    for name in walkFiles:
      fullPath = os.path.join(walkRoot, name)    
      fileStat = os.stat(fullPath)
      if (fileStat.st_file_attributes & (stat.FILE_ATTRIBUTE_SYSTEM | stat.FILE_ATTRIBUTE_HIDDEN)) == 0:
        path = fullPath.lstrip('files').replace('\\', '/')
        name, ext = os.path.splitext(path)
        ext = ext.lower()

        binaryFormat = 1
        compression = 0

        if ext in ['txt', 'json', 'xml']:
          compression = 1
          binaryFormat = 0

        if ext in ['wav']:
          compression = 1

        files.append(('file[]', open(fullPath, 'rb')))

        fileInfo.append({
          'path': path,
          'binaryFormat': binaryFormat,
          'compression': compression,
        })

  r = requests.post(APIGenerateNFTPlus, files = files, data = {'fileInfo': json.dumps(fileInfo)})
  print(r.content)

if __name__ == '__main__':
  main()
```