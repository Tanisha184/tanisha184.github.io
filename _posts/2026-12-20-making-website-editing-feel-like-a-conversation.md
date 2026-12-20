---
layout: post
title: "Making Website Editing Feel Like a Conversation"
date: 2026-12-20 12:00:00 +0600
categories: [engineering, mira]
tags:
  - Mira Builder
  - Cloudflare
  - AI
  - website-builder
  - Oneiroi Systems
excerpt: "Why we started building Mira Builder, how chat-based editing and publishing work, and what happens behind the scenes on Cloudflare."
image: /assets/images/blog/mira-builder-conversation/og.png
---

A lot of small businesses still don't have websites. And it's not always because they don't want one.

For many business owners, getting a website built can be expensive. Even after it's ready, making a small update might mean contacting a developer, waiting for changes, or figuring out a system they aren't familiar with.

Something as simple as changing a price, updating business hours, or adding a new service shouldn't have to feel like a technical task.

That was one of the reasons we started working on **Mira Builder** at Oneiroi Systems.

We wanted to make creating and updating a website feel less like managing software and more like having a conversation. Instead of figuring out code or navigating complicated tools, users could simply describe what they wanted to change.

Of course, making that experience work reliably involves quite a bit more than connecting a chat box to an AI model.

## What is Mira Builder?

Mira Builder is an AI-powered website builder that lets users create and edit websites through a visual editor and chat interface.

Users can start in three ways:

- Import an existing website using its URL.
- Choose a template.
- Start with a blank project.

Once inside the editor, they can ask Mira to make changes using everyday language. This could be something small, like changing a heading or adjusting a colour, or something larger, like adding a new section or changing the layout.

The idea is to make website creation more accessible, especially for people who don't have the technical knowledge or resources to manage a website themselves.

And importantly, users aren't limited to generating a website once. They can come back and continue making changes as their business grows.

## What happens behind the scenes?

The product has a few different parts working together.

The main website and Builder studio use Astro and React and are hosted on Cloudflare Pages. The studio is where users manage projects, interact with the chat editor, preview changes, and publish their websites.

A Cloudflare Worker handles the backend side of things. It receives requests from the studio, manages project operations, handles editing requests, and connects the different parts of the system.

We use D1 for project and workspace information, and R2 for website files and assets.

One detail worth highlighting is that the websites customers publish are served separately from the Builder studio. Their HTML, CSS, and assets are stored in R2 and delivered through the Worker.

This means a visitor opening a published website doesn't need to wait for an AI model to generate the page. The website is already saved and ready to serve.

## How does chat-based editing work?

From the user's perspective, the process looks simple:

They type a request, Mira makes the change, and they see the result in the preview.

But not every request should be handled in the same way.

Some requests are predictable. If someone asks to change a colour, update a font, or replace a specific piece of text, there is no real reason to send everything through a large AI workflow.

For more complicated requests, the system needs to understand what the user wants, work out which parts of the website need changing, make the edits, and check the result before saving it.

This is where the editing pipeline comes in. Different stages handle planning, code generation, verification, and repair when something goes wrong.

We also use different AI models through OpenRouter, with fallback options. The idea is to use the appropriate route for the request rather than treating every edit as an equally complicated task.

AI handles much of the generation, but the surrounding system still matters. A generated change needs to be handled properly, checked, saved, and shown to the user.

For example, even a simple request like changing "Tuesday to Sunday" to "Sunday to Tuesday" needs to be interpreted correctly. A general rename rule could mistake the word "to" for an instruction to rename something rather than replace exact text. This is why having predictable paths for straightforward edits is important.

The goal is not to make every request an AI problem. It's to make sure each request is handled in a way that makes sense.

## Publishing is a separate process

Another important distinction is that saving an edit and publishing a website are two different things.

When a user makes changes, the updated project files are saved to R2 and can be previewed in the studio. The website doesn't automatically become the live version every time someone edits it.

When the user chooses to publish, the selected project revision is copied to its published location in R2. The Worker then serves that version to visitors.

This is also separate from how we deploy Mira Builder itself.

Our product code is deployed through GitHub Actions when changes are merged into the relevant branches. Customer websites don't need a new application deployment every time their owners update their content.

Keeping these processes separate makes the editing and publishing experience much easier to manage.

## What still needs work?

Importing an existing website isn't always straightforward.

Some websites restrict automated access, and others have content or layouts that are difficult to reproduce from a URL alone. As a result, an imported website may not include everything a person can see when browsing the original.

It's one of those areas where the experience can look simple from the outside but has plenty of edge cases behind it.

There is still room to improve how imported websites are handled and how closely the result matches the original.

## Beyond generating a website

Building an AI-powered website builder is about more than generating HTML from a prompt.

The experience depends on several things working together: understanding user requests, making the right changes, checking generated output, saving project files, and making sure the published website works as expected.

AI has made website generation much more accessible, but turning that capability into a product people can actually rely on requires a lot of engineering around it.

That's what makes Mira Builder interesting. The goal isn't simply to let AI create a website. It's to make the entire process of creating, editing, and maintaining one easier for people who might otherwise avoid having a website altogether.

## Give Mira Builder a try

You can explore Mira Builder here:

[oneiroisystems.com/make](https://oneiroisystems.com/make)

---

**About the author**

I'm Noshina Afrin Tanisha, a software engineer at Oneiroi Systems. I build and operate production web platforms with TypeScript, React, Astro, and Cloudflare, including LLM-backed product features like Mira Builder.