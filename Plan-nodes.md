# Goal

Document what the plan nodes mean.

This is useful because the plan is the interface between the planner, the optimizations, and the evaluator; thus, components need to be written to a common understanding of the plan's meaning.

The information would be better located in comments in the nodes' source files.

# Common fields

*   PlanNodeId id
    *   Must be unique within a given plan tree
*   List<Symbol> outputSymbols

# Nodes

In the order they appear in PlanNode.java

A check mark ✓ indicates that the description of the node is complete.

### OutputNode ✓

Returns rows back to the user as a side effect.  The columns sent to the user are those of its output symbol list.

Fields:

*   PlanNode source
*   List<String> columnNames

    *   Labels for the returned columns, in a parallel list to the output symbols list

### ProjectNode ✓

Creates new columns as functions of existing ones.

Fields:

*   PlanNode source
*   Assignments assignments
    *   maps Symbol to defining Expression

### TableScanNode

Reads rows in from a table provided by a connector.

Fields:

*   TableHandle table
    *   <span style="color: rgb(255,0,0);">TODO this should be some specification of the table, as opposed to a transaction-scoped execution object, so that unit tests don't have to create transactions just to make plans.</span>
*   Optional<TableLayoutHandle> tableLayout
    *   <span style="color: rgb(255,0,0);">TODO Why is this optional?</span>
*   Map<Symbol, ColumnHandle> assignments
    *   the columns that are being read from the Table
*   TupleDomain<ColumnHandle> currentConstraint
    *   temporary field used during predicate pushdown?
*   Expression originalConstraint
    *   for human-readable output of pushed-down predicate

### ValuesNode

Produces a literal sequence of rows.

Fields:

*   List<List<Expression>> rows
    *   Columns are parallel to the output symbol list

### AggregationNode

For each set of grouping keys:

*   For each bag of rows with common values of the grouping:
    *   Feed that bag of rows into a set of aggregators, with each producing a single column.

Produces a column for each aggregation, and for each of the keys used in any grouping set.

Implemented by HashAggregationOperator, or for an empty set of grouping keys, AggregationOperator.

*   <span style="color: rgb(255,0,0);">TODO fix comment at the top of AggregationOperator.java</span>
*   <span style="color: rgb(255,0,0);">TODO why does HashAggregationOperator have getGlobalAggregationOutput, if global aggregation uses AggregationOperator instead?</span>

<span><span style="color: rgb(0,0,0);">HashAggregationOperator is implemented by either </span></span><span style="color: rgb(0,0,0);">SpillableHashAggregationBuilder or InMemory<span style="color: rgb(0,0,0);">HashAggregationBuilder, depending on the Session's "spill_enabled" property.  Presumably the future goal is for that to be determined by the planner and/or executor.</span></span>

<span><span style="color: rgb(0,0,0);"> </span></span>

As a special case, for FINAL/SINGLE aggregation with an empty set of grouping keys, it produces a single row.

*   <span style="color: rgb(255,0,0);">TODO why not handle that in the translation from SQL?  Because it's implied by handling multiple grouping sets within a single plan node?</span>

<span><span style="color: rgb(0,0,0);"> </span></span>

<span style="color: rgb(255,0,0);">TODO what about null values of the grouping keys?</span>

Fields:

*   PlanNode source
*   Map<Symbol, Aggregation> assignments
    *   FunctionCall call
    *   Signature signature
    *   Optional<Symbol> mask
        *   A boolean used for implementing per-aggregate FILTER clauses (coming from a boolean projection), or for implementing DISTINCT aggregators (coming from a MarkDistinctNode)
*   List<List<Symbol>> groupingSets
*   Step step { PARTIAL, FINAL, INTERMEDIATE, SINGLE }
    *   An AggregationNode is either SINGLE, or a part of a sequence:  PARTIAL, INTERMEDIATE*, FINAL
    *   Note that this is global across all aggregations done by this node
*   Optional<Symbol> hashSymbol
    *   If specified, the node will expect, and pass through, a column with a hash of the all of the keys used in any grouping set, for each input row.  This can save work if the same hash can be used e.g. for aggregation and exchange.
        *   <span style="color: rgb(255,0,0);">TODO what about multiple grouping sets?  Which input row's hash gets passed through for a less specific grouping set?</span>
*   Optional<Symbol> groupIdSymbol
    *   If there are multiple grouping sets, this output column will produce a unique value for each of the grouping sets
        *   <span style="color: rgb(255,0,0);">TODO add verify check to AggregationNode ctor that this is present iff there are multiple grouping sets.</span>

