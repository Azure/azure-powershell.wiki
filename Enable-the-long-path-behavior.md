
# Filesystem
To enable the long path behavior in Windows 10:
1. Go to Windows Start and type REGEDIT.
1. Choose the Registry Editor.
1. In the Registry Editor, navigate to the following location: at HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem.
1. Select the entry named: LongPathsEnabled. 
    
    Note: If the registry key does not exist, the entry can also be added by doing the following: 
    1. With the FileSystem folder selected, right-click in the empty space of the Name column where the registry keys are located.
    1. Select New.
    1. Choose the DWORD (32-bit) Value.
    1. Right-click the newly added key and choose Rename.
    1. Name the key LongPathsEnabled.
    1. Press Enter.
1. Double-click on the LongPathsEnabled entry to open the key. 
1. In the Value data field, enter a value of 1. This will enable to long paths option.
The registry key's value will be cached by the system (per process) after the first call to an affected Win32 file or directory function. The registry key will not be reloaded during the lifetime of the process. In order for all apps on the system to recognize the value of the key, a machine restart might be required because some processes may have started before the key was set.

Additionally, the registry key can also be controlled via the Group Policy in Computer Configuration > Administrative Templates > System > Filesystem > Enable NTFS long paths.

Reference from [here](https://knowledge.autodesk.com/support/3ds-max/learn-explore/caas/sfdcarticles/sfdcarticles/The-Windows-10-default-path-length-limitation-MAX-PATH-is-256-characters.html)

# Git
You can set git the support long file name.
```powrshell
git config --system core.longpaths true
```