# My Git Learning Journal
## Basics
_Question:_ A commit saves three things. What are they? (Hint: Who, What, Why).
For each commit, the system saves three important things:
1.  **What** was changed? (e.g., line 5 in document X was deleted, two new paragraphs were added in document Y).
2.  **Who** changed it? (The user's name).
3.  **Why** was it changed? (The developer writes a short message, e.g., "Corrected a spelling error in the preface").

_Question:_ What is the "trunk" of the tree in version control terminology?
The history of your project as the trunk of a tree. Each commit is a small ring in the trunk, documenting the growth.

## Architecture
_Question:_ In a Centralized system, what is the "Single Point of Failure"?
**Single Point of Failure:** If the central server fails (e.g., power outage, hard drive crash), no one can work.
 No one can commit, compare versions, or retrieve changes.
 If the server fails completely and there’s no backup, the entire project history is lost.

_Question:_ In a Distributed system, where is the full project history stored?
Instead of a central library, there is a main server, but every developer receives not just the latest version when checking out,
 but a **complete 1:1 copy of the entire library** for their own desk.
 Every developer thus has the complete project history locally on their own computer.

## The Workflow
_Question:_ In the "Supermarket Analogy," what corresponds to the **Shopping Cart**?
The **Staging Area** is your shopping cart.

_Question:_ What command is used to take a snapshot of the cart?
The `git add` command

