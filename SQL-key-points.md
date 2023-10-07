* REGEXP vs SUBSTR 
> REGEXP is a where clause (filter operators), not a SELECT clause. So, You can not parse a string, as in programming languages. <br>
> Use SUBSTR in SELECT clause to parse a string 

```
Select SUBSTR(name, 1, 3) AS nam
  From students
 where name REGEXP '^to'
```

* NOT vs != or Checking emptiness
> REGEXP, LIKE, =/<>/!= , and IS NULL, BETWEEN/ NOT BETWEEN, IN/NOT IN <br>
> `Where NOT name = "xyz"` or `Where name != "xyz"` are the same