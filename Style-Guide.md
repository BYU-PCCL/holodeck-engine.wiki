This style guide is an adapted version of the [UE4 Coding Standard](https://docs.unrealengine.com/latest/INT/Programming/Development/CodingStandard/), filling in missing gaps where necessary.

# General Notes
* Code is read much more than it is written - design with the public interface in mind.

# Names
* All class names and variable names follow upper camel case. For example, Health and UPrimitiveComponent, but not lastMouseCoordinates or delta_coordinates.
* Type names are prefixed with an additional upper-case letter to distinguish them from variable names. For example, FSkin is a type name, and Skin is an instance of a FSkin.
  * Template classes are prefixed by T.
  * Classes that inherit from UObject are prefixed by U.
  * Classes that inherit from AActor are prefixed by A.
  * Classes that inherit from SWidget are prefixed by S.
  * Classes that are abstract interfaces are prefixed by I.
  * Enums are prefixed by E.
  * Boolean variables must be prefixed by b (e.g. "bPendingDestruction", or "bHasFadedIn").
  * Most other classes are prefixed by F, though some subsystems use other letters.
  * Typedefs should be prefixed by whatever is appropriate for that type: F if it's a typedef of a struct, U if it's a typedef of a UObject etc.
* Type and variable names are nouns.
* Method names are verbs that describe the method's effect, or describe the return value of a method that has no effect.
* Constants are upper case words separated with underscores. For example, MAX_YAW_RATE or FILE_PATH

# Includes
* `#pragma once` should come before any includes.
* The first include should be "Holodeck.h"
* The next section are any c/c++ std library headers e.g. `#include <string>`
* The final section should be all UE related headers and project class headers.
* The final include must be the generated.h header.
* All sections are broken with a blank line, and all includes within their sections should be alphabetical.

# Code Blocks
* Curly braces start on the same line as the code block. This is true for classes, functions, and so on. For example:
```
class Holodeck_API HolodeckSharedMemory {
...
};
```
* If else blocks should continue directly one from each other:
```
if {
...
} else {
...
}
```
* Prefer no curly braces for one line code block, except when:
  * Adding curly braces makes the code more readable.
  * Previous related blocks used curly braces (as in the if else case above)

# Comments
* Have a larger emphasis on self-documenting code over comments.
* Use comments to explain why the code is written the way it is where necessary.
* Do not comment bad code, rewrite it.
* Use JavaDoc style for commenting classes. See [UE4 Coding Standard](https://docs.unrealengine.com/latest/INT/Programming/Development/CodingStandard/)
* Where necessary, leave todos in the code. For example: `// TODO(josh) : Comment explaining the TODO`

# Keywords
* Use nullptr over NULL macro.
* Use of const where necessary is strongly encouraged - it is both documentation and a compiler directive.
* Use override where necessary. Do not use virtual when using override.

# Pointers
* Use of unique_ptr is strongly encouraged. One object should own the pointer, and other classes may also hold the pointer. If another class has a pointer to the object but it isn't owned, there should be a "not owned" comment in the .h file.
* Do not use shared_ptr. Instead, use unique_ptr for the owner, and the other can have a regular pointer but doesn't own the object.

# Whitespace
* Use tab for indents within code blocks.
* Files should all end with exactly one blank line.
* There should be one blank line between functions.