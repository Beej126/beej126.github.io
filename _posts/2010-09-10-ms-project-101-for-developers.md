---
title: MS Project 101 - for Developers
date: 2010-09-10
author: Beej
tags:
  - ProjMgmt
thumbnail-img: /images/uploads/2010/ms-project-101-for-developers-thumbnail.png
---
(Emphasis on For Developers)

## TL;DR

The simple idea here is that it's quite easy to project your aggregated Remaining Duration estimates into a quickie calendar date.

see screenshot below for example

## Setup

1. First create an initial "Summary Task" for the whole project - this will provide the rollup point for total work remaining
1. now capture a list of "rational" tasks under that
   - of course the unavoidable lynchpin of any [work breakdown](https://en.wikipedia.org/wiki/Work_breakdown_structure) estimating like this, is deciding on what qualifies as a task
   - if you don't have any ideas in mind from past experience, start with each of your app's screens as a unit of work to enter as a task
   - in typical software architecture, other stuff like stored procedures and OO classes are good candidates... basically just invent what level of detail feels right to you to track on without feeling like it's excruciatingly small
   - you can use more "Summary Tasks" to go down a level or two in sub-tasks... but my recommendation is you'll probably get more satisfaction from taking your best quick shot at covering your current scope's breadth before going into real sub detail... leaning more minimal up front here means less work filling out intial estimates and you can always get more detailed later based on how it's fitting the team and the management's expectations.

## Estimation
now go down the entire list of "leaf" tasks and spend a little time entering super rough work-days estimates into the `Duration` column for each task...
- ### Tips
  - don't enter how many calendar days you think it'll actually drag with all your other distractions, think in terms of raw heads down completion time... no type of "padding" should go in here
  - to get through this without being miserable, **don't get too hung up on accuracy**... think macroscopically, days versus hours
  - leverage the _out of body experience_ of pretending you're not the poor sap that's gotta do all this work
  - it can be sorta fun in a twisted way and a **surprisingly worthwhile organizational moment** if you're lighthearted about this... psych yourself to see this as a fun break of playing "task invaders" versus a chore

## Quick and simple Gantt chart
1. fully expand your outline (Project > Outline > Show > All Subtasks)
1. select all your tasks from top to bottom
1. and link them together (Edit > Link Tasks or <kbd>Ctrl+F2</kbd>) - this takes the very simplistic initial assumption that all tasks must be completed sequentially... once you get this cooking, by all means break out what you can into parallel tracks.

## Day to Day Process

1. make sure you have the columns: `Duration`, `% Complete` and `Remaining Duration` (right click a column header > Insert Column)
1. when you actually complete something, mark it 100% complete... if you can avoid it, don't even bother estimating stuff that is partially complete
   - notice the `Remaining Duration` for each task will go down accordingly as you fill out Completion
1. insert more "Summary Tasks" to represent Milestones and those Remaining Duration sub-totals within the overall project

## Win

when it's time to review your progress...
1. maybe update the internal Project calendar with [holidays](https://support.office.com/en-us/article/add-a-holiday-to-the-project-calendar-83497cbf-9b6e-4805-8603-2a89038290a0)
1. then just bask in the glory of the automatic gantt chart

## Project review practicalities

- A list of tasks and a gantt timeline provides the basic platform for everyone to gather around in a typical 1hr corporate meeting timebox.
- Make sure you either have on a screen in front of everyone, or just print it out (in color if you can) and have that paper in front of everybody.
- The most important point i want to make is this basic "thud factor" provides some "safety in numbers". It's harder for someone to flippantly reject overall time required when there's a concrete diagram sitting in front of them. They are forced to rekon with actual details like tasks and milestones and what the project really does need to accomplish.
- It's a good thing if carving down scope happens directly from the folks at the top making those decisions to get what they want, in the time they want it.
- Getting into the true complexity of the work allows you to unemotionally refer to "the numbers" versus getting backed into a painful high level defense of why "everything takes so long".
- To generate growing credibility in "the plan", at the next milestone review, make a point of **reconciling the old estimates to correspond with actuals and thereby project updated estimates** (turns out this corresponds very nicely to agile's ["inspect and adapt"](https://sites.google.com/site/agilepatterns/home/inspect-and-adapt) mantra)
- And if an antogonist does press for their preferred alternative project tracking methodology, you might just want to immediately embrace them taking it all over and freeing you from the burden. Make sure to document that formal role assignment decision in the meeting notes =] and then they get to lead all the subsequent project tracking meetings. They will have to pester you for progress updates which is still annoying but must be done one way or the other. In my experience, if you really are more productive in the developer realm, let somebody else take this. Fussing over how to communicate the current state for every project status meeting is a huge distraction.


## References

- [The different kinds of _Percent Complete_](https://www.office-forums.com/threads/complete-vs-wok-complete-vs-physical-complete.68544/#post-186014)
  - `% Complete` - deals with time
  - `% Work Complete` - deals with man-hours
  - `% Physical Complete` - deals with physical progress ...
      - in Development land, "physical" of course gets very abstract and therefore makes it fun deciding where to draw the line on what is the smallest "thing" to be a trackable task...
      - if you're looking for concrete examples - as mentioned above, functional bundles like screens, stored procedures and classes are granular enough things typically worthy of tracking completion... start there and hopefully you'll start to see the things you are naturally drawn to

![image](/images/uploads/2010/ms-project-101-for-developers-thumbnail.png)
