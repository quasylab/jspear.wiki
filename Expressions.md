We use `expressions` to specify all the operations that are useful in writing a specification.
Expressions are specified inductively using the following language:

```
expression: left=expression op=('&'|'&&') right=expression                                     /* conjunction */
          | left=expression op=('|'|'||') right=expression                                     /* disjunction */
          | left=expression '^' right=expression                                               /* power */
          | left=expression op=('*'|'/'|'//') right=expression                                 /* multiplication and division */
          | left=expression op=('+'|'-'|'%') right=expression                                  /* sum and modulo */
          | left=expression op=('<'|'<='|'=='|'>='|'>') right=expression                       /* relation operators */
          | '!' arg=expression                                                                 /* negation */
          | guard=expression '?' thenBranch=expression ':' elseBranch=expression               /* conditional */
          | op=('-'|'+') arg=expression                                                        /* unary expression */
          | '(' expression ')'                                                                 /* bracket expression */
          | INTEGER                                                                            /* integer value */
          | REAL                                                                               /* real value */
          | 'false'                                                                            /* false value */
          | 'true'                                                                             /* true value */
          | fun=unaryMathFunction '(' argument=expression ')'                                  /* call to unary math function */ 
          | fun=binaryMathFunction '(' left=expression ',' right=expression ')'                /* call to binary math function */
          | name=ID '(' (callArguments += expression (',' callArguments += expression)*)? ')'  /* call to custom function */
          | name=ID                                                                            /* identifier */
          | 'N' '[' mean=expression ',' variance=expression ']'                                /* Normal distribution */ 
          | 'U' '[' values += expression (',' values += expression)* ']'                       /* Uniform selection over a set of expressions */
          | 'R' ('[' from = expression ',' to = expression ']')?                               /* Uniform distribution over an interval */
```
