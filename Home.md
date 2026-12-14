# cbsLib: Command-Based Scheduler

cbsLib is a command-based framework for VEX V5 robots on [PROS](https://pros.cs.purdue.edu/), modeled on FRC's [WPILib command-based framework](https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html). Subsystems own the hardware, commands describe what the robot does, a scheduler decides what runs, and controller buttons are bound to commands. PROS is its only dependency.

If you've used WPILib's command framework, this will feel familiar: `robot.cpp` is your `RobotContainer`, `globals.h` is your `Constants`, and `main.cpp` is your `Robot` class.

## Where to start

New to cbsLib? Follow these in order:

1. [Installation](Installation): add the depot and install the framework into a PROS project.
2. [Tutorial 1: Getting Started](Tutorial-1-Getting-Started): a tour of the project you just made.
3. Work through the rest of the tutorials, ending with [Tutorial 5: Autonomous](Tutorial-5-Autonomous).

Then use the [Command-Based Programming](What-Is-Command-Based) pages to go deeper, and the reference pages when you need a detail.

## Sections

| Section | What's in it |
|---|---|
| [Installation](Installation), [Upgrading](Upgrading) | Getting the framework into a project and keeping it up to date |
| [Tutorials](Tutorial-1-Getting-Started) | Step by step, from an empty project to driver control and an autonomous routine |
| [Command-Based Programming](What-Is-Command-Based) | How commands, compositions, subsystems, bindings and the scheduler work, and how to structure a project |
| [Watchdog](Watchdog) | The optional extension that reports slow scheduler loops |
| Reference | [Make targets](Make-Targets), [project layout](Project-Layout), [naming conventions](Naming-Conventions) and the [API reference](API-Reference) |
| [FAQ](FAQ) | Common questions and problems |

## Getting help

Ask questions in [Discussions](https://github.com/KSUBlackSquirrel/cbsLib/discussions) and report bugs in [Issues](https://github.com/KSUBlackSquirrel/cbsLib/issues). To work on cbsLib itself, see [CONTRIBUTING.md](https://github.com/KSUBlackSquirrel/cbsLib/blob/stable/CONTRIBUTING.md).

This wiki is published from [`docs/wiki/`](https://github.com/KSUBlackSquirrel/cbsLib/tree/stable/docs/wiki) in the repository, so changes to it go through a pull request like any other change.
