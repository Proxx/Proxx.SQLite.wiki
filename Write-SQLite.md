### .NAME     
>    Compress-SQLite
        
        
### .SYNOPSIS     
>    Compress a Sqlite database file       
        
        
### .PARAMETERS      
```      
```      

### .INPUTS        
>    SQLiteConnection       
         
### .OUTPUTS      
>    System.String

### .NOTES      
```      
Returns: Shrinked database with <int> MB
    
    Author: Proxx
    Web:    www.Proxx.nl 
    Date:    10-06-2015
```      
### .EXAMPLES      
```      
-------------------------- EXAMPLE 1 --------------------------

PS C:\>Compress-SQLite -Connection <SQLiteConnection>


Shrinked database with 36,65 MB




-------------------------- EXAMPLE 2 --------------------------

PS C:\><SQLiteConnection> | Compress-SQLite


Shrinked database with 36,65 MB

```      
         
### .RELATED LINKS        
>     http://www.proxx.nl/Compress-SQLite
         
### .NAME     
>    Connect-SQLite
        
        
### .SYNOPSIS     
>    Connect to SQLite Database file       
        
        
### .PARAMETERS      
```      
      
-Database <String>
    
    Required?                    false
    Position?                    1
    Default value                $(Join-path -Path $MyInvocation.PSScriptRoot -ChildPath "database.db")
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Open [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
      
```      

### .INPUTS        
>    None. You cannot pipe objects to Connect-SQLite       
         
### .OUTPUTS      
>    \<SQLiteConnection\>

### .NOTES      
```      
Author: Proxx
    Web:    www.Proxx.nl 
    Date:    10-06-2015
```      
### .EXAMPLES      
```      
-------------------------- EXAMPLE 1 --------------------------

PS C:\>$conn = Connect-SQLite -Database <FilePath>







-------------------------- EXAMPLE 2 --------------------------

PS C:\>$conn = Connect-SQLite -Database <FilePath> -Open


PS C:\> $conn

PoolCount         : 0
ConnectionString  : Data Source = D:\database.db
DataSource        : database
Database          : main
DefaultTimeout    : 30
ParseViaFramework : False
Flags             : Default
DefaultDbType     : 
DefaultTypeName   : 
OwnHandle         : True
ServerVersion     : 3.8.6
LastInsertRowId   : 0
Changes           : 0
AutoCommit        : True
MemoryUsed        : 69631
MemoryHighwater   : 69673
State             : Open
ConnectionTimeout : 15
Site              : 
Container         :




-------------------------- EXAMPLE 3 --------------------------

PS C:\>$conn = Connect-SQLite -Open


When run in Script the database file is located in $PSscriptRoot with the name: database.db
But if you run this from Console the database file is located in $pwd location




-------------------------- EXAMPLE 4 --------------------------

PS C:\>$conn = Connect-SQLite -Database :MEMORY:


(creates a SQLite database in memory)

```      
         
### .RELATED LINKS        
>     http://www.proxx.nl/Wiki/Connect-SQLite
         
### .NAME     
>    Convert-SQLiteType
        
        
### .SYNOPSIS     
>    Convert-SQLiteType [[-Type] \<string\>]       
        
        
### .PARAMETERS      
```      
      
-Type <string>
    
    Required?                    false
    Position?                    0
    Accept pipeline input?       false
    Parameter set name           (All)
    Aliases                      None
    Dynamic?                     false
      
```      

### .INPUTS        
>    None
       
         
### .OUTPUTS      
>    System.Object

         
### .RELATED LINKS        
>     
         
### .NAME     
>    Disconnect-SQLite
        
        
### .SYNOPSIS     
>    Disconnects from database file       
        
        
### .PARAMETERS      
```      
      
-Connection <SQLiteConnection>
    
    Required?                    true
    Position?                    1
    Default value                
    Accept pipeline input?       true (ByValue)
    Accept wildcard characters?  false
    

-Dispose [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
      
```      

