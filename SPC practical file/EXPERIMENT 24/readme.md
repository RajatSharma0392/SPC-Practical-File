Exp 24: Matrix Multiplication

Multiplication is possible only when the columns of the first matrix equal the rows of the second (c1 == r2). Otherwise a message is shown.
Three nested loops are used: i over rows of A, j over columns of B, and k over the common dimension.
result[i][j] += a[i][k] * b[k][j] computes each element as the sum of row x column products. The result is r1 x c2.