---
external help file: Keenetic-help.xml
Module Name: Keenetic
online version: https://github.com/ryzhovau/keenetic-powershell
schema: 2.0.0
---

# Get-KNUser

## SYNOPSIS
List Keenetic users.

## SYNTAX

```
Get-KNUser [[-Session] <KNSession>] [<CommonParameters>]
```

## DESCRIPTION
Returns list of users with tags and NT/MD5-hashed passwords

## EXAMPLES

### ПРИМЕР 1
```
Get-KNUsers -Session $Keenetic_Giga
```

Show device users form $Keenetic_Giga session

### ПРИМЕР 2
```
Get-KNUsers
```

Retrive device users from default session.
Command let will raise an exception if default session is not defined.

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
General notes

## RELATED LINKS

[https://github.com/ryzhovau/keenetic-powershell](https://github.com/ryzhovau/keenetic-powershell)