### .INPUTS        
>    \<SQLiteConnection\>       
         
### .OUTPUTS      
>    None.

### .NOTES      
```      
Author: Proxx
    Web:    www.Proxx.nl 
    Date:    10-06-2015
```      
### .EXAMPLES      
```      
-------------------------- EXAMPLE 1 --------------------------

PS C:\>Disconnect-SQLite <System.Data.SQLite.SQLiteConnection>







-------------------------- EXAMPLE 2 --------------------------

PS C:\>Disconnect-SQLite -Connection <System.Data.SQLite.SQLiteConnection> -Dispose


Close the connection and disposes the object.




-------------------------- EXAMPLE 3 --------------------------

PS C:\><SQLiteConnection> | Disconnect-SQLite

```      
         
### .RELATED LINKS        
>     http://www.proxx.nl/Wiki/Disconnect-SQLite
         
### .NAME     
>    Invoke-SQLiteFill
        
        
### .SYNOPSIS     
>    Bulk insert \<DataTable\> to SQLite Table.
WARNING: this will overwrite all Rows in table       
        
        
### .PARAMETERS      
```      
      
-Connection <SQLiteConnection>
    
    Required?                    true
    Position?                    1
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-InputObject <DataTable>
    
    Required?                    true
    Position?                    2
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Name <String>
    
    Required?                    true
    Position?                    3
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Whatif [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
      
```      

### .INPUTS        
>    None. You cannot pipe objects to Invoke-SQLiteFill.       
         
### .OUTPUTS      
>    Count of rows inserted to SQLite Table

### .NOTES      
```      
Author: Proxx
    Web:    www.Proxx.nl 
    Date:    10-06-2015
```      
### .EXAMPLES      
```      
-------------------------- EXAMPLE 1 --------------------------

PS C:\>Invoke-SQLiteFill -conn <SQLiteConnection> -InputObject <DataTable> -Name <String>


Fills Table in SQLite (WARNING: this will overwrite all Rows in table)




-------------------------- EXAMPLE 2 --------------------------

PS C:\>Invoke-SQLiteFill -conn <SQLiteConnection> -InputObject <DataTable> -Name <String> -WhatIf


Creates SQLite transaction inserts rows and then rollsback the transaction

```      
         
### .RELATED LINKS        
>     http://www.proxx.nl/Wiki/Invoke-SQLiteFill
         
### .NAME     
>    Invoke-SQLiteTable
        
        
### .SYNOPSIS     
>    Bulk insert to SQLite Database       
        
        
### .PARAMETERS      
```      
      
-Connection <SQLiteConnection>
    
    Required?                    true
    Position?                    1
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-InputObject <DataTable>
    
    Required?                    true
    Position?                    2
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Name <String>
    
    Required?                    false
    Position?                    3
    Default value                $InputObject.TableName
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Update <String>
    
    Required?                    false
    Position?                    4
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Replace [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Progress [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Whatif [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
      
```      

### .INPUTS        
>    None. You cannot pipe objects to Invoke-SQLiteTable.       
         
### .OUTPUTS      
>    Work in progress (maybe count of updates/inserts)

### .NOTES      
```      
Author: Proxx
    Web:    www.Proxx.nl 
    Date:    10-06-2015
```      
### .EXAMPLES      
```      
-------------------------- EXAMPLE 1 --------------------------

PS C:\>Invoke-SQLiteTable [-conn] <SQLiteConnection> [-InputObject] <DataTable> [[-Name] <String>]


Inserts or ignores records to database table.




-------------------------- EXAMPLE 2 --------------------------

PS C:\>Invoke-SQLiteTable [-conn] <SQLiteConnection> [-InputObject] <DataTable> [[-Name] <String>] [[-Update] <Column>]


Inserts or ignores records then updates row where -Update <Column> = Row.Value




-------------------------- EXAMPLE 3 --------------------------

PS C:\>Invoke-SQLiteTable [-conn] <SQLiteConnection> [-InputObject] <DataTable> [[-Name] <String>] [-Replace]


Inserts records or replaces row.




-------------------------- EXAMPLE 4 --------------------------

PS C:\>Invoke-SQLiteTable [-conn] <SQLiteConnection> [-InputObject] <DataTable> [[-Name] <String>] [-WhatIf]


Shows import query, runs the import but rollsback the changes so no changes are made to database. (debug)

```      
         
