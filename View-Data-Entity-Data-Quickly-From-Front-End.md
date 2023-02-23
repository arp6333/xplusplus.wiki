You can use '/data' or '/data/<EntityName>' in the URL to view the data in the entity quickly from the front-end. The entity name **IS** case sensitive!

After the Data Entity name in the url address place a ? then you can start adding the parameters the & will let you add multiple parameters.

Example: (don't worry about spacing and non-URL characters as they will be fixed once you hit enter)

```
-url-.dynamics.com/data/SalesInvoiceLines?cross-company=true&$filter=InvoiceId eq 'INV000000001'
```

Some query options:
* $filter
* $count
* $orderby
* $skip
* $top
* $select

Filter options:

$filter:
* Equals (eq)
* Not equals (ne)
* Greater than (gt)
* Greater than or equal (ge)
* Less than (lt)
* Less than or equal (le)
* And
* Or
* Not

https://docs.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/data-entities/odata