# Initial Scope

To start we assume, that the grammar starts with already Percent decoded text as input.

Proposal from the collaborators is to actually start the grammar for `queryOptions` With a simple alternative listing of all known options.

The real parsing work will then start with the values for the option encountered.

Like so:
```
queryOption: filter | select | ...

filter: FILTER EQ filterExpr 

select: SELECT EQ selectExpr

...
```