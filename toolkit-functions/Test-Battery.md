<!-- order:67 -->
# Test-Battery

## SYNOPSIS

Tests whether the local machine is running on AC power or not.

## SYNAX

Test-Battery \[-PassThru\] \[\<CommonParameters\>\]

## DESCRIPTION

Tests whether the local machine is running on AC power and returns true/false. For detailed information, use -PassThru option.

## PARAMETERS

\-PassThru \[\<SwitchParameter\>\]

Outputs a hashtable containing the following properties:

IsLaptop, IsUsingACPower, ACPowerLineStatus, BatteryChargeStatus, BatteryLifePercent, BatteryLifeRemaining, BatteryFullLifetime

\<CommonParameters\>

This cmdlet supports the common parameters: Verbose, Debug,

ErrorAction, ErrorVariable, WarningAction, WarningVariable,

OutBuffer, PipelineVariable, and OutVariable. For more information, see

[about_CommonParameters](https:/go.microsoft.com/fwlink/?LinkID=113216).

\-------------------------- EXAMPLE 1 --------------------------

PS C:\\\>Test-Battery

\-------------------------- EXAMPLE 2 --------------------------

PS C:\\\>(Test-Battery -PassThru).IsLaptop

Determines if the current system is a laptop or not.

## REMARKS

To see the examples, type: "get-help Test-Battery -examples".

For more information, type: "get-help Test-Battery -detailed".

For technical information, type: "get-help Test-Battery -full".

For online help, type: "get-help Test-Battery -online"
