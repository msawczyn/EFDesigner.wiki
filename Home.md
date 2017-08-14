# Welcome to the EFDesigner wiki!

## An Entity Framework design surface and code generation for EF6, Core and beyond.

This Visual Studio 2017 extension adds a new file type (.efmodel) that allows for visual design of persistent classes. Inheritance, unidirectional and bidirectional associations are supported.
Enumerations are also included in the visual model, as is the ability to add text blocks to explain potentially arcane
parts of your design. It was built using the DSL (domain-specific language) tooling in Micosoft's Modeling SDK for Visual Studio 2017.

If you are used to the EF visual modeling that comes with VStudio, you'll be pretty much at home.
The goal was to duplicate at least those features and, in addition, 
all the things that annoyed me for their not being there. Things like 
- the ability to show and hide parts of the model
- easy customization of generated output
- class nodes can be colored to visually group the model
- different concerns can be generated into different subdirectories (entities, enums, dbcontext)
- entities by default are generated as partials so the default code can be easily modified
- string length, index flags, required attributes and other properties available in the designer

and many other tiny bits that kept getting under my skin.

Code generation is completely customizable via T4 templates. Included is a template that targets EF6 and generate code-first fluent API for the DbContext, and POCO classes for the modeled classes.
Also included is a T4 for EFCore, but it's not currently active since I haven't had the chance to get my head around the differences yet (lightly veiled hint for someone to step in and flesh it out).

One of my biggest annoyances with EF has been the completely disparate approaches in code-first, model-first and database-first. There is no logical reason why these approaches couldn't center
around a common, easily used core. [Simon Hughes](#https://github.com/sjh37) has been doing a great job with his [EntityFramework-Reverse-POCO-Code-First-Generator](#https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator) project,
and this extension aims to continue that momentum with visual modeling, centering everything on what's been commonly called "code-first" EF. 
Because, frankly, the CSDL, SSDL and MSL are implementation details that a good tool should abstract away.
