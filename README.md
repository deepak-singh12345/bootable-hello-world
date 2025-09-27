# bootable-hello-world
If you hate yourself but love computers then this is for you

# 🖥️ Hello World – But Make It Bare Metal  

So, you’ve written "Hello World" before? Cool. But have you ever written it **for a computer that doesn’t even have an operating system**?  
No? Well, now you can pretend you did, thanks to this repository.  

This is a **boot sector program** that prints "hello world" straight to the screen, using 16-bit assembly.  
Yes, this runs **before** Windows, before Linux, before your computer even knows what files are.  
If you break it, congratulations — you have invented a new BIOS error.  

---

## 🗂 Project Structure  

.
├── src/ # where the magic lives (main.asm)  
├── build/ # where compiled dark magic appears  
└── Makefile # the spellbook  


---

## ⚡ Requirements  

This was built on **Ubuntu** using **NASM** and **QEMU**.  
Here’s how to install them (Ubuntu/Debian):  

```bash
sudo apt update
sudo apt install nasm qemu-system
```
For other systems:

Mac: brew install nasm qemu

Windows: Install WSL, then do the Linux step above (or be brave and find a Windows NASM/QEMU build yourself).

🚀 How to Run

Step 1: Summon the binary:
```bash
make
```
This will create build/main_floppy.img — a floppy disk image (yes, floppy, like it’s 1995).

Step 2: Boot it in QEMU like an absolute legend:
```bash 
qemu-system-x86_64 -fda build/main_floppy.img
```

You should see:
```hello world```

If you don’t see that, you did something impressive and broke the universe.

💡 What This Code Does

Sets up a boot sector (512 bytes, because BIOS said so).

Writes directly to video memory using BIOS interrupts.

Freezes forever (hlt) because we didn’t write an OS — we just wanted to say hi.

This is the assembly equivalent of saying:
```
printf("hello world");
while(1);
```

but with way more drama.

🧠 Why This Exists

Because normal "Hello World" is too mainstream.
Because C is too high-level.
Because we love pain.

🎯 TL;DR

sudo apt install nasm qemu-system

make

qemu-system-x86_64 -fda build/main_floppy.img

Profit 💸

⚡⚡⚠️ Warning: If you decide to write this to a real disk/USB, you’re on your own. Don’t blame me if your PC refuses to boot and you end up installing Linux at 3AM out of regret.
