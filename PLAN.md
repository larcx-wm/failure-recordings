# Failure recordings

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Supply recordings of physical things going wrong, with the action just before, for world-model training.

## Has anyone done it?
Taken. Yes, for free: AgiBot gives away real-robot recordings that deliberately include missed grasps, collisions, drops and splashes, and names world models as a use. Aktoria and Roborax also sell robot failure recordings for robot models in general.

## What is still missing
Real-robot recordings of the same starting scene with several different actions and the true result of each, across many objects and sites, sold to world-model teams. Costly physical failures such as spills, crushing and jams also have no supplier aimed at world models that I could find. No world-model team was found publicly buying failure recordings. One Chinese-language search found no dedicated supplier either.

## The simplest thing people would do instead
Take your own successful runs, nudge the actions so they fail, and record what happens in a simulator or on your own robot; also keep the failed runs you already produce.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
