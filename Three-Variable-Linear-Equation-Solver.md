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
		$STORE double[] := { VALUES[4] };
		
		func multiply(scalar = STORAGE_DOUBLE, i = INDEX_A) {
			for (i = 0; i < 4; i++) {
				VALUES[i] = VALUES[i] * scalar;
			}
		}
		
		func add(row = STORAGE_ROW, i = INDEX_A) {
			for (i = 0; i < 4; i++) {
				VALUES[i] = VALUES[i] + row.VALUES[i]; 
			}
		}
		
		func normalize(start_index = INDEX_A, counter = INDEX_B) {
			start_index(i = start_index);
			for (counter = start_index; counter < 4; counter++) { 
				VALUES[i] /= scalar; 
			}
		}
		
		// Provides the index of the first value. 
		// [1, 7, 0, 3] = 0
		// [0, 0, 15, 0] = 2
		// [0, 0, 0, 0] = 4 (in this case, there is no first value, so it yields the size of the row). 
		func start_index(i = INDEX_A) {
			for (i = 0; i < 4; i++) {
				if (VALUES[i] != 0) {
					return; 
				}
			}
		}
		
		func print(i = INDEX_A) {
			for (i = 0; i < 4; i++) {
				print(VALUES[i]); 
				if (i != 3) {
					print(" "); 
				}
			}
		}
	}

	struct matrix {
		$STORE row[] := { ROWS[3] }; 
		
		func reduce(base = STORAGE_A, to_reduce = STORAGE_B, i = INDEX_A) {
			// i (INDEX_A) = start index 
			ROWS[base].start_index(); 
			
			// result of expression is stored in the location scalar points to
			ROWS[base].multiply(scalar = ROWS[to_reduce].VALS[i] / ROWS[base].VALS[i] * -1); 
			
			// reference to ROWS[base] stored in location row field points to
			ROWS[to_reduce].add(row = ROWS[base])
		}
		
		// Note: this function accepts no parameters to redefine variables! This means if the 
		// user wants to invoke this function with custom variables, they must redefine the 
		// variables for the entire namespace.
		func reduce() {
			base = STORAGE_A;
			to_reduce = STORAGE_B; 
			
			reduce(base = 0, to_reduce = 1);
			reduce(base = 0, to_reduce = 2);
			reduce(base = 1, to_reduce = 2);
			ROWS[2].normalize(); 
			
			reduce(base = 2, to_reduce = 1);
			reduce(base = 2, to_reduce = 0); 
			ROWS[1].normalize(); 
			
			reduce(base = 1, to_reduce = 0); 
			ROWS[0].normalize();
			
			// compromise for in-place multiplication; these rows may get un-normalized. 
			ROWS[1].normalize(); 
			ROWS[2].normalize();
		}
		
		func print(i = INDEX_B) {
			// row.print uses INDEX_A
			print("["); 
			for (i = 0; i < 3; i++) {
				if (i > 0) {
					print(" "); 
				}
				
				ROWS[i].print();

				if (i != 2) {
					print("\n"); 
				}
			}
			print("]\n"); 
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
			print("(");
			print(x); 
			print(", ");
			print(y); 
			print("): "); 
			matrix.ROWS[y].VALS[x] = int_input(); 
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