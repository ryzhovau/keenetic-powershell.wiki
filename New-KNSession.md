---
external help file: Keenetic-help.xml
Module Name: Keenetic
online version: https://github.com/ryzhovau/keenetic-powershell
schema: 2.0.0
---

# New-KNSession

## SYNOPSIS
Authentificate on Keenetic device and save session parameters.

## SYNTAX

```
New-KNSession [[-Target] <Uri>] [-Credential] <PSCredential> [-AsDefaultSession] [<CommonParameters>]
```

## DESCRIPTION
Process auth challenge on given device and output result for use in future.
Please note about session expiration after few minutes of inactivity.

## EXAMPLES

### ПРИМЕР 1
```
Get-Credential | New-KNSession -Target https://my.keenetic.com -AsDefaultSession
```

Log onto Keenetic Router on given URL and credentials and save session parameters in memory for further use.

### ПРИМЕР 2
```
$Session = New-KNSession -Credential (Get-Credential)
```

Log onto Keenetic Router on default address 'http://my.keenetic.net' and return session parameters as an object.

## PARAMETERS

### -Target
URL to connect, like 'http://192.168.0.1' or 'https://my.keenetic.pro'.
Presumes 'http://my.keenetic.net' if omitted.

```yaml
Type: Uri
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: Http://my.keenetic.net
Accept pipeline input: False
Accept wildcard characters: False
```

### -Credential
User name and password for target device

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -AsDefaultSession
Store session parameters to $DefaultKNSession instead of returning object

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### KNSession
## NOTES
General notes

## RELATED LINKS

[https://github.com/ryzhovau/keenetic-powershell](https://github.com/ryzhovau/keenetic-powershell)

