---
title: Scientific Software for Researchers and AI Tools
date: 2026-12-03 11:00:00 +0300
author: Sefer Bora Lisesivdin
description: "Thoughts on making scientific software easier to find and use, for researchers working directly and with AI assistance, drawing on Nanoworks."
excerpt: "Thoughts on making scientific software easier to find and use, for researchers working directly and with AI assistance, drawing on Nanoworks."
tags: [scientific-software, ai, nanoworks]
---

“Find a program that can optimise this structure and calculate its electronic properties.” A researcher can now begin with a request like this. An AI assistant may suggest an existing package, help install it, and prepare the input files. For a smaller task, it may write the required code directly. Some of the work of finding and using scientific software is moving into that conversation.

For those of us who maintain scientific software, this deserves some thought. There are programs with years of work behind them, sometimes sustained by a small group of researchers. Their methods may be useful and their results well tested. Yet an assistant helping with a calculation might never find them, or might find too little information to use them properly.

People face much the same problem. A researcher arrives with a calculation to perform and needs to work out whether a program can do it. Installation instructions may be incomplete. An example may assume knowledge that a new user does not have. A command found in the development documentation may be unavailable in the installed release. Each of these can turn a promising tool into an afternoon of troubleshooting.

Making that experience easier remains important. Researchers still choose software themselves, learn its methods, and build their own scripts around it. AI assistance adds another way of reaching and operating the same tools. Both uses need attention now.

An example that starts with an actual structure and shows the input, command, and expected output helps in either case. So does an explanation of the method’s assumptions and the limits of the implementation. Someone preparing a calculation needs to know which settings can be left at their defaults and which require a decision. An assistant needs that information too.

I expect AI to have more influence on software selection in the coming years, although the outcome will probably vary between tools. Some small utilities may be replaced by generated scripts. Established calculation packages may become easier to access through AI assistance and reach people who would otherwise have struggled to use them.

That uncertainty has affected my decisions about Nanoworks.

Until August 2026, I used AI sparingly in its development. From version 26.8 onwards, I began using it more actively, and development accelerated. I wanted to expand the calculations Nanoworks could handle and make it useful to more researchers, including people already working with established simulation packages.

There is also a concern about keeping the project relevant. As researchers change how they work, a scientific program has to respond. New capabilities are part of that response. The effort needed to understand and use those capabilities matters just as much.

For Nanoworks, the command-line interface is useful here. A calculation can be described in files, started with a command, and inspected through its outputs. A researcher can work with that directly, put it into a script, or ask an assistant to help prepare it. Keeping those interactions consistent serves all three situations.

Using AI more heavily also means being careful about the pace of change. Additional features introduce additional combinations of settings and calculation stages. The work of checking numerical results and keeping existing workflows usable remains. Producing code more quickly gives a project more possibilities; deciding which of them belong in the software still takes judgement.

I do not know exactly how researchers will choose their computational tools a few years from now. For the moment, there is enough practical work to do: improve the software, explain what it can calculate, and make the route from an example to a working calculation easier to follow. Those improvements help the person at the keyboard today, and they give an AI assistant a better basis for helping that person.
