### .NAME     
>    Out-SQLiteTable
        
        
### .SYNOPSIS     
>    Imports data to SQLite table       
        
        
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

PS C:\>$Object | Out-SQLiteTable -Connection $Conn -Name TableName


Inserts Object to table from Pipeline




-------------------------- EXAMPLE 2 --------------------------

PS C:\>Out-SQLiteTable -conn $conn -InputObject $DataTable -Name TableName -Update ColumnName


Inserts or ignores records then updates row where -Update <Column> = Row.Value




-------------------------- EXAMPLE 3 --------------------------

PS C:\>Out-SQLiteTable -conn $conn -InputObject $DataTable -Name TableName


Inserts records or replaces row.

```      
         
### .RELATED LINKS        
>     http://www.proxx.nl/Wiki/Out-SQLiteTable
         
