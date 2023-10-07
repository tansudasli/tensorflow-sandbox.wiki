* REGEXP vs SUBSTR 
> REGEXP is a where clause.. not a select or you can not parse a string (use SUBSTR) as in programming languages.

```
Select SUBSTR(name, 1, 3) AS nam
  From students
 where name REGEXP '^to'
```