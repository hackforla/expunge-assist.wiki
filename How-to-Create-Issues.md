# Introduction

Hey hi hello! This guide is dedicated to the Expunge Assist processes around issues. Issues are a great resource for documenting things like when a bug was found, or a feature was suggested.

## Table of Contents
* [Introduction](#Introduction) 
* [About](#About)
   * [Types of Issues](#Types-of-Issues)
   * [Anatomy of an Issue](#Anatomy-of-an-Issue)
       * [Overview](#Overview)
       * [Action Items](#Action-Items)
       * [Resources/Instructions](#Resources/Instructions)
       * [Dependencies](#Dependencies)
* [Process](#Process)

# About
## Types of Issues
We're reorganizing our issue process to group together related issues. By breaking up the issues into either smaller actions or team requests and linking them, we are combining the knowledge surrounding that request into a single place.  

* Main Issue - The Main issue is a top-level issue. It may or may not have children issues. 

* Child Issues - an issue related to a higher-level issue

## Anatomy of an Issue

### Overview

### Action Items

### Resources/Instructions

### Dependencies

If an issue is _blocked_ by another issue, that issue is given a `dependency` label and placed in the icebox. At the top of the _blocked_ issue, all issues _preventing_ any work on this issue are listed under the `Dependency` title. 
```
### Dependency
- [ ] #BLOCKING_ISSUE
```
<img width="340" alt="Screen Shot 2024-01-08 at 7 21 55 PM" src="https://github.com/hackforla/expunge-assist/assets/75542938/6d24105e-7afe-4529-aec4-ff8836da79a5">

If listed with a checkbox, the issue will track the #BLOCKING_ISSUE and will check off and change color when that issue is completed.When the final #BLOCKING_ISSUE is completed, the `dependency` label is removed and the issue is moved to `New Issues waiting for approval` for the Team lead to assign priority and add to the backlog. 

# Process

## Creating Issue

## Labels

## Milestones
 