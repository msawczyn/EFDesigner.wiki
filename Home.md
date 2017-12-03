# Entity Framework Designer
Entity Framework visual design surface and code-first code generation for EF6, Core and beyond.

This Visual Studio 2017 extension adds a new file type (.efmodel) that allows for visual design of persistent classes. Inheritance, unidirectional and bidirectional associations are all supported. Enumerations are also included in the visual model, as is the ability to add text blocks to explain potentially arcane parts of your design. T4 files are used to generate code-first DBContext and POCO class files for both EF6 and EFCore, and these can be modified to generate your own particular style.

If you are used to the Entity Framework visual modeling that came with prior versions of Visual Studio, you'll be pretty much at home. The goal was to duplicate at least those features and, in addition, all the things that annoyed me for their not being there. Things like
- the ability to show and hide parts of the model
- easy customization of generated output
- class nodes that can be colored to visually group the model
- different concerns that can be generated into different subdirectories (entities, enums, dbcontext)
- entities by default being generated as partials so the default code can be easily modified
- string length, index flags, required attributes and other properties being available in the designer
- plus many other tiny bits that kept getting under my skin.

One of my biggest annoyances with EF has been the completely disparate approaches in code-first, model-first and database-first. There is no logical reason why these approaches couldn't center around a common, easily used core. [Simon Hughes](#https://github.com/sjh37) has been doing a great job with his [EntityFramework-Reverse-POCO-Code-First-Generator](#https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator) project, and this extension aims to continue that momentum with visual modeling, centering everything on what's been commonly called "code-first" EF. Because, frankly, the CSDL, SSDL and MSL are implementation details that a good tool should abstract away.

This README is going to take a while to finish, but I wanted to get the project out so folks could kick the tires and let me know what needs fixing. It's been used in production (i.e., generating code for real projects) for quite a while, but more eyes and different approaches are always good.

## Contents

- [Installation](https://github.com/msawczyn/EFDesigner/wiki/Installation)
- [Using the designer](https://github.com/msawczyn/EFDesigner/wiki/Using-the-designer)
  - [T4 Templates](https://github.com/msawczyn/EFDesigner/wiki/Templates)
  - [Design Surface](https://github.com/msawczyn/EFDesigner/wiki/Designer)
    - [Entities](https://github.com/msawczyn/EFDesigner/wiki/Entities)
    - [Associations](https://github.com/msawczyn/EFDesigner/wiki/Associations)
    - [Inheritance](https://github.com/msawczyn/EFDesigner/wiki/Inheritance)
    - [Enums](https://github.com/msawczyn/EFDesigner/wiki/Enumerations)
    - [Comments](https://github.com/msawczyn/EFDesigner/wiki/Comments)
- [Development](https://github.com/msawczyn/EFDesigner/wiki/Development)
- [License](https://github.com/msawczyn/EFDesigner/wiki/License)