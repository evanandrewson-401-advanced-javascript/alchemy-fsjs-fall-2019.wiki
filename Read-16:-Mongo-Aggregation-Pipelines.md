* The aggregation pipeline is a framework for data aggregation modeled on the concept of data processing pipelines. Documents enter a multi-stage pipeline that transforms the documents into aggregated results.
* The MongoDB aggregation pipeline consists of stages. Each stage transforms the documents as they pass through the pipeline. 
* Some pipeline stages take a pipeline expression as the operand. Pipeline expressions specify the transformation to apply to the input documents. Expressions have a document structure and can contain other expression.
* Operator expressions are similar to functions that take arguments. In general, these expressions take an array of arguments and have the following form: { <operator>: [ <argument1>, <argument2> ... ] }
* Arithmetic expressions perform mathematic operations on numbers. Some arithmetic expressions can also support date arithmetic.
* There are also array expression operators.
* Boolean expressions evaluate their argument expressions as booleans and return a boolean as the result.
* Comparison expressions return a boolean except for $cmp which returns a number.
* There are also Conditional Expression Operators, Date Expression Operators, Literal Expression Operators, Object Expression Operators, Text Expression Operator, Trigonometry Expression Operators, Type Expression Operators, covered in the docs.
* Set expressions performs set operation on arrays, treating arrays as sets. Set expressions ignores the duplicate entries in each input array and the order of the elements.
* String expressions, with the exception of $concat, only have a well-defined behavior for strings of ASCII characters.
* Available for use in the $group stage, accumulators are operators that maintain their state (e.g. totals, maximums, minimums, and related data) as documents progress through the pipeline.
* Some operators that are available as accumulators for the $group stage are also available for use in other stages but not as accumulators. 
* Compass is very handy for building pipelines.