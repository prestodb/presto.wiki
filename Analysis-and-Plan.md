## Parse + Analyze

Query first get parse & analyzed: [code](https://github.com/prestodb/presto/blob/728b8b0db3e03922d3f8afc0a0ad4188dcdd9753/presto-main/src/main/java/com/facebook/presto/execution/SqlQueryExecution.java#L167) .


The returned class is a `Analysis`, essentially it's the AST  + expression to type map + all other misc: [code](https://github.com/prestodb/presto/blob/728b8b0db3e03922d3f8afc0a0ad4188dcdd9753/presto-main/src/main/java/com/facebook/presto/sql/analyzer/Analysis.java#L74) . It's somewhat the "resolved AST" or "annotated AST".

AST is represented by class `Statement`. Here is one example of `Statement` class called [Query](https://github.com/prestodb/presto/blob/728b8b0db3e03922d3f8afc0a0ad4188dcdd9753/presto-parser/src/main/java/com/facebook/presto/sql/tree/Query.java#L25) .

## Plan