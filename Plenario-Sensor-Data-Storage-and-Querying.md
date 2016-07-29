Storing sensor readings in Redshift:

**Temperature Table:**
```sql
     nodeid      |      datetime       | sensor  | temperature
-----------------+---------------------+---------+------------
 ArrayOfThings1  | 2008-02-15 15:15:15 | TMP112  |      89.3  
```

**Magnetic Field Table:**
````sql
     nodeid      |      datetime       | sensor  |  X  |  Y  |  Z
-----------------+---------------------+---------+-----+-----+------
 ArrayOfThings1  | 2008-02-15 15:15:15 | UBQ120  | 0.7 | 1.3 | 4.2
```
