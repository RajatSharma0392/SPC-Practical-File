Exp 26: Array of Structures (Student Details)

struct Student groups roll number, name and marks into one type.
struct Student s[10] is an array of such structures.
Members are accessed with the dot operator, e.g. s[i].rollNo.
scanf("%s", s[i].name) needs no & because an array name is already an address. Names with spaces are not supported by %s.
%-8d and %-12s left-align the columns in the output table.