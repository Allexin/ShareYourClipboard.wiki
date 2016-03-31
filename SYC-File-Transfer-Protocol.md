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
int CheckSum  
  
request  
GetFilePart(guid FileHandle, int start, int size)  
response  
FilePart  
guid FileHandle  
int ResponseDataSize(equal size)  
[char] data  
  
request  
CloseFile(guid FileHandle)  
  
  
  
error response  
Error  
int Operation  
int Code  