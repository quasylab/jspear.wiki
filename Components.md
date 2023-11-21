Each component identifies an agent in the system. 
A component consists of a set of local `variables`, a `controller`, an initial state declaration `init`, which are declared within the `component` environment as follows:

```
component component_ID {         /* declaration of the component identified by the string component_ID */
  variables {                    /* declaration of the local variables */           
    ... 
  }
  controller {                    /* declaration of the controller */
    ...
  }
  init controllerExpression                /* declaration of the initial state defined by means of an expression over controllers */
}                                   
```

