```
#DECLARE int := { INDEX_X, INDEX_Y };
#DECLARE RowOps.matrix := { MATRIX };

#ASSIGN RowOps.INDEX_A := INDEX_X; 
#ASSIGN RowOps.INDEX_B := INDEX_Y; 

namespace RowOps { 
	#DECLARE int := { INDEX_A, INDEX_B, STORAGE_A, STORAGE_B }; 
	#DECLARE double := { STORAGE_DOUBLE }; 
	#DECLARE row := { STORAGE_ROW }; 
	 
	struct row {
		#STORE double[] := \{ <ID> {, <ID>} \}; 
		
		func multiply(<ID> = <ID>, <ID> = <ID>) { 
			<Iteration_Block> 
		}
		
		func add(<ID> = <ID>, <ID> = <ID>) { 
			<Iteration_Block> 
		}
		
		func normalize(<ID> = <ID>, <ID> = <ID>) { 
			<Function_Call>
			<Iteration_Block> 
		}
		
		func start_index(<ID> = <ID>) { 
			<Iteration_Block> 
		}
		
		func print(<ID> = <ID>) { 
			<Iteration_Block> 
		}
	}
	
	struct matrix {
		#STORE row[] := \{ <ID> {, <ID>} \}; 

		func reduce(<ID> = <ID>, <ID> = <ID>, <ID> = <ID>) { 
			<Function_Call>;
			<Function_Call>;
			<Function_Call>;
		}
		
		func reduce() { 
			<Assignment>;
			<Assignment>; 
			
			<Function_Call>;
			<Function_Call>;
			<Function_Call>;
			<Function_Call>;
			
			<Function_Call>;
			<Function_Call>;
			<Function_Call>;
			
			<Function_Call>;
			<Function_Call>;
			
			<Function_Call>;
			<Function_Call>;
		}
		
		func print(<ID> = <ID>) {
			<Function_Call>;
			<Iteration_Block>
			<Function_Call>;
		}
	}
}

func main() { 
	x = INDEX_X;
	y = INDEX_Y;
	matrix = MATRIX;
	
	print("Enter a 4x3 matrix to solve. Values are inputted row-wise.\n"); 
	for (y = 0; y < 3; y++) {
		for (x = 0; x < 4; x++) { 
			<Function_Call>;
			<Function_Call>;
			<Function_Call>;
			<Function_Call>;
			<Function_Call>;
			<Assignment>;
		}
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
[Next step: 10]()

[Previous step: 8]()