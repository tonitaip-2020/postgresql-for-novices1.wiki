# postgresql-for-novices wiki

## For users

* [FAQ](https://github.com/Project-C-SQL/postgresql-for-novices/wiki#faq)
* [Configuration](https://github.com/Project-C-SQL/postgresql-for-novices/wiki#configuration)

## For developers and maintainers

* [Program architecture](https://github.com/Project-C-SQL/postgresql-for-novices/wiki/Program-architecture)
  * [Semantic analysis](https://github.com/Project-C-SQL/postgresql-for-novices/wiki/Semantic-analysis)
  * [Syntactic analysis](https://github.com/Project-C-SQL/postgresql-for-novices/wiki/Syntactic-analysis)
  * [Psql wrapper](https://github.com/Project-C-SQL/postgresql-for-novices/wiki/Psql-wrapper) 
* [Code style & paradigm](https://github.com/Project-C-SQL/postgresql-for-novices/wiki/Code-style-&-paradigm)
* Testing

## Project info(graphics)

* Project poster

# FAQ:

# Configuration:
The configuration files are read in order from: /etc/pg4n.conf then from $XDG_CONFIG_HOME/pg4n.conf, or if $XDG_CONFIG_HOME is not set, from $HOME/.config/pg4n.conf, and lastly from $PWD/pg4n.conf, with each new value introduced in latter files overriding the previous value.

Options in the configuration file are written like: "option_name value" where value may be: true, 1, yes, false, 0, no

By default all warnings are enabled. Warnings can be disabled by warning type (which can be found from every warning message's end) e.g.
```
CmpDomains false
```
