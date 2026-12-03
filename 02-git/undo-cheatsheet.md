\# Git Undo Cheat Sheet



\## git restore



Used to discard changes in a file that have not been committed.



Example:



`git restore filename`



\## git restore --staged



Used to remove a file from the staging area without deleting the changes.



Example:



`git restore --staged filename`



\## git reset --soft HEAD\~1



Moves HEAD back by one commit but keeps the changes staged.



\## git reset --mixed HEAD\~1



Moves HEAD back by one commit and unstages the changes.



This is the default type of `git reset`.



\## git reset --hard HEAD\~1



Moves HEAD back by one commit and removes the changes from the working directory.



\*\*Warning:\*\* This can permanently discard uncommitted changes.



\## Quick Difference



| Command | Main purpose |

|---|---|

| `git restore` | Undo changes in a file |

| `git restore --staged` | Remove changes from staging |

| `git reset --soft` | Undo commit, keep changes staged |

| `git reset --mixed` | Undo commit, keep changes but unstage them |

| `git reset --hard` | Undo commit and discard changes |

