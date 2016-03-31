Network methods(over TCP):  
request  
GetCurrentClipboardFiles()  
response  
CurrentClipboardFiles  
guid ClipboardHandle  
string Path  
int ItemsCount  
[node   
      int Size  
      bool IsDir  
      bool IsExecutable  
      int ChildsCount  
      [node ...] Childs  
] RootItems  
  
request  
OpenFile(guid ClipboardHandle, string relativeFileName)  
response  
FileOpened  
string relativeFileName  
guid FileHandle  
bool IsExecutable  
int Size  
  
request  
GetFilePart(guid FileHandle, int start, int size)  
response  
FilePart  
guid FileHandle  
int ResponseDataSize(equal size)  
[char] data  

request
GetFileCheckSum(guid FileHandle)
response
FileCheckSum
bool CheckSumReady
int CheckSum
  
request  
CloseFile(guid FileHandle)  
  
  
  
error response  
Error  
int Operation  
int Code  


Client:  
User press "Paste remote files" hotkey  
Show "process" dialog  
GetCurrentClipboardFiles()  
...Files Received  
Show "Select folder" dialog  
Compare received files list and existing files. Show "Overwrite/Skip/Cancel" dialog if necessary  
Calculate total files size and show "copy dialog"  
Create folder structure  
Create files list  
for each file:  
{  
OpenFile()  
...File Opened  
while not EoF:  
[  
GetFilePart()  
...Part Received  
Save part to memory  
]  
GetFileCheckSum()  
Save file to disk  
}  