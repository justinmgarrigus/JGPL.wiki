```
#DECLARE int := { INDEX_X, INDEX_Y };
#DECLARE RowOps.matrix := { MATRIX };

#ASSIGN RowOps.INDEX_A := INDEX_X; 
#ASSIGN RowOps.INDEX_B := INDEX_Y; 

namespace RowOps { 
	#DECLARE int := \{ <ID> {, <ID>} \}; 
	#DECLARE double := \{ <ID> {, <ID>} \}; 
	#DECLARE row := \{ <ID> {, <ID>} \}; 
	 
	struct row {
		<Directive>
		<Function>
		<Function>
		<Function>
		<Function>
		<Function>
	}
	
	struct matrix {
		<Directive>
		<Function>
		<Function>
		<Function>
	}
}

func main() { 
	x = INDEX_X;
	y = INDEX_Y;
	matrix = MATRIX;
	
	print("Enter a 4x3 matrix to solve. Values are inputted row-wise.\n"); 
	for (y = 0; y < 3; y++) {
		<Iteration_Block>
	}
	
	matrix.print(); 
	matrix.reduce(); 
	matrix.print(); 
	
	print("Solution: x1 = "); 
	print($matrix.ROWS[0].VALS[3]); 
	
	print(", x2 = ");
	print($matrix.ROWS[1].VALS[3]);
	
	print(", x3 = "); 
	print($matrix.ROWS[2].VALS[3]); 
	print("\n");
}
```

***
[Next step: 8]()

[Previous step: 6](https://github.com/justinmgarrigus/JGPL/wiki/Program-Reduction%3A-Step-6)