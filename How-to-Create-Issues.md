# Introduction

Hey hi hello! This guide is dedicated to the Expunge Assist processes around issues. Issues are a great resource for documenting and tracking events like the status of a request, when a bug was found, or a feature was suggested. 

## Table of Contents
* [Introduction](#Introduction) 
* [About](#About)
   * [Types of Issues](#Types-of-Issues)
       * [Requests/Tasks](#Requests/Tasks)
       * [Bug](#Bug)
   * [Anatomy of an Issue](#Anatomy-of-an-Issue)
       * [Overview](#Overview)
       * [Action Items](#Action-Items)
       * [Resources/Instructions](#Resources/Instructions)
       * [Dependencies](#Dependencies)
       * [Labels](#Labels)
           * [Size](#Size)
           * [Priority](#Priority)
           * [Role](#Role)
           * [Feature](#Feature)
* [Process](#Process)
   * [Creating an Issue](#Creating-an-Issue)
       * [Choosing a Template](#Choosing-a-Template)

# About
## Types of Issues
We're reorganizing our issue process to group together related issues into parent and child issues. By breaking up the issues into either smaller actions or team requests and linking them, we are combining the knowledge surrounding that request into a single place.  

* Main Issue - a top-level issue. It may or may not have children issues. This issue should cover the umbrella of the request.  
* Child Issue - an issue related to a larger higher-level issue. Child Issues are action items large enough to require multiple people or teams.

For example, if we're implementing a new feature and will need more than one team involved. We'll create a Main Issue describing the feature and listing out the action steps. These will often shake out to be major steps and cross-functional teams' tasks. The Main Task will describe what the feature is, why we're implementing it, and specifications for the request. If the feature requires help from multiple teams, their related issues will be stored as child issues (i.e. Design Glossary Tool Tip, Code Glossary Tool Tip, etc).

### Requests/Tasks

Most issues will fall under this category.

* A content issue to update wording on the website.
* A development issue to add a github action.
* A design issue to update the landing page image.

This template will mostly likely need the `Blank Issue` template.
 
### Bug - to be added soon

These issues are for bugs on the website. Did you find a weird glitch on the site? To solve a bug, we need as much information as possible to be able to recreate it. This type of issue will ask lots of questions about your internet browser(chrome, firefox, safari, etc) and your operating system. These are auto-assigned to the Dev lead to review and assign to the team.

## Anatomy of an Issue

### Overview
The Overview should be a couple sentences describing the issue. This is an important space to put context for the issue, so those assigned to the issue can complete it as efficiently as possible. 

Some questions to ask yourself while writing an overview:
* What _specifically_ is the issue you're submitting? Is it a bug, a new feature, a content update? Get specific.
* Why are we doing it?
* How did this issue come up? Is it the child issue?
* What extra info or specifications might be helpful?

User stories are also helpful for putting together an effective overview.


### Action Items

The action items are steps to complete the issue. When starting an issue, we want to break up an issue into big steps first. This will help determine the scope of the issue. If the action items will require more than one person or team to work on them efficiently, we'll break the action items into 'Child Issues'.

### Resources/Instructions

This may contain notes and context about how to complete the task. If this task needs a deliverable from another team (like code needing a figma from design), it will be located here.

### Dependencies

If an issue is _blocked_ by another issue, that issue is given a `dependency` label and placed in the icebox. At the top of the _blocked_ issue, all issues _preventing_ any work on this issue are listed under the `Dependency` title. 

```
### Dependency
- [ ] #BLOCKING_ISSUE
```
<img width="340" alt="Screen Shot 2024-01-09 at 7 45 10 PM" src="https://github.com/hackforla/expunge-assist/assets/75542938/2dbf57f3-984b-4d8a-914e-0c0ea3ca9180">

If listed with a checkbox, the issue will track the #BLOCKING_ISSUE and will check off and change color when that issue is completed. 

When the final #BLOCKING_ISSUE is completed, the `dependency` label is removed and the issue is moved to `New Issues waiting for approval` for the Team lead to assess. 

## Labels

Hack for LA requires 4 labels on every issue to help sort the project board: size, priority, role, and feature. If you're ever unsure, there are 'missing' labels for each one, ie. 'size: missing'.

### Size
Size is an estimate to how much time and how complex an issue may be. We use a point system where 
* 1pt - 6 hours or less
* 2pt - 7 - 12 hours
* 3pt - 13 - 18 hours
* 5pt - 19 - 30 hours
* 8pt - 31 - 48 hours
* 13+pt - main issue/must be broken into smaller issues.

You may also see 'good first issue' and 'good second issue' size labels, but these are less common. 

### Priority

Priority is how important an issue is _relevant_ to the other issues. We use a simple system: low, medium, and high.

### Role

The Role label is to quickly sort the board for relevant tasks to your team. The current team labels are:
* design
* development
* research
* product management
* UX content writing 

### Feature

A feature is a distinctive part of the app that we can reference. HfLA uses an expanded definition organizing other teams' projects into features as well.

Feature examples on our app:
* Letter generator
* About page
* FAQ page
* Landing page

When selecting or creating a feature label, ask yourself
* is this an enhancement on an existing part of the app? - look through existing labels
* is this a new addition to the app? - create a new label


## Milestones

# Process

## Creating an Issue

It all starts ~*here*~. 

### Choosing a Template


 