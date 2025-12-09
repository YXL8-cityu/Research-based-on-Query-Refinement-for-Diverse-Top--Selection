# Algorithm Implementation

## Structure

* All of the source code for implementation is in `ranking_refinements` folder
    * [ranking_refinements/fair.py] contains the key components of the implementation, and some example scenarios that may be run by evaluating the file
    * [ranking_refinements/test.ipynb] contains the progress of how we test the effect of fair.py's core code and help better understand the `MILP` algorithm

## Running the algorithm

* To run the algorithm we used the testing example that the origin author left. In the main function there are several examples with different constraints and query requirement.
* To illustrate we used the candidate.csv for testing the refinement. 

```python
from ranking_refinements.fair import Ranking, Constraints, Constraint, Group, UsefulMethod, RefinementMethod

constraints = Constraints(
    Constraint(Group("Gender", "F"), (4, 2)),
    Constraint(Group("Gender", "M"), (4, 2)),
)

ranking = Ranking('SELECT * FROM "data/candidates.csv" WHERE ("Major" = \'CS\' OR Major = \'EE\') AND "Hours" >= 90 AND "Hours" <= 100 ORDER BY "Gpa" DESC')

refinement, times = ranking.refine(constraints, max_deviation=0, debug=True, method=RefinementMethod.MILP_OPT, useful_method=UsefulMethod.QUERY_DISTANCE)
print(refinement.conditions)
```

### Constraints

* `Constraints` are for restrict what user really want to find for the query, so that the refinement algorithm could modify the query closer to user's actual needs.
* `Constraints` holds many instances of `Constraint`
    - An instance of `Constraint` is initialized with a `Group` and a tuple `(k, cardinality)`
    - A `Group` is initialized with an attribute from the database, and a value in its domain
    - For example, `Constraint(Group("Gender", "F"), (4, 2))` encodes the constraint:
    > At least 2 of the top-4 candidates should belong to the group `Gender=F`
    - When initializing `Constraint`, the optional `sense` keyword argument can be `L` or `U` for at-least and at-most respectively.

### Rankings

* `Ranking` holds an SPJ query with (1) a WHERE clause and (2) an ORDER BY clause.
    - An instance of `Ranking` is initialized with an SQL query (as a string)

### Refinements

* With a `Ranking` and a set of `Constraints`, we may refine the query by calling the `refine` method on the `Ranking` object
    - For our example, we would call `ranking.refine(constraints)`
    - `refine` can be configured with many parameters, such as
        + `max_deviation`: Maximum average deviation allowed from the constraint set
        + `useful_method`: One of `UsefulMethod.QUERY_DISTANCE, UsefulMethod.MAX_ORIGINAL, UsefulMethod.KENDALL_DISTANCE`
        + `method`: One of `RefinementMethod.MILP_OPT, RefinementMethod.MILP, RefinementMethod.BRUTE_PROV, RefinementMethod.BRUTE` 

## Testing procedure

* The whole testing part was finished in the [ranking_refinements/test.ipynb] file.
* We tried with the multiple examples in the main function. To specify we will illustrate the procedure with `candidate.csv`
* The initial query sql is `'SELECT * FROM "data/candidates.csv" WHERE ("Major" = \'CS\' OR Major = \'EE\') AND "Hours" >= 90 AND "Hours" <= 100 ORDER BY "Gpa" DESC'`. After the refinement the query was changed to `"SELECT * FROM 'data/candidates.csv' WHERE (Major = 'CS' OR Major = 'EE') AND Hours >= 90 AND Hours <= 110 ORDER BY Gpa DESC"`. And after replace the initial query with the refined query. We found out the the output is consistent.