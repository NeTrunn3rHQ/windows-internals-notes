## 3. Stage 2 — Opening the Executable Image to be executed

At this stage, execution enters kernel mode through the `NtCreateUserProcess` system call. The kernel validates the supplied information, opens the executable, and prepares an image section that can later be mapped into the new process.

### 3.1 Kernel-Side Validation

`NtCreateUserProcess` validates the incoming arguments again and builds an internal structure containing the process-creation information.

This second validation is important because user-mode system-call arguments cannot be trusted. A caller could bypass the normal Win32 and NTDLL interfaces and invoke the system call with malformed or potentially malicious values.

### 3.2 Opening the Executable and Creating an Image Section

The kernel identifies the executable specified by the caller and attempts to:

1. Open the executable file.
    
2. Create a section object representing its image.
    
3. Prepare the image for eventual mapping into the new process's address space.
    

At this point, the image section exists, but the executable has not yet been mapped into the new process.

If this operation fails, the error is returned to `CreateProcessInternalW`, which may select an alternative execution path depending on the failure.

### 3.3 Protected-Process Signing Policy

If the requested process requires protected-process status, Windows performs the relevant image-signing and protection-policy checks.

The executable must satisfy the signing requirements associated with the requested protection level. Failure to meet these requirements can prevent process creation.

### 3.4 Packaged Application Licensing

For packaged (modern) applications, Windows performs licensing and execution-policy checks before allowing the application to run.

The behavior described for Windows 10 includes:

- **Inbox applications:** Applications included with Windows are generally permitted to run without a separate store license.
    
- **Sideloading enabled:** When the applicable sideloading policy allows it, signed applications can be installed and executed without being obtained through the Microsoft Store.
    

The exact licensing and installation rules depend on the Windows version, package type, and system policy.

### 3.5 Trustlet Image Handling

A Trustlet requires special handling when its image section is created.

Windows applies the appropriate section-creation flags so that the secure kernel can use the image. This is part of the additional setup required for processes operating within the secure-kernel environment.

### 3.6 Validating the Executable Image

For a conventional Windows executable, `NtCreateUserProcess` opens the file and attempts to create an image section for it.

However, successfully creating a section does not automatically mean the file is suitable for process execution. Windows must also verify the image type and subsystem.

For example:

- **Windows EXE:** Can proceed through the normal process-creation path if it passes the required checks.
    
- **DLL:** Cannot be launched directly as a process image through this path.
    
- **POSIX executable:** The legacy POSIX subsystem is no longer supported, so such an image cannot be launched through the normal Windows process-creation path.
    

If the image is unsuitable, the operation fails and `CreateProcessInternalW` may attempt to resolve it through another supported execution path.

### 3.7 Image File Execution Options (IFEO)

After identifying a valid Windows executable, Windows checks the following registry location for an executable-specific configuration:

```
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\
    Image File Execution Options
```

The lookup uses the executable's filename and extension, without its directory path.

For example:

```
Executable: C:\Windows\System32\notepad.exe

IFEO subkey:
Notepad.exe
```

If the corresponding key contains a `Debugger` value, Windows can use the command specified there instead of launching the original executable directly.

In the process-creation path described here, `PspAllocateProcess` participates in this handling. `CreateProcessInternalW` restarts the creation sequence with the debugger command as the executable to launch.

**Practical use — Debugging Windows services:**

IFEO can be configured to launch a debugger when a particular service executable starts. This allows the debugger to intercept the service before its startup code executes, rather than attaching after the service has already initialized.

This is useful when investigating early service initialization, although service startup timeouts and debugger configuration must also be considered.

### 3.8 Handling Non-Windows Executables

Windows cannot directly execute every file format through the normal Windows process-creation mechanism.

For certain legacy formats, `CreateProcessInternalW` selects a Windows support executable that provides the required compatibility environment.

Examples include:

- MS-DOS applications.
    
