* REGEXP vs SUBSTR 
> REGEXP is a where clause (filter operators), not a SELECT clause. So, You can not parse a string (use SUBSTR) as in programming languages.

```
Select SUBSTR(name, 1, 3) AS nam
  From students
 where name REGEXP '^to'
```

* REGEXP, LIKE, =/<>/!= , and IS NULL, BETWEEN/ NOT BETWEEN, IN/NOT IN
> `Where NOT name = "xyz"` or `Where name != "xyz"` are the same