# A .NET Developer's Problem-Solving Toolbelt

## Debugging

### Starting a new .exe under debugger

### Automatically collecting .dmp dumps for crashing processes

Run this .reg file:
```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps]
"DumpFolder"="C:\CrashDumps"
"DumpCount"=dword:00000010
"DumpType"=dword:00000002
```

It will ensure that for every crashing application on your system an automatic full dump is saved in the C:\CrashDumps folder. It will preserve 16 (0x10) latest dumps. DumpType 0x2 means full dump. More info:
https://msdn.microsoft.com/en-us/library/windows/desktop/bb787181(v=vs.85).aspx
