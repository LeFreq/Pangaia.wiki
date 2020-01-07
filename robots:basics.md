Android starts with one task:  match owner

When task-list is empty, android enters primary "thought cycle" which means "acquire knowledge" (when [[robot:variables|curiosity]] > 0) or "find owner".

If Owner variable is empty, add to task-list: acquire owner.

Find-owner => if owner then goto owner, else aquire-owner.

Acquire-owner task:  if person visible ask: "Hello, are you my owner?"

Android '''thought cycle''' is one of:  '''acquire''' (receive input) -> '''ruminate'' (match with prior inputs or ask) -> '''printing''' (store knowledge in new nodes) -> '''return''' (back to acquiring or check tasks list if no inputs)

Owner is buyer unless unit has broken a law, then the owner is empty until new owner is set.

Modes:
* '''listening''': suspend tasks, receiving input
* '''en-route''':  on path to performing.
* '''performing''':  directly on-task
* '''returning''': task complete

These are the meta-modes related to the primary '''thought cycle'''.
