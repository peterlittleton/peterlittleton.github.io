
Project as of Dec 24, 2026

ORGANize Inc. is a first-person incremental puzzle/cleaning game about putting a space station's employees back together. A disaster left them in pieces, and the player is the Biological Asset Recovery robot tasked to bring them back as efficiently as possible by sorting and organizing the components of each employee.

**Role:** game design and creative direction

**Engine:** Godot 4.8

**Status:** began 12/7/26, in early prototyping

## World and tone

The station is a HustleCorp™ Ltd. LLC GmbH Agent Live-Work Unit in orbit in the Pendra system. The employees within have the most glamorous jobs: accounting, sales, customer support, you get the idea. It's staffed by both aliens and cyborgs, who are now in need of a helping hand. Each employee has a different blood color, with some employee's fluids being oil or coolant instead.

The tone is fully making fun of corporate culture as it would look in the distant future ad the player completes a menial, but satisfying, task. The player receives passive-aggressive emails from their company representative regarding their progress and efficiency, there's a bloody poster on the wall depicting an alien kitten hanging from a clothesline, and while employee personalities differ, most are jaded and seem like they're used to this sort of thing.

Along with the corporate satire elements, the mess itself is comedic. Employee fluids are bright colors, making the station look as if a clown ate some gas station shrimp. Put the wrong head in a reconstitution pod, and the machine spits it back out onto the ground with a bloody splat.

The player earns money by processing fluids and organizing parts, and progresses through a tree of 200+ upgrades, going from their bare robot hands, to some rags, a mop, some vacuums, and ending up with a powerful and versatile handheld siphon beam. Or a toothbrush, for anyone who wants to suffer. Magnetic soles to walk on walls and ceilings, portable tanks to hold and sort fluid, automatic cleaning bots, tech powers to help organize parts, and much more.

## The puzzle: identifying the employees

The puzzle element comes with narrowing down how to organize employee parts and fluids into the reconstitution pods. Employee parts are also color-coded, like the fluids to which they belong. Each employee has a dossier of employee information, that is collected throughout the game via station terminals and physical clues found in the environment in the player's Employee Database menu. This information is used to determine which parts and fluids go where. As extra hints, the player can also ask employees they've successfully revived what they remember about their coworkers.

Players can brute force the puzzle element if they so choose. I am a big proponent of player agency. But guessing is the hard way, in the end. Even knowing what a specific alien looks like is not the whole answer; there are sometimes multiple employees of the same species on the station. Late-game automation upgrades only use what the player has already proven through the employee database, to preserve the puzzle element.

## Fluids: every drop is real

A certain amount of each fluid scattered all over the station is required to be deposited for the reconstitution pod to complete its work. No one fluid can be completely destroyed until its owner is revived, so the player can't softlock.

To help this, the player has ways to make their own messes. Thrown parts splat fluids where they land, stepping in wet fluid leaves a trail of footprints, all of which is real fluid that cleaning tools can collect. Mixed fluids are separated at a static Centrifuge machine that sorts it out over time. 

The game ends when every employee is revived, and the station is fully clean.

Color matters a lot in this game, so much thought has been put into accessibility options. Fluids have alphanumeric codes assigned to them that the player can see from the beginning, along with optional colorblind-accessible patterns displayed on the fluids' surface.

## Writing: still in progress

There is no formal script for the game yet. What exists is the world around the game, and the ideas for where the writing will be. Each will be a joke, a worldbuilding lore drop, a piece of information for the puzzle, or all three. 

Here's an intro message that the player sees upon starting the game and logging into their in-game mail:

Operator Designation: (Steam Name)

**Congratulations!** As part of your [**Level 1 Somnolent Non-key Operator of Remote Effector Robots**] employment agreement with ORGANize Inc.™, your consciousness has been drafted for dispatch and remote labor while your body remains asleep. Do not worry! When you wake in the morning, the important work you did will feel like nothing more than a dream! Please review the details of your assignment below.

Client: **HustleCorp™ Ltd. LLC GmbH**

You have been dispatched to a **HustleCorp™ Agent Live-Work Unit** in orbit in the Pendra system. All biological assets aboard the station have been deemed unable to continue their assigned duties. Begin efficient reconstitution of the assets within. 

You have been provided with a complementary Tier 1 Reconstitution Agent package, containing:

1x  ORGANize Inc.™ Reconstitution Asset Mechanical Avatar - ID#7083
1x  ProtoCall Genetics™ Bodily Fluid Sorter - Base Model

**Hagatha Bemo**
HR Associate
ORGANize Inc.

## The project now

I've spent most of my time brainstorming ideas about the game design and story aspects. The in-engine prototypes so far are mostly core physical components: movement, part management, cleaning, and fluid behavior. Cleaning tools each have a unique shape, from your bare hand to the Ultimop, which is basically a weed whacker but with mops instead.

The upgrade system is designed, but not yet built. The station's physical design and the script come once I have a more solid picture of the gameplay.

I lead the game's direction, and make the decisions on design and gamefeel. I utilize AI agents to write the majority of the code for prototyping. All worldbuilding and story is fully written by me, including this document.
