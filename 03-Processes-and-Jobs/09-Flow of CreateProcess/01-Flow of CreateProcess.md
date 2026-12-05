# 01 — Flow-of-CreateProcess

The documented Windows process-creation APIs eventually reach the internal function `CreateProcessInternalW`, which coordinates the creation of a new process.

Process creation is not handled by a single component. It involves three major parts of Windows:

- **Kernel32.dll:** Performs the user-mode preparation and coordination required to create the process.
    
- **Windows Executive:** Creates and manages the underlying process and thread objects.
    
- **Windows Subsystem (CSRSS):** Performs additional initialization required by the Windows environment.
    

Windows separates the creation of an Executive process object from the initialization of a Windows subsystem process. This distinction exists because the underlying Executive process infrastructure is designed to support different execution environments, while CSRSS handles Windows-specific subsystem functionality.

## 1.1 Process Creation Stages

The overall process-creation sequence can be divided into seven stages:

|Stage|Operation|Description|
|---|---|---|
|1|Parameter validation|Validates the supplied arguments, translates Win32 flags and options into their native equivalents, and processes the extended attribute list.|
|2|Open executable image|Opens the executable (`.exe`) that will serve as the new process's image.|
|3|Create Executive process|Creates the underlying Windows Executive process object and establishes the initial process state.|
|4|Create initial thread|Creates the first thread, including its kernel thread object, stack, and initial execution context.|
|5|Windows subsystem initialization|Performs additional Windows-specific initialization, including communication with CSRSS and creation of the corresponding subsystem process state.|
|6|Start initial thread|Makes the initial thread eligible to execute, unless `CREATE_SUSPENDED` was specified.|
|7|Complete user-mode initialization|The initial thread begins execution, completes the remaining process initialization, loads required DLLs, and eventually transfers control to the application's entry point.|

## 1.2 Understanding the Overall Flow

The first five stages prepare the process and its initial thread. The sixth stage allows execution to begin, while the final stage completes the remaining initialization from within the new process.

An important distinction is that creating the Executive process object does not mean the application is immediately ready to execute.

Windows must still complete subsystem-specific setup and initialize the user-mode environment.

```
CreateProcess(...)
       |
       v
CreateProcessInternalW
       |
       v
1. Validate parameters
       |
       v
2. Open executable image
       |
       v
3. Create Executive process object
       |
       v
4. Create initial thread
       |
       v
5. Initialize Windows subsystem
       |
       v
6. Start initial thread
       |
       v
7. Complete user-mode initialization
       |
       v
Application entry point
```

**Note:** If `CREATE_SUSPENDED` is specified, the initial thread is created in a suspended state and does not begin normal execution until it is resumed.
