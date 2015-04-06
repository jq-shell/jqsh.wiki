**Values** are the elements that are transported over [channels](channel) and stored in [variables](variable). There are eight types of values:

|Name|Summary|Serializable|
|----|-------|------------|
|[exception](exception)|An error, which has a name and optional metadata|No|
|[null](null)|A single value `null`, representing “nothing”|Yes|
|[boolean](boolean)|Either `true` or `false`|Yes|
|[number](number)|A signed arbitrary-precision rational number|Yes, but possibly losing precision|
|[string](string)|A sequence of zero or more characters (Unicode Scalar Values)|Yes|
|[array](array)|An ordered sequence of zero or more values|If all elements are serializable|
|[object](object)|An ordered mapping of unique keys to values|If all keys are strings and all values are serializable|
|[function](function)|A representation of a [filter](filter), with namespace capturing and pattern matching|No|