### MarkDistinctNode ✓

Projects on the markerSymbol, which is a boolean which is true for only one row per unique combination of distinctSymbols.

Uses:

*   to create a masking flag for use with a DISTINCT aggregator.
*   in scalar correlated subqueries

Fields:

*   <span style="color: rgb(0,51,102);">PlanNode source</span>
*   <span style="color: rgb(0,51,102);">Symbol markerSymbol</span>
*   List<Symbol> distinctSymbols
*   <span>Optional<Symbol> hashSymbol</span>

### FilterNode ✓

Only passes rows for which the boolean predicate is non-null and true.

Fields:

*   PlanNode source
*   Expression predicate

### WindowNode

<span style="color: rgb(0,51,102);">Fields:</span>

*   <span style="color: rgb(0,51,102);">PlanNode source</span>
*   <span style="color: rgb(0,51,102);">Set<Symbol> prePartitionedInputs</span>
*   <span style="color: rgb(0,51,102);">Specification specification</span>

    *   <span style="color: rgb(0,51,102);">List<Symbol> partitionBy</span>

    *   <span style="color: rgb(0,51,102);">List<Symbol> orderBy</span>

    *   <span style="color: rgb(0,51,102);">Map<Symbol, SortOrder> orderings</span>

        *   <span style="color: rgb(0,51,102);">SortOrder is actually a collation (ascending/descending, and nulls first/last), and doesn't specify what to order on.</span>

            *   <span style="color: rgb(255,0,0);">TODO Presumably this is actually just the collations, parallel to the orderBy list?</span>

*   <span style="color: rgb(0,51,102);">int preSortedOrderPrefix</span>
*   <span style="color: rgb(0,51,102);">Map<Symbol, Function> windowFunctions</span>
    *   Function fields:
        *   FunctionCall functionCall (type shared with simple row expressions)
            *   <span style="color: rgb(0,51,102);">QualifiedName name</span>

            *   <span style="color: rgb(0,51,102);">Optional<Window> window</span>
                *   <span style="color: rgb(0,51,102);">List<Expression> partitionBy</span>

                *   <span style="color: rgb(0,51,102);">Optional<OrderBy> orderBy</span>

                    *   <span style="color: rgb(0,51,102);">List<SortItem> sortItems</span>

                        *   Expression sortKey

                        *   <span style="color: rgb(0,51,102);">Ordering ordering {ASCENDING, DESCENDING}</span>

                        *   <span style="color: rgb(0,51,102);">NullOrdering nullOrdering {FIRST, LAST, UNDEFINED}</span>

                *   <span style="color: rgb(0,51,102);">Optional<WindowFrame> frame</span>

                    *   <span style="color: rgb(0,51,102);">Type type {RANGE, ROWS}</span>

                    *   <span style="color: rgb(0,51,102);">FrameBound start</span>

                        *   <span style="color: rgb(0,51,102);">Type type {</span>UNBOUNDED_PRECEDING, PRECEDING, CURRENT_ROW, FOLLOWING, UNBOUNDED_FOLLOWING}

                        *   <span style="color: rgb(0,51,102);">Optional<Expression> value</span>

                        *   <span style="color: rgb(0,51,102);">Optional<Expression> originalValue</span>

                    *   <span style="color: rgb(0,51,102);">Optional<FrameBound> end</span>

            *   <span style="color: rgb(0,51,102);">Optional<Expression> filter</span>

            *   <span style="color: rgb(0,51,102);">boolean distinct</span>

            *   <span style="color: rgb(0,51,102);">List<Expression> arguments</span>

        *   <span style="color: rgb(0,51,102);">Signature signature</span>

        *   <span style="color: rgb(0,51,102);">Frame frame</span>

            *   WindowFrame.Type type {RANGE, ROWS}

            *   <span style="color: rgb(0,51,102);">FrameBound.Type startType </span><span>{</span>UNBOUNDED_PRECEDING, PRECEDING, CURRENT_ROW, FOLLOWING, UNBOUNDED_FOLLOWING}

            *   <span style="color: rgb(0,51,102);">Optional<Symbol> startValue</span>

            *   <span style="color: rgb(0,51,102);">FrameBound.Type endType</span>

            *   <span style="color: rgb(0,51,102);">Optional<Symbol> endValue</span>

*   <span style="color: rgb(0,51,102);">Optional<Symbol> hashSymbol</span>

### RowNumberNode

foo

### TopNRowNumberNode

