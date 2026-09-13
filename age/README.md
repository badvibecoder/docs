# Using `age` to Encrypt a File

## 1. Install

```bash
sudo apt install age        # Debian/Ubuntu
sudo dnf install age        # Fedora
sudo pacman -S age          # Arch Linux
```

## 2. Encrypt the file

Encrypt `setup.sh` with a long, memorable passphrase:

```bash
age -p -o setup.sh.age setup.sh
```

When prompted, enter and confirm a passphrase such as:

```text
river-lantern-cactus-orbit-paper-magnet-sparrow
```

Use your own randomly chosen words; do not use the example passphrase.

## 3. Decrypt the file

```bash
age -d -o setup.sh setup.sh.age
```

Enter the same passphrase when prompted.
