Pages:

* https://github.com/thestinger/linux-hardened/wiki/Out-of-scope-features

**Note**: early stub content moved from the Gentoo wiki, and does not yet reflect the project's goals or consensus. It's just brainstorming and isn't official documentation yet. Even the first sentence below is from before multiple people were involved and a repository existed. The code already contradicts it since it isn't just PaX / grsecurity features and will be doing a lot more of that. The default branch and tags are distinct from any upstreaming effort. That will be in topic branches, like the current fortify branch and the dozen tiny things that landed in upstream trees already. See https://github.com/thestinger/linux-hardened for something official, not this yet.

---

# Hardened Kernel Community Project
---

## Project Facilitators

This community project does not have leaders per se. We are here to facilitate communication between different parties working on security features for the upstream Linux kernel.

| Contributor  | Nickname | Role | Contact |
|---|---|---|---|
| Matt Brown   | nmatt | Project Lead | matt at nmatt.com |
| r3g3x | r3g3x | Developer| |
| Kees Cook | kees | KSPP/Upstream Liaison, Developer | keescook at chromium.org |
| Daniel Micay | strcat / thestinger | CopperheadOS project lead, Arch Linux linux-hardened package maintainer (previously linux-grsec/linux-grsec-lts/gradm/paxd) | danielmicay@gmail.com |

## Why?

