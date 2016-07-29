Storing sensor readings in Redshift:

**Temperature Table:**
```sql
     nodeid      |      datetime       |  sensor  | temperature | procedures
-----------------+---------------------+----------+-------------+------------
 ArrayOfThings1  | 2008-02-15 15:15:15 |  TMP112  |     89.3    |   236AF7
```

**Magnetic Field Table:**
```sql
     nodeid      |      datetime       | sensor  |  X  |  Y  |  Z  | procedures
-----------------+---------------------+---------+-----+-----+-----+------------
 ArrayOfThings1  | 2008-02-15 15:15:15 | UBQ120  | 0.7 | 1.3 | 4.2 |   382BB2
```

**Procedure Lookup Table:**
```sql
     key      |      procedure       
--------------+-------------------------------------
    236AF7    | {"plugins": [
                     "TMP112 decoder v2.3.5",
                     "TMP112 encoder v3.4.0",
                     "TMP112 Calibrator v6"
                     ],
                 "info": "all necessary information"
                }
```


