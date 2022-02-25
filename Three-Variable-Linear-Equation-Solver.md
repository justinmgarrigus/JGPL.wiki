```
define namespace RowOps: 
	define class Row:
		values = double[4]
		
		define statement multiply <Row this> by <numeric scalar>: 
			for each value in values:
				multiply value by scalar
		
		define statement increase <Row this> by <Row other>:
			increase index from 0 to 4:
				increase values at index by other values at index
		
		define statement normalize <Row this>: 
			index = start index
			scalar = values at index
			increase index to 4: 
				divide values at index by scalar
		
		define value start index
		define value start index of <Row this>:
			increase index from 0 to 4: 
				if values at index is not 0: 
					return index
			return 0
		
		define value copy <Row this>:
			newRow = Row 
			increase index from 0 to 4:
				newRow values at index = values at index
			return newRow 
		
		define statement display <Row this>: 
			increase index from 0 to 4: 
				display value
				if index is not 3: 
					display " "
	
	define class Matrix: 
		rows = Row[3] 
		
		define statement reduce row <int toReduceIndex> from row <int baseIndex>: 
			toReduce = rows at toReduceIndex 
			base = rows at baseIndex 
			
			index = start index of base 
			scalar = divide toReduce values at index by base values at index 
			
			baseCopy = copy base
			multiply baseCopy by -scalar
			increment toReduce by baseCopy
		
		define statement reduce <Matrix this>: 
			reduce row 1 from row 0
			reduce row 2 from row 0
			reduce row 2 from row 1
			normalize rows at 2
			reduce row 1 from row 2 
			reduce row 0 from row 2
			normalize rows at 1 
			reduce row 0 from row 1 
			normalize rows at 0
		
		define statement display <Matrix this>:
			display "[" 
			increase index from 0 to 3 {
				if index is not 0
					display " "
				
				display rows at index 
				
				if rows not 2
					display "\n"
					
					
define function main(): 
	matrix = Matrix 
	
	display "Enter a 4x3 matrix to solve. Values are inputted row-wise.\n" 
	increase y from 0 to 3: 
		increase x from 0 to 4: 
			display "("
			display x
			display ", "
			display y 
			display "): "
			matrix rows at y values at x = int input 
	
	display matrix 
	reduce matrix
	display matrix 
	
	display "Solution: x1 = " 
	display matrix rows at 0 values at 3
	display ", x2 = " 
	display matrix rows at 1 values at 3
	display ", x3 = " 
	display matrix rows at 2 values at 3
```