A Sudoku solver, in four variants.

Sudoku puzzle: 9*9*9 partially carved cube, a solution: carved cube

1*9*9-col-slice-x ^ (intersection) 9*1*9-row-slice-y ^ 3*3*9-block-slice-w* = 1*1*9-xyw-seg
1*1*9-xyw-seg ^ 9*9*1-slice-z = null <=> z+1 is not allowed in row y, col x and block w

fig.:
z digits (planes perp. to z)
 \
  .-x- cols (perp. to x)
  |[w]
  y   box (4th depth-dim.)
 rows (perp. to y)

* 3*3*9 blocks-slices are scaled-down Sudoku 9*9*9 cubes (except along z): the 4th dim. is scale
3D: plane-a ^ plane-b (not parallel) = line (or, a *set* of points)
4D (xyz+w=scale): col-slice-x ^ row-slice-y ^ box-slice-w = seg-z: *set* of digits