foo

### LimitNode

foo

### DistinctLimitNode

foo

### TopNNode ✓

Passes the top **count** rows according to the given order.

Fields:

*   PlanNode source
*   long count
*   List<Symbol> orderBy
*   Map<Symbol, SortOrder> orderings
    *   actually the collations of the columns in the orderBy
*   Step step { PARTIAL, FINAL, SINGLE }

    *   A TopNNode is either SINGLE, or a part of a sequence:  PARTIAL, FINAL

### SampleNode

foo

### SortNode

foo

### RemoteSourceNode

foo

### JoinNode ✓

<span style="color: rgb(0,51,102);">Implements either cross join or hash join or spatial join.</span>

<span style="color: rgb(0,51,102);">For hash join, it builds up the hash table from the right child, and then streams through the rows of the left child.</span>

<span style="color: rgb(0,51,102);">A "match" occurs if all the equijoin criteria match, and the filter evaluates to true.  An equijoin criterion does not match if one of the join keys are null.</span>

<span style="color: rgb(0,51,102);">The outer join types produce an output row even when there is not a match, filling in the other side with nulls.</span>

<span style="color: rgb(0,51,102);">For spatial join, it builds up the R-Tree from the right child, and then streams through the rows of the left child. The equijoin criterion must be empty. The filter must be made of conjuncts one of which represents a spatial relationship `ST_Contains`, `ST_Intersects` or `ST_Distance`. </span>

<span style="color: rgb(0,51,102);">The arguments of the spatial function must be non-scalar expressions. One of the arguments must use symbols from left side of the join, the other from right side.</span>

<span style="color: rgb(0,51,102);">Spatial relationship expressed using `ST_Distance` function must use less than or less than or equals operator to compare `ST_Distance` value with a radius. The radius must be either scalar expression or must use symbols only from the right (build) side of the join.</span>

<span style="color: rgb(0,51,102);">A "match" occurs if spatial relationship holds and the remainder of the filter evaluates to true.</span>

<span style="color: rgb(0,51,102);">Fields:</span>

*   <span style="color: rgb(0,51,102);">Type type {InnerJoin, LeftJoin, RightJoin, FullJoin}</span>
*   <span style="color: rgb(0,51,102);">PlanNode left</span>
*   <span style="color: rgb(0,51,102);">PlanNode right</span>
*   <span style="color: rgb(0,51,102);">List<EquiJoinClause> criteria</span>
    *   <span style="color: rgb(0,51,102);">Symbol left</span>
    *   <span style="color: rgb(0,51,102);">Symbol right</span>
*   <span style="color: rgb(0,51,102);"><span style="color: rgb(0,51,102);">List<Symbol> outputSymbols</span></span>
    *   <span style="color: rgb(0,51,102);">Symbols from left, then symbols from right</span>
*   <span style="color: rgb(0,51,102);">Optional<Expression> filter</span>
*   Optional<Symbol> leftHashSymbol
*   <span style="color: rgb(0,51,102);">Optional<Symbol> rightHashSymbol</span>
*   <span style="color: rgb(0,51,102);">Optional<DistributionType> distributionType {PARTITIONED, REPLICATED}</span><span style="color: rgb(204,120,50);">
    </span>
    *   Set by DetermineJoinDistributionType optimization, and then used by the AddExchanges optimization to enforce partitioning of children

### SemiJoinNode

<span style="color: rgb(0,51,102);">Builds a hash table of the keys in filteringSource, and projects onto each row from source a boolean which says whether the key matched in the hash table.  That boolean is null if the key is null in the source.</span>

