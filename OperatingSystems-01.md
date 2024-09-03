# Operating Systems: Building & Running Linux Kernel

## Assignment 1 - Building Linux Kernel

**Problem:**
- Obtain Linux kernel code from its official repo/mirror[1]
- Build a Linux Kernel for x86/64-bit chipset (arch/x86/configs/x86_64_defconfig) 

**Goal:**
- Develop basic understanding of the configuration and build process of Linux Kernel
- Familiarize with associated tools involved in build such as Make, Compilers
- Develop basic understanding of the output of a kernel build.

**Discussion/Thinking Points:**
- If kernel is to be built by a different compiler e.g. Clang, how do we configure the build to pick Clang instead of GCC?
- How to parallelize the build to improve build time?

## Assignment 2 - Building and Installing a Linux Kernel with same configuration of running one
**Problem:**
- Assuming you have a Linux distribution like Ubuntu or Kali Linux installed, using your package manager, install source package[7] for the running linux kernel. 
- Build a kernel version with the exact same configuration as the installed/running one.
- Install the built version of kernel and boot up in to it.
- Choose between different available kernel versions in GRUB or respective bootloader's options.

**Goal:**
- Learn about methods to know the configuration of an running kernel instance and how to reuse it.
- Installation of a kernel and preliminary understanding of boot up process involving picking of a kernel image.
- In case of distributions like Ubuntu, additional files need to be cloned in to the source tree for building, develop a top level understanding of what those are.

**Discussion/Thinking Points:**
- What are kernel headers? Why do we need to install kernel headers ? Who uses it?
- How do we identify the running kernel's version information? How to get the configuration used for this running kernel instance to be built?

## Assignment 3 - Building Running Kernel on Qemu (minimal kernel)

**Problem:**
- Similar to [1][2], build an x86 kernel image and boot it up using an Ubuntu minimal image on QEMU. You just need to validate the boot up in QEMU in command mode only.

**Goal:**
- Develop understanding of Qemu emulator to develop and test linux kernel images.
- What are boot or disk images which can be booted up ? How they are developed?

**Discussion/Thinking Points:**
- Can we build a kernel version for a different chipset like ARM-32bit or 64-bit variants and run them on QEMU?
- Can we build a custom/minimal linux boot image instead of a full-fledged  Ubuntu distribution? If so how?

## Assignment 4 - Building Running Kernel on WSL/Ubuntu

**Problem:**
- Install Ubuntu on WSL2[5][6] on your Windows PC.
- Obtain kernel code for WSL2 [4]. Configure, build, install and boot up in the newly built kernel. 

**Goal:**
- Similar to QEMU, WSL is another glue layer in Windows to allow running Linux Distributions, develop understanding on obtaining configuration of the same, build and run them.
- Utilities to discern information about a running linux distribution

**Discussion/Thinking Points:**
- How do we verify that indeed the newly built kernel is the one booted up in to after installation and reboot.

## Assignment 5 - Customizing & Building Linux Kernel 

**Problem:**
- Either on a fully running Linux disrtribution preferrably over an emulator like WSL2 or QEMU (not PC/native one), enable memory management features like MultiGenerational LRU (MGLRU - CONFIG_LRU_GEN) and Data Access Monitor (DAMON - CONFIG_DAMON ) 
- Build the kernel with this new configuration and boot it up in the respective emulator environment.
- Verify from the documentation of the same in Linux Kernel documentation available online [8][9] whether indeed this function has been enabled in the newly built kernel.

**Goal:**
- Enabling and building new kernel variants for new functionality
- Understand the documentation structure of Linux kernel and how to verify functionality enablement and its operation from the documentation (not just Stack Overflow :) )
 
**Discussion/Thinking Points:**
- How to build these components as a built-in one to the kernel image? 
- How to build these components as a loadable module instead and load them? 

---

## References

[1] Chris Gioran. Testing custom kernels with QEMU: A (mostly) complete guide (July 2023). https://radiki.dev/posts/qemu-setup-for-kernel-dev-1/

[2] Guanzhou Hu. Building a Custom Linux Kernel & Debugging via QEMU + GDB. 2021. https://www.josehu.com/technical/2021/01/02/linux-kernel-build-debug.html 

[3] Linux Kernel Github Mirror. https://github.com/torvalds/linux

[4] WSL2 Linux kernel Github Repo. https://github.com/microsoft/WSL2-Linux-Kernel

[5] WSL2 Ubuntu Install. https://learn.microsoft.com/en-us/windows/wsl/install

[6] Ubuntu Desktop on WSL. https://ubuntu.com/desktop/wsl

[7] Build your own kernel. https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel 

[8] DAMON: Data Access MONitor. https://docs.kernel.org/mm/damon/index.html

[9] Multi-Gen LRU. https://docs.kernel.org/6.1/mm/multigen_lru.html