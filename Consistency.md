## C1 - Consistency Between Fragments and Data Model.

**Description:**
For each data object used in any fragment, the designer should model exactly one class in the data model.
Whenever the designer creates data objects of dependent classes in the data model, the creating activity either has to have a data object of the dominant class as precondition or as another created data object in the same output set.

**Example:**

**Motivation:**

**References:**



## C2 - Consistency Between OLC and Goal State.

**Description:**
All states included in the goal state must be included in the corresponding OLCs.

**Example:**

**Motivation:**

**References:**




## C3 - Consistency Between OLC and Fragments.

**Description:**
Each fragment must be executable, i.e., each state transition in the fragments has to correspond to a state transition in the related OLC.

**Example:**

**Motivation:**

**References:**
