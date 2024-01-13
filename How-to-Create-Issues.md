# Introduction

Hey hi hello! This guide is dedicated to the Expunge Assist processes around issues. Issues are a great resource for documenting and tracking things like when a bug was found, or a feature was suggested. 

## Table of Contents
* [Introduction](#Introduction) 
* [About](#About)
   * [Types of Issues](#Types-of-Issues)
   * [Anatomy of an Issue](#Anatomy-of-an-Issue)
       * [Overview](#Overview)
       * [Action Items](#Action-Items)
       * [Resources/Instructions](#Resources/Instructions)
       * [Dependencies](#Dependencies)
       * [Labels](#Labels)
* [Process](#Process)

# About
## Types of Issues
We're reorganizing our issue process to group together related issues into parent and child issues. By breaking up the issues into either smaller actions or team requests and linking them, we are combining the knowledge surrounding that request into a single place.  

* Main Issue - a top-level issue. It may or may not have children issues. This issue should cover the umbrella of the request.  
* Child Issue - an issue related to a higher-level issue. These will often be

For example, if we're implementing a new feature and will need more than one team involved. We'll create a Main Issue describing the feature and listing out the action steps. These will often shake out to be major steps and cross-functional teams' tasks. 

## Anatomy of an Issue

### Overview
The Overview should be a couple sentences describing the issue. This is an important space to put context for the issue, so those assigned to the issue can complete it as efficiently as possible. 

Some questions to ask yourself while writing an overview:
* What is the issue you're submitting? Is it a bug, a new feature, a content update?
* Why are we doing it?
* How did this issue come up? Is it the child issue?
* What extra info might be helpful?

User stories are also helpful for putting together an effective overview.


### Action Items

The action items are things to do to complete the issue. When starting an issue, we want to break up an issue into big steps first. This will help determine the scope of the issue. If the action items will require more than one person or team to work on them efficiently, we'll break the action items into 'Child Issues'.

### Resources/Instructions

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

### Role

### Feature

A feature

## Milestones

# Process

## Creating Issue


 