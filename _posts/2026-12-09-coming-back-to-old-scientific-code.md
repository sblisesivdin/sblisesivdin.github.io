---
title: Coming Back to Old Scientific Code
date: 2026-12-09 14:50:00 +0300
author: Sefer Bora Lisesivdin
description: "Thoughts on revisiting Aestimo, checking numerical results, and restructuring scientific code while keeping existing calculations usable."
excerpt: "Thoughts on revisiting Aestimo, checking numerical results, and restructuring scientific code while keeping existing calculations usable."
tags: [aestimo, scientific-software, software-maintenance]
---

I am planning another round of work on Aestimo. The program has accumulated technical debt, and parts of it need restructuring. Before changing much, I want to understand which decisions still serve a purpose and which simply remain because nobody has had a reason to revisit them.

Scientific code tends to grow with the calculations people ask it to perform. A new structure requires an additional option. A numerical difficulty leads to a special case. A routine written for one calculation becomes useful elsewhere and acquires more responsibilities. Each change may be reasonable at the time. Years later, their combined effect can make a small modification surprisingly difficult.

Reading the equations again is usually manageable. Recovering the reasoning behind a particular condition in the code can take longer. A paper may explain the method without mentioning the practical details needed to make an implementation behave reliably. Some of those details end up documented only by the code itself.

This is one reason I would approach a substantial rewrite cautiously. I would first collect a few representative calculations, including their inputs and numerical outputs. These would give me something concrete to examine as the implementation changes.

For that purpose, I prefer numerical data to saved figures. Two curves can look identical while differing enough to affect a later calculation. Comparing calculated energies or charge distributions directly makes those differences easier to locate. The comparison also needs a sensible tolerance; a change in numerical libraries or the order of floating-point operations can alter the last few digits.

Of course, the older result may itself be wrong. Agreement between two versions tells us that a change has preserved a result. It says little about the validity of the original calculation. Where possible, I would also compare with an analytical case, a published benchmark, or an independent implementation. When a correction changes the output, I want the explanation recorded alongside it.

I would also keep changes to the implementation separate from changes to the physical model. If I reorganise a routine and introduce a new approximation at the same time, an unexpected result becomes harder to investigate. Smaller changes make it easier to work out what happened.

Existing input files need similar care. A researcher may have spent considerable time preparing structures and scripts around an earlier version. Changing a keyword can create work across an entire collection of calculations. Sometimes that change is justified, but it should come with an explanation and an example showing how to update the input.

Documentation is part of this work. Revisiting an example can expose assumptions that are easy to miss while reading individual routines. Does the example include all the files it needs? Are the units stated? Can someone run it using the released version? Answering these questions often improves the software as well as the instructions.

AI tools can help with some of the reading. Following a parameter through several files or finding similar pieces of code is useful assistance. I would still check any suggested modification against the calculation it affects. A routine can look repetitive or unnecessarily complicated because it handles a distinction that matters numerically.

There is plenty to do on Aestimo without attempting to reorganise everything at once. I would like the work to become useful gradually, so that researchers can benefit from clearer inputs and examples while deeper changes are still underway. For now, I would start with a few representative calculations and work through the code they actually use.
