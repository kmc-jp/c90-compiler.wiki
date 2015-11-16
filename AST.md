## 6.7 External definitions

- translation-unit:
    - external-declaration
    - translation-unit external-declaration

- external-declaration:
    - function-definition
    - declaration

### 6.7.1 Function definitions

- function-definition:
    - declaration-specifiers[opt] declarator declaration-list[opt] compound-statement

## 6.6 Statements

- statement:
    - labeled-statement
    - compound-statement
    - expression-statement
    - selection-statement
    - iteration-statement
    - jump-statement

### 6.6.1 Labeled statements

- labeled-statement:
    - identifier `:` statement
    - `case` constant-expression `:` statement
    - `default` `:` statement

### 6.6.2 Compound statement, or block

- compound-statement:
    - `{` declaration-list[opt] statement-list[opt] `}`
- declaration-list:
    - declaration
    - declaration-list declaration
- statement-list:
    - statement
    - statement-list statement

### 6.6.3 Expression and null statements

- expression-statement:
    - expression[opt] `;`

### 6.6.4 Selection statements

- selection-statement:
    - `if` `(` expression `)` statement
    - `if` `(` expression `)` statement `else` statement
    - `switch` `(` expression `)` statement

### 6.6.5 Iteration statements

- iteration-statement:
    - `while` `(` expression `)` statement
    - `do` statement `while` `(` expression `)` `;`
    - `for` `(` expression[opt] `;` expression[opt] `;` expression[opt] `)` statement

### 6.6.6 Jump statements

- jump-statement:
    - `goto` identifier `;`
    - `continue` `;`
    - `break` `;`
    - `return` expression[opt] `;`
