# Style
### Do:
**1. Type the following using `UpperCamelCase`**
* Classes
* Enums
* Typedefs
* Type Parameters
* Extensions

**2. Type the following using `lower_case_with_underscores`**
* Libraries
* Packages
* Directories
* Source Files
* Import Prefixes 

**3.Type all other names with `lowerCamelCase`**
* Class members
* Top level definition
* Variables
* Parameters
* Constants
* etc.

**4.Capitalize Acronyms longer than 2 letters like words**
* HTTPSFTP v.s HttpsFtp or HttpSftp

### Don't:

**1.Use a leading underscore for members that aren't private**

**2.Use prefix letters**

# Ordering

**Preferred placement of directives**
1. "dart:" imports
2. External "package:" imports
3. Relative imports
4. Other "package:" imports
5. exports

# Formatting

### Comments

* Single-Line comments are denoted with a double slash `//`. These comments are used for quickly describing the functionality of a method

* Multi-Line comments are used when description of functionality is too long for one line, and are enclosed with `/* */`

* Documentation comments are for describing the functionality of files or classes, and are denoted with a triple slash `///`. Consecutive lines of documentation comments are treated like a multi-line comment.

* Flow control statements, such as if statements, should be encased with curly braces `{}`
If the flow control statement fits entirely on one line ( `if (true) counter++;` ) then it is up to the programmer's preference to use curly braces or not. 

### Filenames

Filenames should be written `lower_case_with_underscores`