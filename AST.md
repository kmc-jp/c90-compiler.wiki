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