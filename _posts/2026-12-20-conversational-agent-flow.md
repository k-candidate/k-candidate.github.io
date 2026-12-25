---
layout: post
title: "Building a Conversational Agent Flow (in GCP Conversational Agents Console)"
date: 2026-12-20 00:00:00-0000
categories: 
---

Google's Conversational Agents provides a simple, visual bot building approach to conversational agent design. Let's take it for a ride.

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <iframe 
    src="https://www.youtube.com/embed/MzprmOTQMV8" 
    title="Building a Conversational Agent Flow in GCP"
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
    allowfullscreen>
  </iframe>
</div>

## Intents

Intents are the reasons an end-user has for interacting with the agent, for example, ordering something. You can create an intent for every topic they may want to navigate.

Intents can be reused across Pages and Flows. Each intent is defined by training phrases end-users typically ask. These can be annotated or "labeled" to collect specific parameters, such as arrival city or departure date.

Conversational Agents will suggest annotations as you include training phrases for the intent; they can also be manually annotated to collect the parameter values you want to extract from the end-user's interaction with your agent.

Name your intents with clear and explicit names (`category.some_description`):
- Core Intents: `main.book_a_flight`
- Common intent but not core: `supplemental.flight_emissions`
- Reusable intents: `confirmation.yes`, `confirmation.no`, `redirect.live_agent`.

## Flows

Flows are used to define topics and the associated conversational paths. Every agent has one flow called the Default Start Flow. This single flow may be all you need for a simple agent.

More complicated agents may require additional flows, and different development team members can be responsible for building and maintaining these flows.

## Pages

Every flow starts with a Page, and is made of one or multiple different pages thereafter to handle the conversation within a particular flow. The current page an end-user is on is considered the active page. Each page can be configured to collect any required information from the end-user.

Pages store routing logic, responses (known as Fulfillment), specific actions to take if an intent cannot be matched (known as no-match) or receives no-input (which is when the agent does not receive a response in time).

## Entities

Entities define the type of information you wish to extract from an end-user, ex: city you want to fly to. Use Conversational Agents built-in "system entities" for matching dates, times, colors, email addresses, and so on.

System entities can also be “extended” to include values that are not part of the default system values. If you need to create a fully customized entity, you can do so by creating a Custom Entity type for matching data that is custom to your business and not found as a system entity.

## Parameters

Parameters are information supplied by the end-user during a session, such as date, time, and destination city. Each parameter has a `name` and an `entity type`. They are written in snake_case.

## Conditions

Once the agent has collected the necessary parameters, you want to route the end user to another page using a routing condition.

## Fulfillment

A fulfillment is a response to say to the end-user when all of their booking parameters are collected.

You can use in the fulfillment the session parameters so that the user can confirm that everything is correct. And if he says that it is incorrect, then you reset the params (null values) and route him to a previous page (or the beginning) so that he can set things straight.

## Session Parameters

Session Parameters store information previously collected from the end-user and are active throughout the session. They also help you repeat information back to the end-user.

They are formatted as follows:
- Prefix: `$session.params.`
- Entity Name: `passenger_name`

So referencing the departure city would look like: `$session.params.departure_city`

This is an example of a fulfillment response:
```text
This is to confirm that $session.params.passenger_name will fly
From: $session.params.departure_city
To: $session.params.destination_city
Leaving on: $session.params.departure_date
Returning on: $session.params.return_date

Is this correct?
```

## Toggle Simulator

This is to test the agent.

## Exporting the Agent

When you build an agent for one project, you can export it to use in a different project. You can export it to blob storage or locally to your laptop.