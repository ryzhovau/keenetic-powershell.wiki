---
schema: 2.0.0
---

# Remove-KNSession

## SYNOPSIS
Closes connection session

## SYNTAX

```
Remove-KNSession [[-Session] <KNSession>] [<CommonParameters>]
```

## DESCRIPTION
Log out from router (and destroy session variable for default session).

## EXAMPLES

### ПРИМЕР 1
```
Remove-KNSession -Session $Keenetic_Giga
```

Log out from device.
User defined session variable $Keenetic_Giga still remains available.

### ПРИМЕР 2
```
Remove-KNSession
```

Log out from device and remove default session.
Command-let will raise an exception if default session is not defined.

## PARAMETERS

### -Session
Existing connection session.
Default session used if parameter omitted.

```yaml
Type: KNSession
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: $Global:DefaultKNSession
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://github.com/ryzhovau/keenetic-powershell](https://github.com/ryzhovau/keenetic-powershell)

