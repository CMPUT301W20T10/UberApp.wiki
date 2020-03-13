# Introduction
This document serves as a complete definition of Team 10's coding standards for the Java programming language (based off the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) with some modifications).

Like other programming style guides, the issues covered span not only aesthetic issues of formatting, but other types of conventions or coding standards as well. However, this document focuses primarily on the hard-and-fast rules that we follow universally, and avoids giving advice that isn't clearly enforceable (whether by human or tool). 

## Terminology Notes
In this document, unless otherwise clarified:
<ol>
<li> The term <i>class</i> is used inclusively to mea__n "ordinary" class, enum class, interface or annotation type (<i>@interface</i>)</li>
<li> The term <i>member</i>(of a class) is used inclusively to mean a nested class, field, method or <i>constructor</i>, that is, all top-level contents of a class except initializes and comments</li>
<li> The term <i>comment</i> always refers to <i>implementation</i> comments. we do not use the phrase "documentation comments", instead using the common term "Javadoc"</li>
</ol>
Other "terminology notes" will appear occasionally throughout the document

## Guide notes
Example code in the document is <strong>non-normative.</strong> That is, while the examples are in the proper style, they may not illustrate the <i>only</i> stylish way to represent the code. Optional formatting choices made in examples should not be enforced as rules.

# Source File Basics
## File name
The source file name consists of case-sensitive name of the top-level class it contains (of which there is exactly one), plus the ".java" extension.

## File encoding: UTF-8
Source files are encoded in <strong>UTF-8</strong>

## Special characters
### Whitespace characters
Aside from the line terminator sequence, the ASCII horizontal space character (0x20) is the only  whitespace character that appears anywhere in a source file. This implies that
<ol>
<li> All other whitespace chartacters in string and character literals are escaped </li>
<li> Tab characters are <strong>not</strong> used for indentation </li>
</ol>
Note: IntelliJ IDEA or Android Studio automatically converts the tab presses into spaces so this should not be a concern.

### Special escape sequences
For any character that has a special escape sequence (\b, \t, \n, \f, \r, \", \', and \\), that sequence is used rather than the corresponding octal(eg. \012) or Unicode (eg. \u000a) escape.

# Source File Structure
A source file consists of, <strong>in order</strong>:
<ol>
<li> License or copyright information, if present </li>
<li> Package statement</li>
<li> Import statements</li>
<li> Exactly one top-level class</li>
</ol>
<strong>Exactly one blank line</strong> separates each section that is present.

## License or copyright information, if present
If license or copyright information belongs in a file, it belongs here.

## Package statement
The package statement is <strong>not line-wrapped</strong>. The column limit does not apply to package statements.

## Import statments
### No wildcard imports
<strong>Wildcard imports</strong>, static or otherwise, <strong>are not used.</strong>

### No line-wrapping
Import statements are <strong>not line-wrapped.</strong> The column limit does not apply to import statements.

### Ordering and spacing
Imports are ordered as follows:
<ol>
<li> All static imports in a single block </li>
<li> All non-static imports in a single block </li>
</ol>
If there are both static and non-static imports, a single blank line separates the two blocks. There are no other blank lines between import statements.
<br>
Within each block the imported banes appear in ASCII sort order (Android Studio and IntelliJ IDEA does this automatically when selecting "organize imports")

### No static import for classes
Static import is not used for static nested classes. They are imported with normal imports.

## Class declaration
### Exactly one top-level class declaration
Each top-level class resides in a source file of its own.

### Ordering of class contents
The order you choose for the members and initializes of your class can have a great effect on learnability. However, there's no single correct recipe for how the do it; different classes may order their contents in different ways.
<br>
What is important is that each class uses <strong>some logical order,</strong> which its maintainer could explain if asked. For example, new methods are not just habitually added to the end of the class, as that would yield "chronologically by date added" ordering, which is not a logical ordering.

#### Overloads: never split
When a class has multiple constructors, or multiple methods with the same name, those appear sequentially, with no other code in between (not even private members).


