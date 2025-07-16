#### IntelliJ IDEA

If you’re looking for IntelliJ IDEA in a way that doesn’t require a formal installer (like a .exe or .dmg), but instead can be extracted from a ZIP or tar.gz and run directly, that is actually possible — and it’s the normal way JetBrains distributes it for Linux and also optionally for Windows/macOS.

Here’s how you can get it:

✅ Official portable-style download from JetBrains

 * Go to the official IntelliJ IDEA download page: https://www.jetbrains.com/idea/download/
 * For Windows OS: Click on "Windows" → download the `.zip` version (instead of the `.exe` installer).
 * Extract the archive to a folder of your choice (e.g., `D:\tools\idea`).
 * Go into the `extracted folder → bin → run`: `idea64.exe` (on Windows)

⚠ Important notes:

 * This isn’t fully “portable” because IntelliJ stores some settings, caches, and plugins under your home directory (e.g., `C:\Users\YourName\.IntelliJIdea2025.1`).
 * It still runs without installation — `you don’t need admin rights if you can extract the archive.`

-----

#### [Migrate from Eclipse to IntelliJ IDEA](https://www.jetbrains.com/help/idea/migrating-from-eclipse-to-intellij-idea.html)

Switching from Eclipse to IntelliJ IDEA, especially if you've been using Eclipse for a long time, requires understanding some fundamental differences between the two IDEs, including their [user interfaces](https://www.jetbrains.com/help/idea/migrating-from-eclipse-to-intellij-idea.html#user_interface), [compilation methods](https://www.jetbrains.com/help/idea/migrating-from-eclipse-to-intellij-idea.html#RunningReloadingChanges), [shortcuts](https://www.jetbrains.com/help/idea/migrating-from-eclipse-to-intellij-idea.html#Shortcuts), project configuration and other aspects.

Import an Eclipse project to IntelliJ IDEA﻿

