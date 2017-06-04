Pages:

* [[Commit order and rebasing]]
* [[Extracting changes from PaX and grsecurity]]
* [[Out of scope features]]
* [[Upstream progress tracking]]

---
# Hardened Kernel Community Project
---

**Note**: early stub content moved from the Gentoo wiki, and does not yet reflect the project's goals or consensus. It's just brainstorming and isn't official documentation yet. Even the first sentence below is from before multiple people were involved and a repository existed. The code already contradicts it since it isn't just PaX / grsecurity features and will be doing a lot more of that. The default branch and tags are distinct from any upstreaming effort. That will be in topic branches, like the current fortify branch and the dozen tiny things that landed in upstream trees already. See https://github.com/thestinger/linux-hardened for something official, not this yet.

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