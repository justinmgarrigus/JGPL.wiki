```
#DECLARE int := { INDEX_X, INDEX_Y };
#DECLARE RowOps.matrix := { MATRIX };

#ASSIGN RowOps.INDEX_A := INDEX_X; 
#ASSIGN RowOps.INDEX_B := INDEX_Y; 

namespace RowOps { 
	#DECLARE <Type> := <Declare_Value>; 
	#DECLARE <Type> := <Declare_Value>; 
	#DECLARE <Type> := <Declare_Value>; 
	 
	struct <ID> \{ {<Big_Statement>} \}
	 
	struct <ID> \{ {<Big_Statement>} \}
}

func main() { 
	<Path><ID> = <Value>;
	<Path><ID> = <Value>;
	<Path><ID> = <Value>;
	
	<Path><ID>([<Passed_Value>{, <Passed_Value>}]); 
	for ([<Assignment>]; [<Conditional>]; [<Assignment>] ) \{ {<Statement>} \}
	
	<Path><ID>([<Passed_Value>{, <Passed_Value>}]); 
	<Path><ID>([<Passed_Value>{, <Passed_Value>}]); 
	<Path><ID>([<Passed_Value>{, <Passed_Value>}]); 
	
	<Path><ID>([<Passed_Value>{, <Passed_Value>}]); 
	<Path><ID>([<Passed_Value>{, <Passed_Value>}]); 
	
	<Path><ID>([<Passed_Value>{, <Passed_Value>}]); 
	<Path><ID>([<Passed_Value>{, <Passed_Value>}]); 
	
	<Path><ID>([<Passed_Value>{, <Passed_Value>}]); 
	<Path><ID>([<Passed_Value>{, <Passed_Value>}]); 
	<Path><ID>([<Passed_Value>{, <Passed_Value>}]); 
}
```

***
[Next step: 7](https://github.com/justinmgarrigus/JGPL/wiki/Program-Reduction%3A-Step-7)

[Previous step: 5](https://github.com/justinmgarrigus/JGPL/wiki/Program-Reduction%3A-Step-5)