Exp 21: Storage Classes

auto variable a is created fresh on every call, so it prints 1 each time.
static variable s is created once and keeps its value between calls, so it prints 1, 2, 3.
extern int counter; refers to the global counter (100), which increases to 101 and 102.
register int i asks the compiler to keep the variable in a CPU register for fast access. It is used here as the loop counter.