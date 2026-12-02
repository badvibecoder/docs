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


