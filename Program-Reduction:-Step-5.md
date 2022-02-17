```
#DECLARE int := \{ <ID> {, <ID>} \};
#DECLARE RowOps.matrix := \{ <ID> {, <ID>} \};

#ASSIGN RowOps.INDEX_A := INDEX_X; 
#ASSIGN RowOps.INDEX_B := INDEX_Y; 

namespace RowOps { 
	 <Directive>
	 <Directive>
	 <Directive>
	 
	 <Struct>
	 
	 <Struct>
}

func main() { 
	<Assignment>;
	<Assignment>; 
	<Assignment>; 
	
	<Function_Call>; 
	<Iteration_Block>
	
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
```

***
[Next step: 6](https://github.com/justinmgarrigus/JGPL/wiki/Program-Reduction%3A-Step-6)

[Previous step: 4](https://github.com/justinmgarrigus/JGPL/wiki/Program-Reduction%3A-Step-4)