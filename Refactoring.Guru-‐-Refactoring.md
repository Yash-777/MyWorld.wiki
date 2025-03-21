[**Refactoring.Guru**](https://refactoring.guru/) makes it easy for you to discover everything you need to know about refactoring, design patterns, SOLID principles, and other smart programming topics.



-----

#### Refactoring

| **Diagrammatic** _refers to something represented with diagrams._  | **Theoretical** _refers to something based on theory or abstract reasoning._ |
| :-- | :-- |
| ![image](https://github.com/user-attachments/assets/03a779b1-a876-4b7d-874c-f678a0e9922a) | **Refactoring** _is a systematic process of improving code without creating new functionality. Refactoring transforms a mess into clean code and simple design._ <br/><br/><br/>**Why Refactor?**<br/>The more lines found in a method, the harder it’s to figure out what the method does. This is the main reason for this refactoring.<br/>_Besides eliminating rough edges in your code, extracting methods is also a step in many other refactoring approaches._ |

**[Refactoring Process](https://refactoring.guru/refactoring/how-to)** Performing refactoring step-by-step and running tests after each change are key elements of refactoring that make it predictable and safe.<br/>_Refactoring should be done as a series of small changes, each of which makes the existing code slightly better while still leaving the program in working order._

Checklist of refactoring done right way
- [x] The code should become cleaner.
- [x] New functionality shouldn’t be created during refactoring.
- [x] All existing tests must pass after refactoring. Use [BDD-style](https://refactoring.guru/refactoring/bdd) tests.

<details>
  <summary>Code Smells</summary>

Code smells are indicators of problems that can be addressed during refactoring. Code smells are easy to spot and fix, but they may be just symptoms of a deeper problem with code.

| **Diagrammatic** representation | **Theoretical** _refers to something based on theory or abstract reasoning._ |
| :-- | :-- |
| ![image](https://github.com/user-attachments/assets/9066569f-9425-493a-b783-389933599ee3) |  [**Bloaters**](https://refactoring.guru/refactoring/smells/bloaters) _are code, methods and classes that have increased to such gargantuan proportions that they are hard to work with. Usually these smells do not crop up right away, rather they accumulate over time as the program evolves (and especially when nobody makes an effort to eradicate them)._<br/><br/><ul><li> [**Long Method**](https://refactoring.guru/smells/long-method) _A method contains too many lines of code. Generally, any method longer than ten lines should make you start asking questions._<li> [**Large Class**](https://refactoring.guru/smells/large-class) _A class contains many_ <code>fields/methods/lines</code> _of code._<li> [**Primitive Obsession**](https://refactoring.guru/smells/primitive-obsession) <ul><li> Use of primitives instead of small objects for simple tasks (such as currency, ranges, special strings for phone numbers, etc.)<li> Use of constants for coding information (such as a <code>constant USER_ADMIN_ROLE = 1</code> for referring to users with administrator rights.) <li>Use of string constants as field names for use in data arrays.</ul> <li>[**Long Parameter List**](https://refactoring.guru/smells/long-parameter-list) _More than three or four parameters for a method._<li>[**Data Clumps**](https://refactoring.guru/smells/data-clumps) _Sometimes different parts of the code contain identical groups of variables (such as parameters for connecting to a database). These clumps should be turned into their own classes._ </ul> |
| ![image](https://github.com/user-attachments/assets/c806facd-9c4a-41cc-83ba-122300c3f19a) | [**Object-Orientation Abusers**](https://refactoring.guru/refactoring/smells/oo-abusers) _All these smells are incomplete or incorrect application of object-oriented programming principles._<br/><br/><ul><li> [Switch Statements](https://refactoring.guru/smells/switch-statements) You have a complex <code>switch operator</code> or <code>sequence of if statements</code>.<li> [Temporary Field](https://refactoring.guru/smells/temporary-field) Temporary fields get their values (and thus are needed by objects) only under certain circumstances. Outside of these circumstances, they’re empty.<li> [Refused Bequest](https://refactoring.guru/smells/refused-bequest) If a subclass uses only some of the methods and properties inherited from its parents, the hierarchy is off-kilter. The unneeded methods may simply go unused or be redefined and give off exceptions.<li> [**Alternative Classes with Different Interfaces**](https://refactoring.guru/smells/alternative-classes-with-different-interfaces) Two classes perform identical functions but have different method names.</ul> |
| ![image](https://github.com/user-attachments/assets/7d56023f-d3fe-4924-b47b-95b521bdd1e4) | [**Change Preventers**](https://refactoring.guru/refactoring/smells/change-preventers) _These smells mean that if you need to change something in one place in your code, you have to make many changes in other places too. Program development becomes much more complicated and expensive as a result._ <br/><br/><ul><li> [Divergent Change](https://refactoring.guru/smells/divergent-change) _You find yourself having to change many unrelated methods when you make changes to a class. For example, when adding a new product type you have to change the methods for finding, displaying, and ordering products._<li> [Shotgun Surgery](https://refactoring.guru/smells/shotgun-surgery) _Making any modifications requires that you make many small changes to many different classes._ <li> [Parallel Inheritance Hierarchies](https://refactoring.guru/smells/parallel-inheritance-hierarchies) _Whenever you create a subclass for a class, you find yourself needing to create a subclass for another class._</ul> |
| ![image](https://github.com/user-attachments/assets/46e3580d-ccc0-4f5c-a43e-77c9c08292e2) | [**Dispensables**](https://refactoring.guru/refactoring/smells/dispensables) A dispensable is something pointless and unneeded whose absence would make the code cleaner, more efficient and easier to understand.<br/><br/><ul><li> [Comments](https://refactoring.guru/smells/comments) A method is filled with explanatory comments.<li> [Duplicate Code](https://refactoring.guru/smells/duplicate-code) Two code fragments look almost identical.<li> [Lazy Class](https://refactoring.guru/smells/lazy-class) Understanding and maintaining classes always costs time and money. So if a class doesn’t do enough to earn your attention, it should be deleted.<li> [Data Class](https://refactoring.guru/smells/data-class) A data class refers to a class that contains only fields and crude methods for accessing them (getters and setters). These are simply containers for data used by other classes. These classes don’t contain any additional functionality and can’t independently operate on the data that they own.<li> [Dead Code](https://refactoring.guru/smells/dead-code) A variable, parameter, field, method or class is no longer used (usually because it’s obsolete).<li> [Speculative Generality](https://refactoring.guru/smells/speculative-generality) There’s an unused class, method, field or parameter.</ul> |
| ![image](https://github.com/user-attachments/assets/accdd972-6af8-48df-86e5-ba0476680503) | [**Couplers**](https://refactoring.guru/refactoring/smells/couplers) All the smells in this group contribute to excessive coupling between classes or show what happens if coupling is replaced by excessive delegation.<br/><br/><ul><li> [Feature Envy](https://refactoring.guru/smells/feature-envy) A method accesses the data of another object more than its own data.<li> [Inappropriate Intimacy](https://refactoring.guru/smells/inappropriate-intimacy) One class uses the internal fields and methods of another class.<li> [Message Chains](https://refactoring.guru/smells/message-chains) In code you see a series of calls resembling <code>$a->b()->c()->d()</code><li> [Middle Man](https://refactoring.guru/smells/middle-man) If a class performs only one action, delegating work to another class, why does it exist at all?</ul> |

</details>

<details>
  <summary>Refactoring Techniques</summary>


</details>


------

#### Design Patterns
Design Patterns are typical solutions to commonly occurring problems in software design. They are blueprints that can be taken and customized to solve a particular design problem in your code.

 * Design Patterns in Java - https://github.com/RefactoringGuru/design-patterns-java
 * All code should meet the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)