| Welcome screen | Tool windows﻿ | No 'save' button﻿ | Save actions |
| :-- | :-- | :-- | :-- |
| You can import either an Eclipse workspace or a single Eclipse project. To do this, click Open on the Welcome Screen or select <code>File/Open</code> in the main menu. |  Just like in Eclipse, in IntelliJ IDEA you also have tool windows. You can find a full list of all available tool windows at `View/Tool Windows`. Selecting a tool window will open it. Tool windows are also accessible from the tool window buttons on the tool window bars. | IntelliJ IDEA has no Save button. Since in IntelliJ IDEA you can undo refactorings and revert changes from [Local History](https://www.jetbrains.com/help/idea/local-history.html), it makes no sense to ask you to save your changes every time. | If you are an experienced Eclipse user, you are familiar with save actions: the actions triggered automatically on save, such as reformatting code, organizing imports, and so on. <br/> IntelliJ IDEA also features [save actions](https://www.jetbrains.com/help/idea/saving-and-reverting-changes.html#actions-on-save) that you can find and enable in `Settings - Tools - Actions on Save`. |
| ![Welcome screen](https://resources.jetbrains.com/help/img/idea/2025.1/ij_welcome_window.png) | ![Tool windows](https://resources.jetbrains.com/help/img/idea/2025.1/migration_guide_tool_window_bar_2.png) | ![](https://resources.jetbrains.com/help/img/idea/2025.1/migration_guide_save_settings.png) | ![](https://resources.jetbrains.com/help/img/idea/2025.1/actions-on-save.png) |
-----

#### [`Eclipse → IntelliJ IDEA` Common Shortcut Mapping (Windows)](https://www.jetbrains.com/help/idea/migrating-from-eclipse-to-intellij-idea.html#Shortcuts) 

| Eclipse Shortcut            | IntelliJ IDEA Shortcut           | Usage                  | Description                             |
| --------------------------- | -------------------------------- | ---------------------- | --------------------------------------- |
| **Ctrl + L**                | **Ctrl + G**                     | Go to Line             | Jump to a specific line number          |
| **Ctrl + D**                | **Ctrl + Y**                     | **Delete Line**            | Delete the current line                 |
| **Ctrl + Alt + Down Arrow** | **Ctrl + D**                     | Duplicate Line         | Duplicate the current line or selection |
| **Alt + Down Arrow**        | **Shift + Alt + Down**           | Move Line Down         | Move line/selection down                |
| *(Extra)*                   | **Ctrl + /**                     | Line Comment           | Toggle line comment                     |
| *(Extra)*                   | **Ctrl + Shift + F**             | Reformat Code          | Format code according to style          |
| *(Extra)*                   | **Ctrl + Shift + Up/Down**       | Move Statement Up/Down | Move entire code block up/down          |

> Refactorings﻿

The following table maps the shortcuts for the most common refactorings in Eclipse with those in IntelliJ IDEA:

| Eclipse Shortcut            | IntelliJ IDEA Shortcut           | Usage                  | Description                             |
| --------------------------- | -------------------------------- | ---------------------- | --------------------------------------- |
| **Alt + Shift + L**         | **Ctrl + Alt + V**               | Extract Local Variable | Extract expression to local variable    |
| **Alt + Shift + R**         | **Shift + F6**                   | Rename                 | Rename symbol and all references        |

> Navigation﻿

The table below roughly maps the navigation actions available in Eclipse with those in IntelliJ IDEA:

| Eclipse Shortcut            | IntelliJ IDEA Shortcut           | Usage                  | Description                             |
| --------------------------- | -------------------------------- | ---------------------- | --------------------------------------- |
| **Ctrl + Shift + T**        | **Ctrl + N**                     | Open type <br/> Go to Class        | Open any Java class by name             |
| **Ctrl + Shift + R**        | **Ctrl + Shift + N**             | Open resource <br/> Go to File             | Open any file by name (non-Java too)    |
| *(Extra)*                   | **Ctrl + Shift + Alt + N**       | Go to Symbol           | Open any symbol (class, method, field)  |
| *(Extra)*                   | **Ctrl + B** or **Ctrl + Click** | Go to Declaration      | Jump to declaration of symbol           |
| *(Extra)*                   | **Ctrl + E**                     | Recent Files           | Quickly switch between recent files     |
| **Ctrl + O**                | **Ctrl + F12**                   | Quick outline <br/> File Structure      | Show all methods/fields in current file |

Later, when you get used to these navigation options and need more, refer to [Top 5 Navigation Keyboard Shortcuts in IntelliJ IDEA Shortcuts](https://blog.jetbrains.com/idea/2020/09/top-5-navigation-keyboard-shortcuts-in-intellij-idea-shortcuts/).

> Undo﻿

Sometimes, refactorings may affect a lot of files in a project. IntelliJ IDEA not only takes care of applying changes safely, but also lets you revert them. To undo the last refactoring, switch the focus to the [Project tool window](https://www.jetbrains.com/help/idea/project-tool-window.html) and press `Ctrl  + Z`.


#### Eclipse keymap﻿

In **`Settings → Keymap`**, you can choose to use the Eclipse keymap which closely mimics Eclipse shortcuts, in case you don't want to learn new shortcuts:

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/88a4b93d-5cac-44bd-a58a-f4b58b4ad5aa" />


#### Templates﻿ (If using Eclipse keymap﻿ no need to worry)
You may be used to typing main in the editor and then calling code completion to have it transformed into a main method definition. However, IntelliJ IDEA templates are a little different:

<!--StartFragment-->
Template | Eclipse | IntelliJ IDEA
-- | -- | --
Define a main method | `main` | `psvm`
Iterate over an array | for | itar
Iterate over a collection | for | itco
Iterate over a list | for | itli
Iterate over an iterable using foreach syntax | foreach | iter
Print to System.out | sysout | sout
Print to System.err | syserr | serr
Define a static field | static_final | psf

<!--EndFragment-->

> Code completion﻿ (Eg: main + `Ctrl+Space` )

<!--StartFragment-->
Eclipse | IntelliJ IDEA
-- | --
Action | Shortcut | Action | Shortcut
Code completion | `Ctrl+Space` | Basic completion | CtrlSpace

<!--EndFragment-->

----









