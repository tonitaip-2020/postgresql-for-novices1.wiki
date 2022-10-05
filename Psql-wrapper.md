# Interfaces

Constructor is the only currently required interface:

`Wrapper(db_name: str, hook_f: str->str)`

`db_name` is name of the database psql needs to access

`hook_f` is the function that the wrapper sends prettified user input & program output to, and from where it gets its helpful messages to inject before next prompt.

# Architecture

The psql wrapper module has following requirements:
- Handle a user's psql session transparently with select injections to psql output.
- Get query statements and their results, and sanitize them for syntactic analysis