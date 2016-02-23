### Name
>    New-SQLiteTable
### .SYNOPSIS
>    

### .PARAMETERS
```

    -Connection <SQLiteConnection>
        Specifies the Connection object.

        Required?                    true
        Position?                    named
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Conn <SQLiteConnection>
        Specifies the Connection object.

        This is an alias of the Connection parameter.

        Required?                    true
        Position?                    named
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Transaction <SQLiteTransaction>
        Specifies an Transaction object.

        Required?                    false
        Position?                    named
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -InputObject <PSObject[]>

        Required?                    false
        Position?                    named
        Default value
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false

    -Name <string>
        Specifies the SQLite table name.

        Required?                    true
        Position?                    named
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Unique <string>
        Specifies the columns in the table that are UNIQUE.

        Required?                    false
        Position?                    named
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Text <SwitchParameter>
        This wil set all columns to type TEXT.

        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -AllText <SwitchParameter>
        This wil set all columns to type TEXT.

        This is an alias of the Text parameter.

        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -PassThru <SwitchParameter>

        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Temp <SwitchParameter>
        Creates a temporary table

        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false

    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer, PipelineVariable, and OutVariable. For more information, see
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).


```
### .INPUTS

System.Management.Automation.PSObject[]


### .NOTES
```

Proxx.SQLite

    Author: Marco van G. (Proxx) Website: www.Proxx.nl


```
### .RELATED LINKS
>    


