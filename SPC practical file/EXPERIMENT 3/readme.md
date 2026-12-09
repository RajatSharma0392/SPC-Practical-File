Exp 3: Macros and Preprocessor Directives

#define PI 3.14159 and #define MAX_MARKS 100 create constants. The preprocessor replaces each name with its value before compiling.
#define SQUARE(x) ((x) * (x)) is a macro with an argument. The extra brackets keep it correct for expressions like SQUARE(a+1).
The area is computed as PI * SQUARE(radius).
#ifdef and #ifndef compile a block only if a macro is (or is not) defined.
The line inside /* ... */ is a comment, so it never runs.