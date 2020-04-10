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
3. Other "package:" imports
4. exports

# Formatting

### Comments

It is preferred to begin documentation comments with three slashes: `///`. Using `///` on consecutive lines has the same effect as a multi-line comment.

### Filenames

Filenames should be written `lower_case_with_underscores`