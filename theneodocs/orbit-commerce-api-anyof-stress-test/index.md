<!-- tab:new-tab-1 -->

Sample spec built to exercise complex `anyOf` composition in documentation tooling.

mariko’s cvlilebebi

mariam

Patterns covered:

1.  anyOf of primitives (integer | string)
    
2.  anyOf with `null` (3.1-style nullability)
    
3.  anyOf of overlapping objects (a payload may match several branches)
    
4.  anyOf with a discriminator + mapping
    
5.  anyOf nested inside allOf, inside oneOf
    
6.  Array items typed as anyOf
    
7.  Map values (additionalProperties) typed as anyOf
    
8.  Recursive anyOf (filter expression tree)
    
9.  anyOf in query/path parameters
    
10.  Top-level anyOf request body (“single or batch”)
    
11.  Top-level anyOf response body
    
12.  anyOf of `const` values (string-literal union)
    
13.  anyOf mixing $ref branches and inline branches
    
14.  anyOf combined with `not`
    
15.  Deeply nested anyOf (3+ levels)