---
title: "Linux Kernel"
layout: project
excerpt: The Linux kernel is an open-source core that manages hardware and system resources for Unix-like operating systems.
header:
  image: /assets/images/linuxkernel/linuxkernel.svg
  teaser: assets/images/linuxkernel/linuxkernel.svg
github: https://github.com/torvalds/linux
website: https://www.kernel.org/
license: GPL 2.0
license-url: https://www.gnu.org/licenses/old-licenses/gpl-2.0.html
documentation: https://docs.kernel.org/
community: https://www.kernel.org/doc/html/v4.14/process/index.html
tags: [ GPL-2.0, contribution ]
permalink: /projects/linuxkernel
---

The Linux kernel is an open-source core that manages hardware and system resources for Unix-like operating systems.

RTE contributes to the linux kernel by submitting patches for issues detected while working on the [SEAPATH project](https://opensource.rte-france.com/projects/seapath).

Examples:
 - [Fix Advantech watchdog driver in kernel 6.6](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6eb28a38f6478a650c7e76b2d6910669615d8a62)
 - [Backport the fair_server fixes to kernels 6.12 and 6.18](https://lore.kernel.org/stable/20261120181949.7528-1-fcarli@gmail.com/#t)
 - [Fix packet delays on veth interfaces with PREEMPT_RT](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ff60ff141a3cb1edc2be4fc539b4dadd1caa99ab)
