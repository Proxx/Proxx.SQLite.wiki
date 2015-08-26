### .NAME     
>    Compress-SQLite
        
        
### .SYNOPSIS     
>    Compress a Sqlite database file       
        
        
### .PARAMETERS      
```      
      
-Connection <SQLiteConnection>
    
    Required?                    true
    Position?                    1
    Default value                
    Accept pipeline input?       true (ByValue)
    Accept wildcard characters?  false
    

-PassThru [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-WhatIf [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Confirm [<SwitchParameter>]
    
    Required?                    false
    Position?                    named
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
      
```      

### .INPUTS        
>    SQLiteConnection       
         
### .OUTPUTS      

### .NOTES      
```      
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




-------------------------- EXAMPLE 3 --------------------------

PS C:\>$conn = Connect-SQLite -path "$env:temp\database.db" | Compress-SQLite -PassThru


this will open the database run the Vacuum method and return the object to the variable $conn

```      
         
### .RELATED LINKS        
>     http://www.proxx.nl/Wiki/Compress-SQLite
         
