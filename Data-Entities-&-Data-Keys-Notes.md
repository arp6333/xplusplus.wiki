## When UAT is upgraded / refreshed

> System Administration -> Data management -> Configure entity export to database 

> Click '_SQLDB' source name -> Validate

If encryption key is invalid, would need access to production. Navigate to the same path in Prod and click 'show' to copy & paste key into UAT.
* Repeat for the '_SQLDB_DEV' source, just add in '_DEV' to all '_SQLDB' strings.

## When an existing Data Entity is modified

1. In UAT:
    > System Administration -> Data management -> Data entities
    1. Create new Entity, using the same selections of the modified entity with '_Temp' at the end of the name (or something just to denote it isn't the original)
    2. Click Modify target mapping -> Generate mapping
    3. Make sure all mappings looks valid, delete original entity, remove '_Temp' from name

2. Back to Data entities list

    > System Administration -> Data management -> Data entities
    1. Select created Entity
    2. Publish -> Click '_SQLDB_Dev' Source
    3. Publish (again)

![image](https://user-images.githubusercontent.com/37150799/194648240-dc24d2b8-a44d-482f-bde7-4cc122c0d1a3.png)

3. Create new Export or modify existing Export job by removing and re-adding the entity as such:

    > System Administration -> Data management -> Export (if creating new)

    > System Administration -> Data management -> Select Export project in the Data projects section (if modifying existing)
    1. Set Group name and Description (if creating new)
    2. Remove entity (if existing)
    3. Add entity
    4. Target data format as '_SQLDB_DEV'
    5. Full push only, All fields, & Export across all companies

![image](https://user-images.githubusercontent.com/37150799/194649606-1bccda45-f333-448b-b358-c46a331531c2.png)

***

If 'Entity not published' error:

> System Administration -> Data management -> Data entities

    1. Select created Entity
    2. Publish -> Click '_SQLDB_Dev' Source
    3. Drop entity
    6. Publish (again)

****If that does not work, can also try:****

****vv ALWAYS IN DEV vv****

    1. Go to Prod SQL
    2. Create backup of the data entity table in SQL: Select '_SQLDB_Dev' database -> Right click data entity table -> Tasks -> Export data-tier application
    2. Drop the table

****^^ ALWAYS IN DEV ^^****

    3. Repeat Create new Export step

***

3. Run export job

![image](https://user-images.githubusercontent.com/37150799/194649871-695054f5-0fb6-41ea-b552-442e1373ce62.png)

