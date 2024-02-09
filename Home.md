# D€ Lexer Documentation

Welcome to the official documentation for the D€ lexer. The lexer, short for lexical analyzer, is a critical component of the D€ compiler or interpreter. Its primary function is to read the input source code and break it down into a series of tokens that represent the smallest units of meaning within the language. This document outlines all the possible token types recognized by the D€ lexer.

## Token Categories

D€'s tokens are categorized into several types for ease of understanding and processing. These categories include tokens for data, identifiers, keywords, and operations. Below is a detailed list of each category and the tokens it includes.

### Data Tokens

Data tokens represent literal values in D€. They include:

    INTEGER (e.g., 123, 0, -456)
    FLOAT (e.g., 123.45, -0.67)
    STRING (e.g., "hello", 'world')
    BOOLEAN (true, false)

### Identifier Tokens

Identifiers are names given to variables, functions, and other user-defined items. They follow a specific naming convention:

    IDENTIFIER (e.g., myVariable, functionName)

### Keyword Tokens

Keywords are reserved words that have special meaning in D€. They cannot be used as identifiers.

    FUNCTION (function)
    IF (if)
    ELSE (else)
    FOR (for)
    WHILE (while)
    RETURN (return)
    VAR (var)
    CONST (const)
    TRUE (true)
    FALSE (false)

### Operation Tokens

Operation tokens represent various operations that can be performed on data.

    Assignment Operations
        ASSIGN (=)
    Arithmetic Operations
        PLUS (+)
        MINUS (-)
        MULTIPLY (*)
        DIVIDE (/)
        MODULUS (%)
    Comparison Operations
        EQUAL (==)
        NOT_EQUAL (!=)
        GREATER_THAN (>)
        LESS_THAN (<)
        GREATER_THAN_OR_EQUAL (>=)
        LESS_THAN_OR_EQUAL (<=)
    Logical Operations
        AND (&&)
        OR (||)
        NOT (!)

### Delimiter Tokens

Delimiter tokens are used to separate, organize, and structure code. They include:

    LEFT_PARENTHESIS (() and RIGHT_PARENTHESIS ())
    LEFT_CURLY_BRACE ({) and RIGHT_CURLY_BRACE (})
    LEFT_SQUARE_BRACKET ([) and RIGHT_SQUARE_BRACKET (])
    COMMA (,)
    SEMICOLON (;)
    COLON (:)
    DOT (.)
    RIGHT_ARROW (->) and LEFT_ARROW(<-)

## Lexer Behavior

The D€ lexer processes the input source code character by character, identifying the token types listed above. When the lexer encounters whitespace, comments, or any other non-meaningful characters, it skips over them, focusing solely on the meaningful tokens that form the syntax of D€.
Conclusion

This document provides a comprehensive overview of the token types recognized by the D€ lexer. Understanding these tokens is essential for both users of D€ and contributors looking to extend or maintain the language's compiler/interpreter.