
2023-06-29
==========
Issue: 
29-06-2023 09:29:11 HKT 

:P > man neovim
man: can't set the locale; make sure $LC_* and $LANG are correct
No manual entry for neovim

Solution:

These commands saved my life
```
# echo "LC_ALL=en_US.UTF-8" >> /etc/environment
# echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen
# echo "LANG=en_US.UTF-8" > /etc/locale.conf
# locale-gen en_US.UTF-8
```
[here](https://unix.stackexchange.com/questions/269159/problem-of-cant-set-locale-make-sure-lc-and-lang-are-correct)


2023-07-03
==========
In order to compile LLVM according to [here](https://github.com/ziglang/zig/wiki/How-to-build-LLVM,-libclang,-and-liblld-from-source#posix), it takes a 16G RAM. The good news is that just configure 16G RAM, the VM manager, may it be parallels or utm, will take care about it. It won't die, but it will be slow. 

So far the status is:
compile [from source with both options](https://github.com/ziglang/zig/wiki/Building-Zig-From-Source) works. So zig deserves a closer look. May be the first task is to generate the configuration for my own use. 

A bonus: compiled my own kernel with LLVM:

```
03-07-2023 17:48:42 HKT 

:P > cat /proc/version 
Linux version 6.1.27-my-own-2-LLVM (bear@bookworm) (clang version 16.0.6 (https://github.com/llvm/llvm-project 7cbf1a2591520c2491aa35339f227775f4d3adf6), LLD 16.0.6) #1 SMP Mon Jul  3 17:04:24 HKT 2023

03-07-2023 17:48:48 HKT 

:P > 
```

Unix is lovely.