### .RELATED LINKS        
>     http://www.proxx.nl/Wiki/Invoke-SQLiteTable/
         
### .NAME     
>    New-SQLiteTable
        
        
### .SYNOPSIS     
>    Create new SQLite table based on InputObject.       
        
        
### .PARAMETERS      
```      
      
-AllText [<SwitchParameter>]
    Sets Column types to TEXT instead of original type (ADO.net truncates decimals this is a way to prevent this)
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-InputObject <Object>
    
    Required?                    true
    Position?                    1
    Default value                
    Accept pipeline input?       true (ByValue)
    Accept wildcard characters?  false
    

-Name <String>
    
    Required?                    true
    Position?                    2
    Default value                $InputObject.TableName
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Connection <SQLiteConnection>
    
    Required?                    true
    Position?                    3
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Unique <Array>
    Sets Column as Unique in database.
    
    Required?                    false
    Position?                    4
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-WhatIf [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-PassThru [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
      
```      

### .INPUTS        
>    \<Objects\> or \<DataTable\>       
         
### .OUTPUTS      
>    \<none\>

### .NOTES      
```      
Author: Proxx
    Web:    www.Proxx.nl 
    Date:    10-06-2015
```      
### .EXAMPLES      
```      
-------------------------- EXAMPLE 1 --------------------------

PS C:\>New-SQLiteTable -conn <SQLiteConnection> -InputObject <Object> -Name <TableName>


Create Sqlite Table from InputObject with Name: <TableName>




-------------------------- EXAMPLE 2 --------------------------

PS C:\>New-SQLiteTable -conn <SQLiteConnection> -InputObject <Object> -Name <TableName> -Unique <Unique column>


Create Sqlite Table from InputObject with Name: <TableName> with Column <Unique column> as Unique.




-------------------------- EXAMPLE 3 --------------------------

PS C:\>New-SQLiteTable -conn <SQLiteConnection> -InputObject <Object> -Name <TableName> -WhatIf


Shows what Query would have been processed without really sending to database (Debug).




-------------------------- EXAMPLE 4 --------------------------

PS C:\>$Object | New-SQLiteTable -conn <SQLiteConnection> -Name <TableName>


Create Sqlite Table from Pipeline with Name: <TableName>

```      
         
### .RELATED LINKS        
>     http://www.proxx.nl/Wiki/New-SQLiteTable
         
### .NAME     
>    Out-SQLiteTable
        
        
### .SYNOPSIS     
>    Creates a \<SQLiteTable\> from an object       
        
        
### .PARAMETERS      
```      
      
-Connection <SQLiteConnection>
    
    Required?                    true
    Position?                    named
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-InputObject <PSObject[]>
    
    Required?                    true
    Position?                    1
    Default value                
    Accept pipeline input?       true (ByValue)
    Accept wildcard characters?  false
    

-Name <String>
    
    Required?                    false
    Position?                    named
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Update <String>
    
    Required?                    false
    Position?                    named
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Replace [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Whatif [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Force [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
      
```      

### .INPUTS        
>    \<Object[]\> or \<DataTable\>       
         
### .OUTPUTS      
>    Success and Error count

