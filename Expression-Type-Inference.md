In Presto, expression type inference is done recursively by post-order traversing over the expression tree. Consider the following expression 
```SQL
foo(x) + bar(y, z)
```
where `x` is with type `array(double)`, `y` is with type `integer`, and `z` is with type `array(integer)`. The type resolution is demonstrated as follows:

<img width="537" alt="Expression Tree" src="https://user-images.githubusercontent.com/799346/74617760-a4266780-50e3-11ea-8898-9b3ea508e55c.png">

1. `X` is visited and decided with type `ARRAY(DOUBLE)`
2. `foo` is visited, and by searching the functions with name `foo` and input types, `foo: ARRAY(T) -> T` is decided as the best match. Thus `foo(x)` is decided with type `DOUBLE`.
3. `Y` is visited and decided with type `INTEGER`
4. `Z` is visited and decided with type `ARRAY(INTEGER)`
5. `bar` is visited, and after searching the functions with name `bar` with input types, `bar: (T, ARRAY(T)) -> T` is decided as the best match. Thus `bar(y, z)` is decided with type `INTEGER`.
6. `+` is visited, and after searching functions with name `+` with input types, `+: (DOUBLE, DOUBLE) -> DOUBLE` is decided as the best match. 

This logic procedure is reflected in part  [ExpressionAnalyzer#Vistor#visitFunctionCall](https://github.com/prestodb/presto/blob/83aa2fa6bc070a2e49c16fc5d3f6644c9a275a2d/presto-main/src/main/java/com/facebook/presto/sql/analyzer/ExpressionAnalyzer.java#L744-L774) before lambda is implemented. The actual implementation contains many other details. 

