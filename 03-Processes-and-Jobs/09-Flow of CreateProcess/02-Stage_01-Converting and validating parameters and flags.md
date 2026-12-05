## 02-Stage_01-Converting and validating parameters and flags

---
## 2. Stage 1 — Parameter and Flag Validation

Before attempting to create the process, `CreateProcessInternalW` validates the supplied arguments, resolves creation flags, prepares security information, and builds the process parameters required by the native creation routine.

### 2.1 Process Priority Class

The priority class is specified through the `dwCreationFlags` parameter of the `CreateProcess*` functions.

- Multiple priority-class flags can be supplied, but Windows selects the **lowest-priority class** among those specified.
    
- If no priority class is provided, the process defaults to `NORMAL_PRIORITY_CLASS`.
    

Windows defines six priority classes:

|Priority Class|Base Priority|
|---|---|
|Idle (`IDLE_PRIORITY_CLASS`)|4|
|Below Normal (`BELOW_NORMAL_PRIORITY_CLASS`)|6|
|Normal (`NORMAL_PRIORITY_CLASS`)|8|
|Above Normal (`ABOVE_NORMAL_PRIORITY_CLASS`)|10|
|High (`HIGH_PRIORITY_CLASS`)|13|
|Real-time (`REALTIME_PRIORITY_CLASS`)|24|

These values determine the default base priority of threads belonging to the process. The scheduler schedules threads, not the process as a single execution unit.

**Privilege check:** If `REALTIME_PRIORITY_CLASS` is requested but the caller lacks `SeIncreaseBasePriorityPrivilege` (`SE_INC_BASE_PRIORITY_NAME`), Windows uses `HIGH_PRIORITY_CLASS` instead of failing process creation.

### 2.2 Debugging and Error-Mode Initialization

- When `DEBUG_PROCESS` is specified, the process-creation code establishes a connection with the native debugging subsystem through `DbgUiConnectToDbg` in `ntdll.dll`.
    
- A handle to the associated debug object is obtained through the current thread's environment block (TEB).
    
- The requested default hard-error mode is also configured using the applicable creation flags.
    

### 2.3 Attribute List Preparation

The attribute list supplied through `CreateProcess*` is translated from the Win32 representation into the native format. Internal attributes required by Windows are added during this process.

Attributes can also return information to the caller beyond a simple success or failure status. Examples include:

- The initial thread's TEB address.
    
- Information about the executable's image section.
    

This additional information is particularly relevant to protected-process creation, where the parent cannot necessarily retrieve the required details by querying the child afterward.

### 2.4 Job Objects and VDM Handling

If the process is being created inside a job object, a request to create a separate Virtual DOS Machine (VDM) is ignored.

In other words, the VDM-related creation flag does not take effect in this situation.

### 2.5 Process and Thread Security Attributes

The security attributes supplied for the new process and its initial thread are converted into native `OBJECT_ATTRIBUTES` structures.

These structures carry object-related information, including security descriptors and handle-inheritance settings, into the native object-creation routines.

### 2.6 Modern Application Detection and Configuration

`CreateProcessInternalW` determines whether the new process should receive modern application (packaged-app) handling.

This can happen when:

- `PROC_THREAD_ATTRIBUTE_PACKAGE_FULL_NAME` explicitly identifies the package.
    
- The creating process is itself a modern application, provided an alternative parent process was not explicitly supplied through `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS`.
    

When modern-app handling is required, Windows invokes the internal `BasepAppXExtension` routine to prepare an `APPX_PROCESS_CONTEXT`.

This context can contain information such as:

- The package identity (internally referred to as the _package moniker_).
    
- The application's security capabilities.
    
- Its initial working directory.
    
- Whether it should run with full trust.
    

Full-trust packaged applications are a special case. They retain the packaged-app model while being permitted to perform operations unavailable to ordinary sandboxed applications. `SystemSettings.exe` on Windows 10 is one example.

### 2.7 AppContainer Security Preparation

For a modern application, security capabilities supplied through `PROC_THREAD_ATTRIBUTE_SECURITY_CAPABILITIES` are recorded for the initial token setup.

The internal `BasepCreateLowBox` routine participates in preparing the LowBox token used for AppContainer isolation.

Although ordinary packaged-app activation is generally handled through the application activation infrastructure rather than a direct `CreateProcess` call, the documented security-capabilities attribute can be used to create certain AppContainer desktop applications.

### 2.8 Embedded Manifest Handling

When modern-app creation is selected, Windows sets a flag instructing the kernel-side creation path to skip the usual embedded-manifest detection.

Packaged applications already have package-level manifest information, which serves a different purpose from the embedded executable manifest used by traditional applications.

### 2.9 Image File Execution Options and Debuggers

When `DEBUG_PROCESS` is specified, Windows marks the executable's `Debugger` entry under the **Image File Execution Options (IFEO)** registry key to be ignored for that creation.

Without this handling, Windows could attempt to launch the configured debugger while creating a process that is already being launched as a debuggee. This could cause recursive debugger creation.

### 2.10 Desktop Assignment

Windows associates GUI windows with desktop objects. The requested desktop can be specified through `STARTUPINFO.lpDesktop`.

If no desktop is specified, the new process uses the caller's current desktop by default.

**Windows Virtual Desktops vs. Desktop Objects:**

- Windows 10 Virtual Desktops do not represent separate kernel desktop objects. Windows manages window visibility and placement to provide the virtual-desktop experience.
    
- Sysinternals `Desktops.exe`, in contrast, creates separate desktop objects (up to four).
    

This distinction explains why moving a window between Windows Virtual Desktops is supported, whereas moving a window between separate desktop objects created by `Desktops.exe` is not supported through the normal Windows interface.

### 2.11 Executable Path and Command-Line Processing

`CreateProcessInternalW` examines the executable path and command-line arguments.

The executable path is translated from its Win32 form into an NT-style device path when required.

For example:

```
Win32 path:
C:\Temp\a.exe

NT-style path:
\Device\HarddiskVolume1\Temp\a.exe
```

Some lower-level Windows routines require the executable path in this native format.

### 2.12 Building Process Parameters

The information collected during the previous steps is assembled into an `RTL_USER_PROCESS_PARAMETERS` structure.

This structure contains important startup information, including:

- Executable image path.
    
- Command line.
    
- Environment variables.
    
- Current working directory.
    

Once the structure and other required attributes are prepared, `CreateProcessInternalW` makes its initial process-creation attempt through `NtCreateUserProcess`.

### 2.13 Handling Non-Standard Executable Types

At this stage, Windows has not necessarily established whether the supplied image is a conventional Windows executable.

The initial `NtCreateUserProcess` attempt may therefore fail when the requested application is, for example:

- A batch file (`.bat` or `.cmd`).
    
- A 16-bit Windows application.
    
- A DOS application.
    

`CreateProcessInternalW` examines the resulting error and can take an alternative execution path appropriate for the detected application type.

---

### Key Takeaways

1. `CreateProcessInternalW` performs substantial validation and preparation before attempting native process creation.
    
2. Creation flags influence priority, debugging, desktop selection, and other process properties.
    
3. Attribute lists carry both caller-supplied configuration and internal information required by Windows.
    
4. Packaged applications and AppContainer processes require additional security and package-context preparation.
    
5. The collected startup information is assembled into `RTL_USER_PROCESS_PARAMETERS` before the initial `NtCreateUserProcess` call.
    
6. An unsuccessful initial attempt does not always mean process creation must terminate; Windows may handle certain non-standard executable types through alternative paths.