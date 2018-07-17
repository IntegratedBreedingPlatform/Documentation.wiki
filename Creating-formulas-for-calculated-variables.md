# Backend
The formula definition is stored using the cvterm_ids of the input and the target variables, so that if the name changes the formula is not affected. 

### Tables

**formula:** Stores the formula definition string and the target variable association

**formula_input:** Stores the association between the formula an the input variables (forumula_id/cvterm_id)

# Calculation Engine

We've implemented JEXL to manage the formula parsing and operations.

JEXL is a library intended to facilitate the implementation of dynamic and scripting features in applications and frameworks written in Java.
JEXL implements an Expression Language based on some extensions to the JSTL Expression Language supporting most of the constructs seen in shell-script or ECMAScript. 
Its goal is to expose scripting features usable by technical operatives or consultants working with enterprise platforms.

### Syntax guide:

http://commons.apache.org/proper/commons-jexl/reference/syntax.html

**NOTE:** Conditional operations are not supported as they are described in the JEXL documentation given that we are not  supporting scripting in the formulas definition. 
For **if/else** conditions you can use the **ternary conditional** (condition ? if_true : if_false)
