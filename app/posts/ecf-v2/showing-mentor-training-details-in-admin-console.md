---
title: Showing mentor training details in the admin console
description: "Support and operations users need to know whether a mentor can still get funded training. We've added a plain English summary to the mentor's record so they no longer have to read the raw API response."
date: 2026-12-18
---

Support and operations users often need to know whether a mentor can still get funded training, and if not, why not. The service already held the answer, but did not show it in a way they could easily understand.

## The problem

Two fields tell us whether a mentor's funding has ended: the end date and the reason. Until now, the admin console only showed them in the raw API response on the mentor's record.

That works for developers, who use it to see exactly what a lead provider sees when troubleshooting. But the people answering queries about mentor funding are not developers. To check whether a mentor was still eligible, they had to open a block of code, find 2 field names and work out what a reason like `started_not_completed` meant. Sometimes the API response was not available at all.

The information was not missing. It was written for the wrong audience.

![The API response block expanded. Before this change, it was the only place the funding end date and reason were shown.](/ecf-v2/showing-mentor-training-details-in-admin-console/before.png)

## What the data actually says

Before designing anything, we checked with the team what each reason meant. There are 3:

- completed, declaration received - the mentor finished training and their lead provider confirmed it
- completed during early roll-out - the mentor trained before the policy's national roll-out in 2021, has finished and cannot get further funding
- started, not completed - the mentor began training but their funding ran out before they finished

All early roll-out mentors have the same end date, 19 April 2021, set when their records were imported. We confirmed this is when early roll-out ended, so it's safe to show.

We had also designed for a mentor with no end date and no reason, but dropped it because it cannot happen: completing always sets an end date.

We also found a case the fields do not describe: a mentor who has never been eligible. This happens when every early career teacher (ECT) they have been assigned is on school-led training, because funding only starts with a provider-led ECT.

## What we changed

We added a plain English summary to the mentor's record. It says whether they can get funded training and, if not, why not. For example:

- "Training not completed yet. Eligible for funded training."
- "Completed during early roll-out. Funding ended on 19 April 2021."
- "Not eligible for funded training yet. They have not been assigned an ECT on provider-led training."
- "A lead provider submitted a completed declaration. Funding ended on [date]."
- "Did not finish training within the funded period. Funding ended on [date]."

![The new summary on the mentor record.](/ecf-v2/showing-mentor-training-details-in-admin-console/after.png)

The API response stays where it was, because developers still use it, including to check what lead providers see. The summary sits alongside it rather than replacing it.

## What we tried and removed

The first version had a status tag next to each explanation, such as "Not eligible". We removed it after review. The sentence already said everything, and in the previous service, tags were often misread and did not match from page to page. One clear sentence worked better than a tag and a sentence.

We also removed a "Transfer mentor" link. In this service, a transfer is not a separate action: a mentor who moves school is registered again at the new school. The link may come back as part of the early career framework (ECF) contract closure work.

This change is now live in the admin console.
