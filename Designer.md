# Design Surface

The design surface is where you'll create the visual model of your persistent entities. The properties
you give them here will (or should, if you make changes to the T4 templates) drive the code generation. It represents (and is used to generate) the DbContext class in your project

More than one design surface can be added to your project, just as more than one DbContext can be present. To add a design surface:
- Right-click the project root and select _Add/New Item..._ from the dropdown menu.
- With _Visual C# Items_ selected in the tree to the left, find _EFDesigner_ in the list on the right and select it.
- Rename the file to your liking. The name of the file will become the default name of the generated DbContext, though you can change that later.
- Click _Add_.

Three files will be added to your project:
- [name].efmodel
- [name].efmodel.diagram
- [name].tt

**It's important that these file names stay in sync** should you decide to rename them. In fact, if you do rename them, you'll need to make a manual edit to the .tt to let it know the name of the .efmodel file, since it needs to find that when you want to generate code. 

When the designer is open and selected, the Visual Studio Toolbox will display various items that can be added to the designer.

![toolbox](https://raw.githubusercontent.com/msawczyn/EFDesigner/master/docs/Toolbox.jpg)

| Tool                       | Description                                          |
| :------------------------- | :--------------------------------------------------- |
| Entity                     | A persistent class to be generated |
| Unidirectional Association | A navigation property that only goes one way. The starting class will have a property of the type of the ending class (or a collection of them, depending on cardinality), but not the other way around. |
| Bidirectional Association  | A navigation property that will create properties in classes on both ends. |
| Inheritance                | Standard .NET inheritance (and its associated constraints). Start the line at the derived class and point to bhe base class |
| Comment                    | Add a comment box anywhere on the model |
| Comment Link               | Link an existing comment to an Entity or Enum. Not required since comments can be free-floating, but nice to have if the comment refers to something specific on the diagram. |
| Enum                       | An enumeration to be generated |

## Design Surface Properties

[More to come]


