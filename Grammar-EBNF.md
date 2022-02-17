```
<Program> ::= {<Big_Statement>}

<Big_Statement> ::= <Directive> 
                  | <Namespace>
                  | <Struct>
                  | <Function>

<Directive> ::= #DECLARE <Type> := <Declare_Value>; 
              | #ASSIGN <Path><ID> := <ID>;
              | #STORE <Type> := <Declare_Value>;

<Declare_Value> ::= <ID>
                  | \{ <ID> {, <ID>} \}

<Path> ::= {ID.}

<Type> ::= int
         | byte
         | float
         | double 
         | long
         | char
         | <Path><ID>
         | <Type>\[\]
         
<Namespace> ::= namespace <Path><ID> \{ {<Big_Statement>} \}

<Struct> ::= struct <ID> \{ {<Big_Statement>} \}

<Function> ::= func <ID>([<Parameter>{, <Parameter>}]) \{ {<Statement>} \}

<Parameter_List> ::= <Parameter>{, <Parameter>}

<Parameter> ::= <ID> = <ID>

<Statement> ::= <Assignment>;
              | <Function_Call>; 
              | <Iteration_Block>
              | <Conditional_Block> 

<Assignment> ::= <Path><ID> = <Value>
               | <Path><ID><Unary_Operator>
               | <Path><ID> <Binary_Operator> <Value> 

<Unary_Operator> ::= ++
                   | --

<Binary_Operator> ::= +=
                    | -= 
                    | *=
                    | /=
                    | %=

<Function_Call> ::= <Path><ID>([<Passed_Value>{, <Passed_Value>}]); 

<Passed_Value> ::= [<ID> =] <Value>

<Value> ::= [$]<Path><ID> 
          | <Number> 
          | <Character> 
          | <String> 
          
<Iteration_Block> ::= while ( <Conditional> ) \{ {<Statement>} \}
                    | for ( [<Assignment>]; [<Conditional>]; [<Assignment>] ) \{ {<Statement>} \}
                    
<Conditional_Block> ::= if (<Conditional>) \{ {<Statement>} \}

<Conditional> ::= <Value> <Value_Comparison> <Value> 

<Value_Comparison> ::= ==
                     | !=
                     | >=
                     | <= 
                     | >
                     | <
```