---
title: Making Time for Software Renewal
date: 2026-12-18 16:30:00 +0300
author: Sefer Bora Lisesivdin
description: "Linux’s release cycle and the transitions undertaken by Qt and GIMP, with some thoughts on planning work on scientific software."
excerpt: "Linux’s release cycle and the transitions undertaken by Qt and GIMP, with some thoughts on planning work on scientific software."
tags: [linux, scientific-software, software-development]
---

In [my previous post](/blog/borrowing-intels-development-rhythm/), I discussed Intel’s development rhythm. Linux offers a useful software example, although its release process serves a different purpose.

Historically, Linux used odd-numbered development branches such as 2.3 and 2.5 alongside stable branches such as 2.4. The distinction concerned the number immediately after the first dot. That convention [was abandoned after the release of 2.6](https://www.kernel.org/releases.html); odd and even numbers no longer identify development and stable kernels.

Today, [a kernel release cycle](https://www.kernel.org/doc/html/latest/process/2.Process.html) begins with a merge window for accepting changes prepared and reviewed beforehand. Once that window closes, attention turns to fixes and release candidates. Work intended for future releases continues elsewhere. This gives the accepted changes time to settle without stopping development across the project.

Longer-term renewal needs attention too. Qt’s developers [explained](https://www.qt.io/blog/qt-6.0-released) that compatibility commitments during Qt 5 had prevented some changes, which became possible with Qt 6. GIMP’s [move from GTK 2 to GTK 3](https://www.gimp.org/release-notes/gimp-3.0.html) required extensive interface work and brought improvements such as better support for high-resolution screens.

These examples operate on different timescales. A major platform transition may happen only occasionally. Preparing a release happens repeatedly. Neither fits neatly into Intel’s three stages, but both require decisions about which work takes priority.

For a small scientific program, I would borrow the discipline of closing the door to further additions for a while. Once a set of changes has been accepted, there should be time to run established calculations, investigate problems, and finish the examples users will follow.

Performance work deserves a place as well. A release that reduces memory consumption or removes several manual steps can be useful without introducing another calculation method. I would be willing to postpone a new feature to finish that work.
