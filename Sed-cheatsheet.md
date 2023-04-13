### Links
- https://www.grymoire.com/Unix/Sed.html#uh-0
- https://www.google.com/search?client=safari&rls=en&q=sed+referece&ie=UTF-8&oe=UTF-8



### Basic usage


#### Replace / substitute command

Syntax : `sed s/pattern/replacement/

Example `sed s/day/night/` or `sed s:day:night:`

**& to refer the matched string**

Eg : `sed 's:app:(&):'` : replace `app` with (app)

**& can be used to repeat pattern also**

Eg : `echo "123 abc" | sed 's/[0-9][0-9]*/& &/'` Will output `123 123 abc`