- [Grsecurity is no longer providing public patches to the community.](https://grsecurity.net/passing_the_baton.php)
- In recognizing the issues that security centric architectures may provide to end users, we hope to bridge hardened configurations and the needs of the average user community so that all may benefit.

## Project Goals

Our goals are:

- Encourage and facilitate open source development of security features for the Linux kernel.
- Track progress of development work.
- Maintain a set of patches for security features that have not yet been merged into mainline.
- Remain distribution agnostic. We want to focus on patches that affect Linux directly.
- Work with the [KSPP.](http://kernsec.org/wiki/index.php/Kernel_Self_Protection_Project)

## Philosophy

All are welcome!

- We need all the help we can get. Think you're lacking the skills? Feel like there's nothing you could do with your current skillset? Let us prove you wrong!

## Resources

- Grsecurity archive: <https://github.com/nmatt0/grsec-archive>
- Grsecurity documentation: <https://en.wikibooks.org/wiki/Grsecurity>
- New to kernel development?: <http://kernelnewbies.org/>
- Kernel-hardening mailing list: <http://www.openwall.com/lists/kernel-hardening/>

## Get Involved

Want to contribute to the project? Here is how to get started.

### Communication

We do not have our own irc channel or mailing list. However we hangout/communicate in the following ways

- Main IRC channel: ##linux-hardened (note the double #) on irc.freenode.net

- Relevant IRC channels:

    - #pax on irc.oftc.net

    - #gentoo-hardened on irc.freenode.net

    - #droidsec on irc.freenode.net

- [kernel hardening mailing list](http://www.openwall.com/lists/kernel-hardening/)

# Code Repos and Patches
---

| Description | Link | HKP Repo |
|---|---|---|
| Basic set of hardening patches for mainline | <https://github.com/thestinger/linux-hardened> | Yes |
| Hardened Kernel Project Patches | <https://github.com/thestinger/linux-hardened/releases> | Yes |
| Unofficial forward ports of the last publicly available grsecurity patch | <https://github.com/minipli/linux-unofficial_grsec/tree/linux-4.9.x-unofficial_grsec> | No |

# Upstream Progress Tracking
---

## Enforce non-executable kernel pages
- grsecurity config: [CONFIG_PAX_KERNEXEC](https://en.wikibooks.org/w/index.php?title=Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Enforce_non-executable_kernel_pages)
- mainline config: N/A
- upstream: **In Progress**
- notes: Upstream __ro_after_init does a tiny piece of PaX __read_only. Upstream constification and __read_only making slow progress (https://git.kernel.org/pub/scm/linux/kernel/git/kees/linux.git/log/?h=kspp/write-rarely). Other KERNEXEC pieces still in need of scoping. Requires CONFIG_PAX_CONSTIFY_PLUGIN.

## Sanitize all freed memory
- grsecurity config: [CONFIG_PAX_MEMORY_SANITIZE](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Sanitize_all_freed_memory)
- mainline config: CONFIG_CMDLINE="slub_debug=P" (bad idea! see rest), CONFIG_PAGE_POISONING, CONFIG_PAGE_POISONING_NO_SANITY (unless more security but less performance is wanted), CONFIG_PAGE_POISONING_ZERO
- upstream: CONFIG_PAGE_POISONING forces debug infrastructure bloat, slab poisoning via slub_debug=P disables the slub fast path which is unnecessarily, ridiculously slow + always enables verification which can be a nice security feature but hurts performance more. It also forces the freelist pointer after the allocation, which is a security improvement in terms of mitigating use-after-free but wastes memory (PaX leaves it inline now unlike in the past and just sanitizes the rest). It also uses a poison value resulting in pointers pointing to userspace - quite dangerous without UDEREF, and still a bad idea with it present. 

## Prevent invalid userland pointer dereference
- grsecurity config: [CONFIG_PAX_MEMORY_UDEREF](https://en.wikibooks.org/w/index.php?title=Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Prevent_invalid_userland_pointer_dereference)
- mainline config: CONFIG_CPU_SW_DOMAIN_PAN (ARMv7), CONFIG_ARM64_SW_TTBR0_PAN (ARMv8.0), CONFIG_ARM64_PAN (ARMv8.1+) 
- upstream: Hardware (x86_64 Broadwell+ SMAP, ARMv8.1+ PAN), Software (ARMv7, ARMv8.0) 

## Restrict mprotect()
- grsecurity config: [CONFIG_PAX_MPROTECT](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Restrict_mprotect.28.29)
- mainline config: 
- upstream: SELinux prevents injecting or modifying code at runtime without execmod (associated with a file label), execmem, execheap or execstack but this is not available without an LSM. MPROTECT also covers a bit more ground, like preventing relro sections from becoming writable again after they're made read-only. 

## Paging based non-executable pages
- grsecurity config: [CONFIG_PAX_PAGEEXEC](https://en.wikibooks.org/w/index.php?title=Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Paging_based_non-executable_pages)
- mainline config:
- upstream: NX is available for most architectures in hardware, but not non-PAE i386 and PAGEEXEC also kills processes violating NX rather than letting them handle SIGSEGV signals unless an exception is marked 

## Randomize kernel stack base
- grsecurity config: [CONFIG_PAX_RANDSTACK](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Randomize_kernel_stack_base)
- mainline config:
- upstream: Not implemented

## Prevent various kernel object reference counter overflows
- grsecurity config: [CONFIG_PAX_REFCOUNT](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Prevent_various_kernel_object_reference_counter_overflows)
- mainline config: n/a
- upstream: In Progress
- notes: Current upstream refcount_t work is not protecting atomic_t, so won't be as comprehensive in the near-term.

## Harden heap object copies between kernel and userland
- grsecurity config: [CONFIG_PAX_USERCOPY](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Harden_heap_object_copies_between_kernel_and_userland)
- mainline config: CONFIG_HARDENED_USERCOPY
- upstream: In Progress
- notes: Missing: slab whitelisting via slab cache useroffsize / usersize ranges, and GFP\_USERCOPY kmalloc segregation.

## Deter exploit bruteforcing
- grsecurity config: [CONFIG_GRKERNSEC_BRUTE](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Deter_exploit_bruteforcing)
- mainline config: none
- upstream: Not Implemented
- notes: https://lkml.org/lkml/2014/12/24/306

## Dmesg(8) restriction
- grsecurity config: [CONFIG_GRKERNSEC_DMESG](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Dmesg.288.29_restriction)
- mainline config: CONFIG_SECURITY_DMESG_RESTRICT
- upstream: Complete

## Deter ptrace-based process snooping
- grsecurity config: [CONFIG_GRKERNSEC_HARDEN_PTRACE](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Deter_ptrace-based_process_snooping)
- mainline config: CONFIG_SECURITY_YAMA (stackable with other LSMs)
- upstream: Complete
- notes: sysctl: kernel.yama.ptrace_scope, set to 1 (scope) by default, and can also disable unprivileged (2) or all usage (3)

## Hardened TTY
- grsecurity config: CONFIG_GRKERNSEC_HARDEN_TTY
- mainline config: CONFIG_SECURITY_TIOCSTI_RESTRICT
- upstream: In Progress
- notes: http://www.openwall.com/lists/kernel-hardening/2017/04/25/3 https://github.com/nmatt0/linux-hardened/commit/f6fd55fe4b25c59a7a436ac00de826541adce7cf

## Hide kernel symbols
- grsecurity config: [CONFIG_GRKERNSEC_HIDESYM](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Hide_kernel_symbols)
- mainline config: None
- upstream: Limited functionality via kptr_restrict sysctl
- notes: Needs integration with CONFIG_HARDENED_USERCOPY and stronger %p restrictions 

## Prevent kernel stack overflows
- grsecurity config: [CONFIG_GRKERNSEC_KSTACKOVERFLOW](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Prevent_kernel_stack_overflows) (x86\_64 only)
- mainline config: CONFIG_VMAP_STACK (x86_64 only)
- upstream: Complete

## Linking restrictions
- grsecurity config: [CONFIG_GRKERNSEC_LINK](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Linking_restrictions)
- mainline config: N/A
- upstream: Complete
- notes: sysctl: fs.protected_hardlinks, fs.protected_symlinks

## Harden module auto-loading
- grsecurity config: [CONFIG_GRKERNSEC_MODHARDEN](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Harden_module_auto-loading)
- mainline config: None
- upstream: In Progress
- notes: https://lkml.org/lkml/2017/4/19/1086

## Proc restrictions
- grsecurity config: [CONFIG_GRKERNSEC_PROC](https://en.wikibooks.org/w/index.php?title=Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Proc_restrictions), [CONFIG_GRKERNSEC_PROC_USER](https://en.wikibooks.org/w/index.php?title=Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Restrict_.2Fproc_to_user_only), [CONFIG_GRKERNSEC_PROC_USERGROUP](https://en.wikibooks.org/w/index.php?title=Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Allow_special_group), [CONFIG_GRKERNSEC_PROC_GID](https://en.wikibooks.org/w/index.php?title=Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#GID_exempted_from_.2Fproc_restrictions_2)
- mainline config: N/A
- upstream: Complete
- notes: mount option for procfs: "hidepid=2,gid=100" (substitute 100 with gid of proc group)

## Additional proc restrictions
- grsecurity config: [CONFIG_GRKERNSEC_PROC_ADD](https://en.wikibooks.org/w/index.php?title=Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Additional_restrictions)
- mainline config: None
- upstream: Partial
- notes: SELinux and other MAC implementations can do this on a fine-grained level, but there's no toggle not tied to MAC

## Slub freelist random XOR
- grsecurity config: no config
- mainline config: None
- upstream: Not Implemented
- notes: grsecurity slub freelist random XOR mangling (no configuration option)

## List manipulation checking
- grsecurity config: no config
- mainline config: CONFIG_DEBUG_LIST, CONFIG_BUG_ON_DATA_CORRUPTION
- upstream: Complete

## GCC plugin support
- grsecurity config: CONFIG_GCC_PLUGINS
- mainline config: CONFIG_GCC_PLUGINS
- upstream: Complete
- notes: GCC plugin support is a prerequisite for CONFIG_PAX_LATENT_ENTROPY, CONFIG_PAX_STRUCTLEAK, CONFIG_GRKERNSEC_RANDSTRUCT, CONFIG_PAX_MEMORY_STACKLEAK, CONFIG_PAX_KERNEXEC, and CONFIG_PAX_RAP.

## Automatically constify eligible structures
- grsecurity config: [CONFIG_PAX_CONSTIFY_PLUGIN](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Automatically_constify_eligible_structures)
- mainline config: CONFIG_GCC_PLUGIN_CONSTIFY
- upstream: In Progress
- notes: https://git.kernel.org/pub/scm/linux/kernel/git/kees/linux.git/log/?h=kspp/write-rarely

## Generate some entropy during boot and runtime
- grsecurity config: [CONFIG_PAX_LATENT_ENTROPY](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Generate_some_entropy_during_boot_and_runtime)
- mainline config: CONFIG_GCC_PLUGIN_LATENT_ENTROPY
- upstream: Missing uninitialized memory mixing
- notes: Needs https://patchwork.kernel.org/patch/9143023/

## Sanitize kernel stack
- grsecurity config: [CONFIG_PAX_MEMORY_STACKLEAK](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Sanitize_kernel_stack) (x86 only)
- mainline config: None
- upstream: Not Implemented

## Prevent code reuse attacks
- grsecurity config: [CONFIG_PAX_RAP](https://en.wikibooks.org/w/index.php?title=Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Prevent_code_reuse_attacks) (x86\_64 only)
- mainline config: None
- upstream: Not Implemented
- notes: Requires extensive fixes to kernel function prototypes.

## Forcibly initialize local variables copied to userland
- grsecurity config: [CONFIG_PAX_STRUCTLEAK](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Forcibly_initialize_local_variables_copied_to_userland)
- mainline config: CONFIG_GCC_PLUGIN_STRUCTLEAK
- upstream: Complete

## Randomize layout of sensitive kernel structures
- grsecurity config: [CONFIG_GRKERNSEC_RANDSTRUCT](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Grsecurity_and_PaX_Configuration_Options#Randomize_layout_of_sensitive_kernel_structures)
- mainline config: CONFIG_GCC_PLUGIN_RANDSTRUCT
- upstream: In Progress
- notes: https://git.kernel.org/pub/scm/linux/kernel/git/kees/linux.git/log/?h=kspp/gcc-plugin/randstruct-next-20170418
