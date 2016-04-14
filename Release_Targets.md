---
title: Release Targets
permalink: /Release_Targets/
---

Within the phpMyAdmin workflow, several branches can be under development simultaneously.

New features should target the **master** branch.

A QA branch is created with the first release candidate for each version (for instance, QA_4_0 was created for the release of 4.0.0-rc1). Bug fixes for that release should target the QA branch.

We try to fix bugs in the most recent QA branch, so that users of the stable family can benefit from the fix. Sometimes, the fix is evaluated as being either not urgent or risky for the current QA, so it's done only in master.