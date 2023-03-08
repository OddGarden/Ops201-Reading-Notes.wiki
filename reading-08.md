# [Windows Registry Demystified](https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/)
> 
> The Windows Registry is a databse where Windows and many programs store their configuration settings. The Registry is available for edits 
> often called "registry hacks

## What is the Windows Registry, and How Does It Work?
> * It is a collection of several databases
> * it contains system wide settings as weill as user-specific settings
> * System wide settings are located at C:\Windows\System32\Config\
> * User-specific keys are located at C:\Windows\Users\Name directory. These files can't be edited. 
> * Windows loads the settings into memory. When a program is launched it can check the registry stored in memory to find it's config. 
> When the program setting is changed, it can change the settings in the registry. When you sign out/ shut down, the state of the registry is saved tot he disk.