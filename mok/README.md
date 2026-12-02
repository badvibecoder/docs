# Linux - Secure Boot - Certificates - MOK - UEFI

UEFI Secure Boot and Linux Kernel Modules signing form a sequential chain of verification via cryptographic certificates. This happens before any stage of the OS executes or brings up the driver. Early boot stages validate the digital signature against the UEFI secure boot trusted keystore.

When bleeding edge hardware is installed correctly but fails to load after a reboot it maybe because the kernel's driver object `.ko` lacks an appended signature or was signed with a private key and related certificates never made it to the systems active trust stores.

## Phase1: Hardware Firmware & UEFI Trust Stores

There are 4 key databases that store keys in NVRAM.

<img src="phase1.jpeg">

- UEFI Key DBs
    - PK
        - Platform Key
            - Owned by the hardware manufacture or platform owner
            - PK has authority to update KEK
    - KEK
        - Key Exchange Key
            - Authorizer of updates to the signature databases db and dbx
            - Typically prepopulated by server OEMs and Microsoft
    - db
        - Allowed Signature Database
            - Contains the public X.509 certs and binary hashes allowed at boot
            - Typically preloaded with Microsoft's third party certs
    - dbx
        - Forbidden Signature Database
            - This is a blacklist of compromised certificates and hases
- PE/COFF Autneticode Signatures
    - UEFI executable `.efi` binaries
    - Embeded X.509 crypto signatures directly inside their portable PE/COFF headers
    - Inspect with `sbverify --list` or `pesign -S`

## Phase 2: Linux Bootloader Bridge `shim` & `MokManager`

Because hardware manufactures do not embed OS or user generated signing keys in NVRAM linux distros rely on an intermediary bootloader called `shim`.

<img src="phase2.jpeg">

- `shim.efi` (First Stage Bootloader)
    - Minimal EFI binary signed by Microsoft 3rd party UEFI CA
        - This allows it to pass the `db` checks out of the box
        - `shim` has two additional trust sources
            - Linux distros embedded public certificate
            - (MOK) Machine Owner Key database
- UEFI NVRAM Variables `MokList` vs `MokListRT`
    - `MokList`
        - Boot Services only UEFI NVRAM variable holding enrolled MOK certificates
            - Firmware locks Boot Services vars once the OS boots `ExitBootServices()`
    - `MokListRT`
        - Read only run time mirror of `MokList` created by `shim` before handing control to the kernel
        - This allows the kernel to read enrolled MOK certificates
- `mmx64.efi` / `MokManager` AND Physical Presence
    - `mokutil --import` inside Linux does not enroll the key immediately
        - The pending cert is pending and waiting for a one time password to be written into a staging NVRAM var `MokNew`
        - On reboot `shim` detects `MokNew` and launches `MokManager`
            - The blue MOK enrollment screen

## Phase 3: Kernel Lockdown and Module Signature Enforcement

`shim` verifies GRUB, then GRUB verifies the Linux kernel image `vmlinuz`, the running kernel takes over signature enforcement for loadable kernel modules `.ko`.

<img src="phase3.jpeg">

- Kernel Lockdown and `module.sig_enforce`
    - With Secure Boot enabled the Linux Kernel auto activates kernel lockdown in `integrity` mode via `cat /sys/kernel/security/lockdown`
        - Signature checking is enforced
        - `cat /sys/module/parameters/sig_enforce`
            - Under enforcement `modprobe` and `insmod` reject unsigned modules or any modules signed by an untrusted key
- In-Kernel Keyrings `.builtin_trusted_keys` and `.platform`
    - `.builtin_trusted_keys`
        - Holds public  keys compiled directly into kernel binary at build time
            - The distros kernel module signing key
    - `.platform`
        - Populated during early kernel boot from UEFI `db` and `MokListRT`
            - You can inspect keys with
                - `sudo keyctl list %:.platform` and
                - `sudo keyctl list %:.builtin_trusted_keys`
- Appended PKCS#7 Signatures `.ko`
    - `.ko` files are the standard ELF binaries with raw PKCS#7 crypto signatures
        - Literal marker string `~Module signature appended~` tacked to the end of the file
        - `modinfo <module_name>` parses that footer to display
            - `signer`
            - `sig_key`
            - `sig_hashalgo`

## Phase 4: Build Systems and Distrobution Workflows (Ubuntu vs RHEL vs ARCH)



<img src="phase4.jpeg">