<span style="color: rgb(0,51,102);">Rationale for producing a boolean:  use of CASE with IN:  [https://blogs.msdn.microsoft.com/craigfr/2006/08/23/subqueries-in-case-expressions/](https://blogs.msdn.microsoft.com/craigfr/2006/08/23/subqueries-in-case-expressions/)</span>

<span style="color: rgb(0,51,102);">Fields:</span>

*   <span style="color: rgb(0,51,102);">PlanNode source</span>
*   <span style="color: rgb(0,51,102);"> </span><span style="color: rgb(0,51,102);">PlanNode filteringSource</span>
*   <span style="color: rgb(0,51,102);">Symbol sourceJoinSymbol</span>
*   <span style="color: rgb(0,51,102);">Symbol filteringSourceJoinSymbol</span>
*   <span style="color: rgb(0,51,102);">Symbol semiJoinOutput</span>

    *   <span style="color: rgb(255,0,0);">TODO assert that this is boolean in ValidateDependenciesChecker or some other place</span>
*   Optional<Symbol> sourceHashSymbol
*   <span style="color: rgb(0,51,102);">Optional<Symbol> filteringSourceHashSymbol</span>
*   <span style="color: rgb(0,51,102);">Optional<DistributionType> distributionType <span style="color: rgb(0,51,102);">{PARTITIONED, REPLICATED}</span></span>
    *   Set by DetermineJoinDistributionType optimization, and then used by the AddExchanges optimization to enforce partitioning of children

### IndexJoinNode

<span style="color: rgb(0,128,0);">Raptor only, going away in some future Raptor v2</span>

<span style="color: rgb(255,0,0);"> </span>Output includes all symbols from both sources.

*   <span style="color: rgb(0,51,102);">Type type {INNER, SOURCE_OUTER}</span>

*   <span style="color: rgb(0,51,102);">PlanNode probeSource</span>
*   <span style="color: rgb(0,51,102);">PlanNode indexSource</span>
*   <span style="color: rgb(0,51,102);">List<EquiJoinClause> criteria</span>
*   <span style="color: rgb(0,51,102);">Optional<Symbol> probeHashSymbol</span>
*   <span style="color: rgb(0,51,102);">Optional<Symbol> indexHashSymbol</span>

### IndexSourceNode

<span style="color: rgb(0,128,0);">Raptor only, going away in some future Raptor v2</span>

Fields:

*   <span style="color: rgb(0,51,102);">IndexHandle indexHandle</span>
*   <span style="color: rgb(0,51,102);">TableHandle tableHandle</span>
*   <span style="color: rgb(0,51,102);">Optional<TableLayoutHandle> tableLayout</span>
    *   <span style="color: rgb(0,51,102);">"Only necessary for event listeners"</span>
*   <span style="color: rgb(0,51,102);">Set<Symbol> lookupSymbols</span>

    *   <span style="color: rgb(0,51,102);">Must be included in outputSymbols, and in keys of assignments</span>
*   <span style="color: rgb(0,51,102);">List<Symbol> outputSymbols</span>
*   <span style="color: rgb(0,51,102);">Map<Symbol, ColumnHandle> assignments</span>
*   TupleDomain<ColumnHandle> effectiveTupleDomain
    *   "General summary of how the output columns will be constrained"

### <span style="color: rgb(0,51,102);">TableWriterNode</span>

foo

### DeleteNode

foo

### MetadataDeleteNode

foo

### TableFinishNode

foo

### UnnestNode

foo

### ExchangeNode

Fields:

*   Type type {GATHER, REPARTITION, REPLICATE}
*   Scope scope {LOCAL, REMOTE}
*   List<PlanNode> sources
    *   The exchange node consumes the union of all the rows provided by the sources.  The columns are matched up by position in the "inputs" list entries.
    *   <span style="color: rgb(255,0,0);">TODO Why not use a child UnionNode instead?</span>
*   PartitioningScheme partitioningScheme
    *   Partitioning partitioning
        *   PartitioningHandle handle
            *   Optional<ConnectorId> connectorId
            *   Optional<ConnectorTransactionHandle> transactionHandle
            *   ConnectorPartitioningHandle connectorHandle
                *   boolean isSingleNode()
                *   boolean isCoordinatorOnly()
        *   List<ArgumentBinding> arguments
            *   Each ArgumentBinding has a non-null value of exactly one of:
                *   Symbol column
                *   NullableValue constant
    *   List<Symbol> outputLayout
        *   These are the output columns of the ExchangeNode
    *   Optional<Symbol> hashColumn
        *   If present, it must be contained in the outputLayout
    *   boolean replicateNulls
    *   Optional<int[]> bucketToPartition
*   List<List<Symbol>> inputs
    *   Parallel to the sources

### UnionNode

foo

### IntersectNode

foo

### EnforceSingleRowNode

foo

### GroupIdNode

foo

### ExplainAnalyzeNode ✓

Waits for the query to finish, then outputs a single row with a single symbol, containing a string describing the plan.

Fields:

*   PlanNode source
*   Symbol outputSymbol

### ApplyNode

Invokes an anonymous function whose body is the subquery. Contains an input relation as its left child, a subquery relation as its right child and a parameter (correlation) map.

see https://docs.google.com/document/d/18HN7peS2eR8lZsErqcmnoWyMEPb6p4OQeidH1JP_EkA/edit#

### AssignUniqueId

foo

### LateralJoin

foo