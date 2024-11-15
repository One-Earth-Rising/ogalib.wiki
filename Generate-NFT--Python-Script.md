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
      info = os.stat(fullPath)
      if not (info.st_file_attributes & (stat.FILE_ATTRIBUTE_SYSTEM | stat.FILE_ATTRIBUTE_HIDDEN)):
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