### .NOTES      
```      
Author: Proxx
    Web:    www.Proxx.nl 
    Date:    10-06-2015
```      
### .EXAMPLES      
```      
-------------------------- EXAMPLE 1 --------------------------

PS C:\><Object> | Out-SQLiteTable [-Connection] <SQLiteConnection> [[-Name] <String>]


Inserts Object to table from Pipeline




-------------------------- EXAMPLE 2 --------------------------

PS C:\>Out-SQLiteTable [-conn] <SQLiteConnection> [-InputObject] <DataTable> [[-Name] <String>] [[-Update] <Column>]


Inserts or ignores records then updates row where -Update <Column> = Row.Value




-------------------------- EXAMPLE 3 --------------------------

PS C:\>Out-SQLiteTable [-conn] <SQLiteConnection> [-InputObject] <DataTable> [[-Name] <String>] [-Replace]


Inserts records or replaces row.




-------------------------- EXAMPLE 4 --------------------------

PS C:\>Import-SQLiteTable [-conn] <SQLiteConnection> [-InputObject] <DataTable> [[-Name] <String>] [-WhatIf]


Shows import query, runs the import but rollsback the changes so no changes are made to database. (debug)

```      
         
### .RELATED LINKS        
>     http://www.proxx.nl/Wiki/Out-SQLiteTable
         
### .NAME     
>    Read-SQLite
        
        
### .SYNOPSIS     
>    Excutes SELECT query on the database       
        
        
### .PARAMETERS      
```      
      
-Connection <SQLiteConnection>
    
    Required?                    true
    Position?                    1
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Query <String>
    
    Required?                    true
    Position?                    2
    Default value                
    Accept pipeline input?       true (ByValue)
    Accept wildcard characters?  false
      
```      

### .INPUTS        
>    \<String\>       
         
### .OUTPUTS      
>    \<DataTable\>

### .NOTES      
```      
Author: Proxx
    Web:    www.Proxx.nl 
    Date:    10-06-2015
```      
### .EXAMPLES      
```      
-------------------------- EXAMPLE 1 --------------------------

PS C:\>Read-SQLite [-Connection] <SQLiteConnection> [-Query] <String>


Runs the query on database and returns <DataTable> object




-------------------------- EXAMPLE 2 --------------------------

PS C:\>"SELECT * FROM sqlite_master WHERE type='table';" | Read-SQLite [-Connection] <SQLiteConnection>


Runs the query on database and returns <DataTable> object

```      
         
### .RELATED LINKS        
>     http://www.proxx.nl/Wiki/Read-SQLite
         
### .NAME     
>    Write-SQLite
        
        
### .SYNOPSIS     
>    Excutes query on the database       
        
        
### .PARAMETERS      
```      
      
-Connection <SQLiteConnection>
    
    Required?                    true
    Position?                    1
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Query <String>
    
    Required?                    true
    Position?                    2
    Default value                
    Accept pipeline input?       true (ByValue)
    Accept wildcard characters?  false
    

-Whatif [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
      
```      

### .INPUTS        
>    \<String\>       
         
### .OUTPUTS      
>    \<Boolean\>

### .NOTES      
```      
Author: Proxx
    Web:    www.Proxx.nl 
    Date:    10-06-2015
```      
### .EXAMPLES      
```      
-------------------------- EXAMPLE 1 --------------------------

PS C:\>Write-SQLite [-Connection] <SQLiteConnection> [-Query] <String>


Runs the query on database and return $true or $false




-------------------------- EXAMPLE 2 --------------------------

PS C:\>Write-SQLite [-Connection] <SQLiteConnection> [-Query] <String> -Whatif


Runs the query on database then rollsback the transaction.
WARNING: Whatif only works with "INSERT, UPDATE, and DELETE"!!!!!!




-------------------------- EXAMPLE 3 --------------------------

PS C:\>"INSERT INTO TABLE_NAME (column1, column2, column3,...columnN) VALUES (value1, value2, value3,...valueN);" | Write-SQLite [-Connection] <SQLiteConnection>

```      
         
### .RELATED LINKS        
>     http://www.proxx.nl/Wiki/Write-SQLite
         
