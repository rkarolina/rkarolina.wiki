## XLOOKUP with Multiple Criteria

If you want to search using a single column, you can use VLOOKUP. See this guide:  
[w3schools VLOOKUP](https://www.w3schools.com/excel/excel_vlookup.php)

In this example, we will find a result based on multiple criteria using the XLOOKUP function.

### Scenario

Imagine you want to find the price of a specific product, for example:
**Black T-shirt in size L**.

Your dataset contains multiple rows, so filtering manually is not efficient.

Instead, you can use **XLOOKUP (X.WYSZUKAJ)** with multiple conditions.

---

### Steps

1. Create a results table with dropdown lists.
2. Select criteria in each input cell.
3. Enter the formula to return the desired value.
4. Enjoy your result 🎉

#### Formula

**EN:**
```excel
=XLOOKUP(1,(C8:C15=C2)*(D8:D15=C3)*(E8:E15=C4),F8:F15,"Not found")
```
**PL:**
```excel
=X.WYSZUKAJ(1;(C8:C15=C2)*(D8:D15=C3)*(E8:E15=C4);F8:F15;"Nie znaleziono")
```

> ### Why `1` is used in the formula?
>
> - TRUE = 1  
> - FALSE = 0  
>
> XLOOKUP searches for the value `1`.
>
> Each condition in the array must evaluate to `1` in order to return a match.
>
> - `1 * 1 * 1 = 1` → all conditions are met  
> - any `0` → result is `0` → at least one condition is not met

#### Result:

<img width="569" height="409" alt="image" src="https://github.com/user-attachments/assets/d9ab2716-68e3-4f95-b57f-fe50a686f111" />


### Equivalent SQL query
If you have access to the Adventure Works database, you can retrieve the same result using SQL:

```SQL
SELECT 
    p.ListPrice
FROM Production.Product p
WHERE 
    Name = 'Classic Vest, M'
    AND Color = 'Blue'
    AND [Size] = 'M'
```