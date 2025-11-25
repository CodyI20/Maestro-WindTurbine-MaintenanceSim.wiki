# About the system
## Summary

The Tutorial System is a fully data-driven, event-driven, and designer-friendly framework that handles multi-step tutorials in Unreal Engine without requiring any modification to existing gameplay classes.

The system is built for scalability, modularity, reusability, and AAA-quality decoupling, ensuring that gameplay remains untouched while tutorials evolve completely independently.

All tutorial logic is defined in Data Assets, and each step can react to game events, spawn logic, modify level actors, play sounds, hide/show elements, or call custom events on actors—all without editing or coupling any gameplay code.

## Core features

- Data-driven tutorial steps

- Step-based event completion using an enum

- Optional step-start / step-complete actions

- Decoupled input listeners for Enhanced Input

- Step observers such as the rope-landing trigger actor

- Central tutorial manager which orchestrates progression

- Zero modifications to gameplay classes

- Supports any number of tutorial steps or event types

<img width="1700" height="400" alt="Climbing tutorial step data asset" src="https://github.com/user-attachments/assets/70d17950-7fbf-4504-8e0a-aeb154ccd8ee" />

# Design

This system was architected around the principle of maximal decoupling and reusability.

## Data assets as source of truth

Each tutorial step exists as a standalone BP_TutorialStep Data Asset. These assets define:

- Step Name

- Expected Event (Enum)

- StepStarted Actions (Array)

- StepCompleted Actions (Array)

This means:

- The tutorial sequence can be rearranged without touching logic

- Steps can be reused across levels

- Steps are easily editable by designers

## Event-driven progression

A global tutorial function library passes gameplay-independent events to the manager:

`TriggerTutorialEvent_Global(E_TutorialEvent Event)`

The manager validates:

1. Is the tutorial currently running?

2. Does the current step expect this event?

If true → step completes → next step begins.

This removes any direct link from gameplay classes to tutorial logic.

## Decoupled gameplay observers (triggers)

The system uses observer actors/actor components or trigger actors (e.g., RopeLandingTrigger) to detect gameplay-specific conditions outside of core gameplay classes.

Example:
`UIStepCheckComponent` detects when the player interacts with the "Press me" button on the UI via the global `TutorialPressMeButtonPressed` event.

This enables:

- Reusable observation logic

- No changes in existing rope or player climbing systems

- Ability to scale to any number of tutorial scenarios

## Step actions

Each is fully described in a struct.

<img width="1243" height="178" alt="image" src="https://github.com/user-attachments/assets/8c5870b5-7cb0-444e-8542-34ac314d2d12" />

They are interpreted by the tutorial manager via the `ExecuteAction` function and serve as an easy interface that aids in choosing what happens to elements inside the level.

# Software architecture principles followed

This system is consciously built around clean software engineering principles.

## Decoupling (inversion of dependencies)

Gameplay does not depend on tutorials.

Tutorials depend on events and observers.

- No gameplay class references the tutorial system

- No modification to exisiting classes, with the exception of event calls.

- Tutorial-specific logic lives in independent actors / actor components

- Data Assets define progression rather than code

- Gameplay can ship without the tutorial system.

## Single responsibility principle (SRP)

- TutorialManager → Orchestrates tutorial state

- TutorialStep → A data definition container

- Step Actions → Describe environmental modifications

- Trigger Actors → Detect specific gameplay situations

- UI / Audio / Scene Actors → Respond via actions or interfaces

Each has one clear job and nothing else.

## Open/Closed Principle (OCP)

You can add:

- New actions

- New event types

- New detection triggers

- New data assets

- New levels

without modifying internal code or breaking existing steps.

## Data-Driven Design

All tutorial content lives in Data Assets.

Designers can:

- Add new steps

- Reorder steps

- Change expected events

- Add or remove actions

- Create new tutorial variants

All without code.

## Event-Oriented Architecture

Events (`TutorialEvent`) decouple:

- The detection of an action

- From the tutorial logic

- From the level behaviors

- From actor state changes

This massively improves maintainability.

## Scalability through composition

Instead of subclassing or adding logic to gameplay classes, the system uses:

- Trigger actors

- Input listeners

- Data assets

- A Manager system

This allows any piece to be reused in future projects or levels.

# How this system enables efficient development

Below is a concrete breakdown of how the system speeds up iteration

## Designers can build entire tutorials without programmer help

A designer can create a new tutorial step by:

1. Creating a new Data Asset

2. Selecting ExpectedEvent = `ClimbingStepComplete`

3. Adding StepCompletedActions:

  - HideActor → “TutorialWall”

  - PlaySound → “Success_Woosh”

  - CallActorEvent → “Door.Open()”

No Blueprints.

No logic.

No code.

## Adding new tutorials does not touch gameplay code

A new interaction type is needed:

- Programmer adds a single new enum entry

- Designers add the new step

- Trigger actor detects it

- TutorialManager already knows what to do

Zero gameplay changes.

## Fully reusable in any level

Steps are defined in Data Assets, trigger actors are reusable, and actions are reference-driven.

The system can be dropped into:

- Any tutorial map

- Any onboarding mission

- Any interactive demo level

- Any future project

## Scales to large tutorial sequences

Because steps only depend on events and actions, you can build 40+ step sequences (like AAA open-world games do) without collapsing under complexity.

## Extendable without risk

- New action types → add new enum entry + execution logic

- New step types → add enum events

- New detectors → place new trigger actors

- Complex behaviors → add interface implementation per actor

No risk of regression in existing behavior.

## Polished AAA feel with minimal work

- Trigger actors allow highly specific detection (e.g. rope landing)

- Actions allow instant or delayed reactions (audio, animation, fade outs)

- No system slows down iteration

- Designers remain in control of pacing and polishing