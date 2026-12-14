My submission to the first homework is based on the C source files and Makefile included under 'hello-shared'. It uses the 'aarch64--glibc--stable-2024.05-1' toolchain from bootlin.

This folder also includes the build artifacts, 'hello' and 'libmessage.so', requested by the homework (deliverable #2).

    1) 'hello' has a NEEDED entry on 'libmessage.so'.
    2) The 'print_message' function is dundefined in the dynamic symbol table of 'hello' and is defined in  'libmessage.so'.
    3) glib.c 2.17 provides the C output routine, as shown at the end of these notes.
    4) The runtime dynamic loader will find 'libmessage.so' with $ORIGIN, meaning the shared library must be in the same folder as 'hello' in order for the program to run.

The 'file' output for both artifacts are:

    hello-shared/hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked,   interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, not stripped

    hello-shared/libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically    linked, not stripped


The 'hello' executable uses position-independent code, as shown by 'readelf':

    Elf file type is DYN (Position-Independent Executable file)
    Entry point 0x6c0
    There are 9 program headers, starting at offset 64

    Program Headers:
      Type           Offset             VirtAddr           PhysAddr
                     FileSiz            MemSiz              Flags  Align
      PHDR           0x0000000000000040 0x0000000000000040 0x0000000000000040
                     0x00000000000001f8 0x00000000000001f8  R      0x8
      INTERP         0x0000000000000238 0x0000000000000238 0x0000000000000238
                     0x000000000000001b 0x000000000000001b  R      0x1
          [Requesting program interpreter: /lib/ld-linux-aarch64.so.1]
      LOAD           0x0000000000000000 0x0000000000000000 0x0000000000000000
                     0x00000000000008d4 0x00000000000008d4  R E    0x1000
      LOAD           0x0000000000000d60 0x0000000000001d60 0x0000000000001d60
                     0x00000000000002b0 0x00000000000002b8  RW     0x1000
      DYNAMIC        0x0000000000000d70 0x0000000000001d70 0x0000000000001d70
                     0x0000000000000220 0x0000000000000220  RW     0x8
      NOTE           0x0000000000000254 0x0000000000000254 0x0000000000000254
                     0x0000000000000020 0x0000000000000020  R      0x4
      GNU_EH_FRAME   0x00000000000007ec 0x00000000000007ec 0x00000000000007ec
                     0x000000000000003c 0x000000000000003c  R      0x4
      GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000
                     0x0000000000000000 0x0000000000000000  RW     0x10
      GNU_RELRO      0x0000000000000d60 0x0000000000001d60 0x0000000000001d60
                     0x00000000000002a0 0x00000000000002a0  R      0x1

     Section to Segment mapping:
      Segment Sections...
       00     
       01     .interp 
       02     .interp .note.ABI-tag .hash .gnu.hash .dynsym .dynstr .gnu.version .gnu.version_r .rela.dyn . rela.plt .init .plt .text .fini .rodata .eh_frame_hdr .eh_frame 
       03     .init_array .fini_array .dynamic .got .data .bss 
       04     .dynamic 
       05     .note.ABI-tag 
       06     .eh_frame_hdr 
       07     
       08     .init_array .fini_array .dynamic .got


libmessage.so must be loaded as a shared object file, as shows the output of 'readelf' again:

    Elf file type is DYN (Shared object file)
    Entry point 0x0
    There are 6 program headers, starting at offset 64

    Program Headers:
      Type           Offset             VirtAddr           PhysAddr
                     FileSiz            MemSiz              Flags  Align
      LOAD           0x0000000000000000 0x0000000000000000 0x0000000000000000
                     0x00000000000006c8 0x00000000000006c8  R E    0x1000
      LOAD           0x0000000000000da8 0x0000000000001da8 0x0000000000001da8
                     0x0000000000000260 0x0000000000000268  RW     0x1000
      DYNAMIC        0x0000000000000db8 0x0000000000001db8 0x0000000000001db8
                     0x00000000000001f0 0x00000000000001f0  RW     0x8
      GNU_EH_FRAME   0x0000000000000600 0x0000000000000600 0x0000000000000600
                     0x0000000000000034 0x0000000000000034  R      0x4
      GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000
                     0x0000000000000000 0x0000000000000000  RW     0x10
      GNU_RELRO      0x0000000000000da8 0x0000000000001da8 0x0000000000001da8
                     0x0000000000000258 0x0000000000000258  R      0x1

     Section to Segment mapping:
      Segment Sections...
       00     .hash .gnu.hash .dynsym .dynstr .gnu.version .gnu.version_r .rela.dyn .rela.plt .init .plt .  text .fini .rodata .eh_frame_hdr .eh_frame 
       01     .init_array .fini_array .dynamic .got .data .bss 
       02     .dynamic 
       03     .eh_frame_hdr 
       04     
       05     .init_array .fini_array .dynamic .got 

'libmessage.so' dependencies are:

    0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
    0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
    0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]

printf dependency on 'libc' is explicit:

     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
    65: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17