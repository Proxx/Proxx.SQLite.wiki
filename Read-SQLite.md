### .NAME     
>    Read-SQLite
        
        
### .SYNOPSIS     
>    Excutes SELECT query on the database       
        
        
### .PARAMETERS      
```      
      
-Connection <SQLiteConnection>
    
    Required?                    true
    Position?                    named
    Default value                
    Accept pipeline input?       false
    Accept wildcard characters?  false
    

-Query <String>
    
    Required?                    true
    Position?                    named
    Default value                
    Accept pipeline input?       true (ByValue)
    Accept wildcard characters?  false
    

-ReturnObject [<SwitchParameter>]
    Outputs records line by line this way its more pipeline aware but with a decrease in speed
    
    Required?                    true
    Position?                    named
    Default value                False
    Accept pipeline input?       true (ByValue)
    Accept wildcard characters?  false
      
```      

### .INPUTS        
>    System.String       
         
### .OUTPUTS      
>    DataTable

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
         
