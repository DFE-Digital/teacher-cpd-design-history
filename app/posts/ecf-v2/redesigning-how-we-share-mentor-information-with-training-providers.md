---
title: Redesigning how we share mentor information with training providers
description: |
  Lead providers need to know which mentors are supporting the ECTs they train,
  so they can provide access to training materials for those mentors and allow
  them to adequately support the ECT.
date: 2026-12-18
---

## The problem

The Register early career teachers service (RECT) provides information about early career teachers (ECTs) and their mentors to lead providers through an API.

Lead providers need to know which mentors are supporting the ECTs they train, so they can provide access to training materials for those mentors and allow them to adequately support the ECT.

The current API shares mentor information through 2 endpoints. Lead providers use `GET /participants` for mentors they’ve trained at any point and `GET /unfunded-mentors` for mentors they’ve never trained.

This made it harder for lead providers to get the right contact details and know what support to offer.

## Mentors can move school after finishing their own training

If a mentor moved schools after training, `GET /participants` would still show their old school email address. The mentor would not appear in `GET /unfunded-mentors` because they already met the criteria for GET /participants.

This meant that a provider could receive an email address for a different school from the one where the mentor was supporting their ECT.

## Mentorships can overlap

A mentor might support an ECT at one school this term and already be registered to support another ECT at a different school next term.

The current API returns only one record per mentor. It uses the details for the school period furthest in the future.

This made it difficult for providers to determine which contact details to use and when to grant or remove access to their systems.

## Providers needed clearer information about the support required

Providers also needed to understand whether a mentor could receive full training or simply have access to materials and support.

For example, a mentor might be training with one lead provider while supporting an ECT whose training was delivered by another.
se

The API did not make these distinctions sufficiently explicit.

## What we changed

We added a new endpoint, `GET /mentorships`, to return one record for each relationship between a mentor and an ECT.

Each mentorship contains information specific to that relationship, including:

- the mentor and ECT
- the school where the mentorship takes place
- the relevant mentor contact details for that school
- the mentorship's start and end dates
- the support the lead provider is expected to provide

This means that a mentor supporting ECTs at two different schools can appear in two separate mentorship records, each with the appropriate contact information.

We also introduced a status and reason for each mentorship.

These indicate whether the mentor is available to train, needs access and support without training, or no longer needs access in relation to that mentorship.

Lead providers can get mentorship records in bulk and filter them to find records that have changed recently. They can also request records for a specific mentor or ECT.

![An image comparing the old unfunded-mentors payload with just the mentor email address and the new mentorships payload with much more information about the mentor and mentorship](/ecf-v2/redesigning-how-we-share-mentor-information-with-training-providers/unfunded-mentors-to-mentorships.png)

## Why we chose this approach

We wanted the API to reflect the relationships that providers actually need to manage.

Representing mentorships individually means we no longer need to select a single school or email address on behalf of providers.

It also allows providers to see overlapping mentorships and make their own decisions about access to their systems.

Making the required support explicit reduces the need for providers to interpret other participant information to determine what they should do.

## What happens next

In December 2026, we made `GET /mentorships` available for lead providers to try in the sandbox, our test environment.

We will use feedback from lead providers to validate the design before wider adoption.

These new endpoints have also changed how the API generates provider-specific statuses and tracks updates, using an event-based approach. This is described in a separate design history.
