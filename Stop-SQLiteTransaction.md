### .NAME     
>    Stop-SQLiteTransaction
        
        
### .SYNOPSIS     
>    Stop-SQLiteTransaction -Transaction \<SQLiteTransaction\> -Commit [\<CommonParameters\>]

Stop-SQLiteTransaction -Transaction \<SQLiteTransaction\> -Rollback [\<CommonParameters\>]       
        
        
### .PARAMETERS      
```      
      
-Commit
    
    Required?                    true
    Position?                    Named
    Accept pipeline input?       false
    Parameter set name           Commit
    Aliases                      None
    Dynamic?                     false
    

-Rollback
    
    Required?                    true
    Position?                    Named
    Accept pipeline input?       false
    Parameter set name           Rollback
    Aliases                      None
    Dynamic?                     false
    

-Transaction <SQLiteTransaction>
    
    Required?                    true
    Position?                    Named
    Accept pipeline input?       true (ByValue)
    Parameter set name           (All)
    Aliases                      trns
    Dynamic?                     false
      
```      

### .INPUTS        
>    System.Data.SQLite.SQLiteTransaction
       
         
### .OUTPUTS      
>    System.Object

         
### .RELATED LINKS        
>     
         