- Batch files (`.bat` and `.cmd`).
    
- Win16 applications.
    

The support executable becomes the actual process image. It then handles execution of the requested application.

The following legacy paths apply primarily to **32-bit x86 Windows**. NTVDM-based support is not available on 64-bit Windows.

#### A. MS-DOS Applications

For an MS-DOS application with an `.exe`, `.com`, or `.pif` extension, Windows checks whether an NTVDM support process already exists for the current session.

The configured support executable is identified through:

```
HKLM\SYSTEM\CurrentControlSet\Control\WOW\cmdline
```

The execution path is:

1. Windows asks the Windows subsystem whether an NTVDM process is already available for the session.
    
2. If one exists, the subsystem forwards the request to that VDM process to execute the application. `CreateProcessInternalW` then returns.
    
3. If no suitable VDM exists, the executable is changed to `Ntvdm.exe`, and `CreateProcessInternalW` restarts from Stage 1.
    

#### B. Batch Files

Batch files cannot be executed directly as Windows process images.

For a `.bat` or `.cmd` file, Windows changes the executable to `Cmd.exe` and restarts process creation.

The batch-file path is passed to the command interpreter using `/c`:

```
cmd.exe /c <batch-file>
```

The `/c` option instructs `cmd.exe` to execute the supplied command and then terminate.

#### C. Win16 Applications

On 32-bit x86 Windows, Win16 applications require an NTVDM environment.

Windows determines whether to create a separate VDM or reuse the session-wide shared VDM.

The behavior is controlled by these creation flags:

|Creation Flag|Purpose|
|---|---|
|`CREATE_SEPARATE_WOW_VDM`|Requests a separate VDM for the application.|
|`CREATE_SHARED_WOW_VDM`|Requests use of the shared VDM.|

If neither flag is supplied, Windows consults:

```
HKLM\SYSTEM\CurrentControlSet\Control\WOW\
    DefaultSeparateVDM
```

The resulting execution path depends on the selected configuration:

**Separate VDM:**

1. Windows selects `Ntvdm.exe` as the executable image.
    
2. It supplies the required configuration arguments and the Win16 application's name.
    
3. `CreateProcessInternalW` restarts from Stage 1 to create the VDM process.
    

**Shared VDM:**

1. Windows asks the subsystem whether an existing shared VDM can execute the application.
    
2. The shared VDM must be compatible with the caller's desktop and security context.
    
3. If it is usable, the subsystem sends it the request to execute the application, and `CreateProcessInternalW` returns.
    
4. If no shared VDM exists, or the existing one cannot be reused, Windows selects the VDM support executable and restarts process creation from Stage 1.
    

---

### Execution Flow Summary

```
             NtCreateUserProcess
                      |
              Validate arguments
                      |
             Open executable image
                      |
             Create image section
                      |
          Check image and policies
                      |
              Is it a valid
             Windows EXE image?
                /          \
              Yes           No
               |             |
        Check IFEO       Identify file type
        Debugger value        |
               |        +-----+------+------+
        Debugger found?  |     |      |      |
          /       \     DOS  Batch  Win16  Unsupported
        Yes        No    |     |      |      |
         |          |   NTVDM  CMD   NTVDM   Fail
    Restart with    |    |     |      |
    debugger image  |  Reuse or create support process
                    |
             Continue process
                creation
```

### Key Takeaways

1. `NtCreateUserProcess` performs kernel-side validation independently of the earlier user-mode checks.
    
2. The executable is opened and represented by an image section before it is mapped into the new process.
    
3. Protected processes, packaged applications, and Trustlets require additional policy or security checks.
    
4. IFEO allows Windows to redirect executable startup through a configured debugger.
    
5. Legacy DOS, batch, and Win16 applications require suitable Windows support executables rather than being launched directly as ordinary Windows processes.
    
6. When an alternative executable is selected, `CreateProcessInternalW` can restart its earlier creation stages using that executable.