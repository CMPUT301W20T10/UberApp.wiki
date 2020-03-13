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

# Formatting
<strong>Terminology Note:</strong> <i>block-like construct</i> refers to the body of a class, method or constructor. Note that any array initializer may optionally be treated as if it were a block-like construct.

## Braces
### Braces are used where optional
Braces are used with if, else, for, do and while statements, even when the body is empty or contains only a single statement.

### Nonempty blocks: K & R style
Braces follow the Kernighan and Ritchie style ("Egyptian brackets") for non-empty blocks and block-like constructs:
<ul>
<li> No line breaks before the opening brace.</li>
<li> Line break after the opening brace.</li>
<li> Line break before the closing brace. </li>
<li> Line break after the closing brace, <i>only if</i> that brace terminates a statement or terminates the body of a method, constructor, or <i>named</i> class. For example, there is no line break after the brace if it is followed by else or a comma.</li>
</ul>
Examples:

```java
return () -> {
    while(condition()) {
        method();
    }
};

return new MyClass() {
    @Override
    public void method() {
        if (condition()) {
            try {
                something();
            } catch (Exception e) {
                recover();
            }
        } else if (otherCondition()) {
            somethingElse();
        } else {
            lastThing();
        }
    }
};

```

A few exceptions for enum classes are given in the Enum classes section

### Empty blocks: may be concise
An empty block or block-like construct may be in K & R style. Alternatively, it may be closed immediately after it is opened, with no characters or line break in between ( {} ), <strong>unless</strong> it is part of a multi-block statement (one that directly contains multiple blocks: if/else or try/catch/finally).

Examples:

```java
// This is acceptable
void doNothing() {}

// This is equally acceptable
void doNothing() {
}

// This is not acceptable: No concise empty blocks in a multi-block statment
try {
    doSomething();
} catch(Exception e) {}

```

## Block indentation: +4 spaces
Each time a new block or block-like construct is opened, the indent increases by four spaces. When the block ends, the intent returns to the previous indent level. The indent level applies to both code and comments throughout the block.

## One statement per line
Each statement is followed by a line break.

## Column limit: 100
Java code has a column limit of 100 characters. A "character" means any Unicode code point. Except, as noted below, any line that would exceed this limit must be line-wrapped, as explained later.
<br>
Each Unicode code point counts as one character, even if its display width is greater or less. For example, if using fullwidth characters, you may choose to wrap the line earlier than where this rule strictly requires.


Exceptions:
<ol>
<li> Lines where obeying the column limit is not possible (for example, a long URL in Javadoc, or long JSNI method reference) </li>
<li> package and import statements </li>
<li> Command lines in a comment that may be cut-and-pasted into a shell </li>
</ol>

## Line-wrapping
<strong>Terminology Note:</strong> When code that might otherwise legally occupy a single line is divided into multiple lines, this activity is called line-wrapping
<br>
There is no comprehensive, deterministic formula showing exactly how to line-wrap in every situation. Very often there are several valid ways to line-wrap the same piece of code.
<br><br>
<strong>Note:</strong> While the typical reason for line-wrapping is to avoid overflowing the column limit, even code that would in fact fit within the column limit may be line-wrapped at the author's discretion.
<br><br>
<strong>Tip:</strong> Extracting a method or local variable may solve the problem without the need to line-wrap.

### Where to break
The prime directive of line-wrapping is: prefer to break at a <strong>higher syntactic level</strong>. Also:
<ol>
<li> When a line is broken at a <i>non-assignment</i> operator the break comes before the symbol. (Note that this is not the same practice used for other languages, such as C++ and JavaScript)
<ul>
<li>This also applies to the following "operator-like" symbols:
<ul>
<li> the dot separator ( . ) </li>
<li> the two colons of a method reference ( :: ) </li>
<li> an ampersand in a type bound ( <T extends Foo & Bar> ) </li>
<li> a pipe in a catch block ( catch (FooException | BarException e) )</li>
</ul></li>
</ul></li>
<li> When a line is broken at an assignment operator the break typically comes after the symbol, but either way is acceptable 
<ul>
<li> This also applies to the "assignment-operator-like" colon in an enhanced for ("foreach") statement. </li>
</ul></li>
<li> A method or constructor name stays attached to the open parentheses( ( ) that follows it.</li>
<li> A comma ( , ) stays attached to the token that precedes it</li>
<li> A line is never broken adjacent to the arrow in a lambda, except that a break may come immediately after the arrow if the body of the lambda consists of a single unbraced expression</li>
</ol>
Examples:

```java
MyLambda<String, Long, Object> lambda =
    (String label, Long value, Object obj) -> {
        . . .
    };

Predicate<String> predicate = str ->
    longExpressionInvolving(str);
```
<strong>Note:</strong> The primary goal for line wrapping is to have clear code, not necessarily code that fits in the smallest number of lines.

### Indent continuation lines at least +8 spaces
When line-wrapping, each line after the first (each continuation line) is indented at least +8 from the original line
<br><br>
When there are multiple continuation lines, indentation may be varied beyond +8 as desired. In general, two continuation lines use the same indentation level if and only if they begin with syntactically parallel elements.