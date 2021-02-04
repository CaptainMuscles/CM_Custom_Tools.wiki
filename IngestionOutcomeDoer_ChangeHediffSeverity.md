This IngestionOutcomeDoer will alter the severity of a hediff if it is found on the ingesting pawn

`hediffDef` - the name of the HediffDef to affect

`severity` - the amount to alter the hediff severity by

`isScalar` - if set to `true`, the severity of the hediff will be multiplied by the `severity` value

`toleranceChemical` - (*optional*) if given the name of a ChemicalDef, tolerance to this chemical will reduce the effect

`divideByBodySize` - (*optional*) if set to `true`, the effect will be divided by the body size of the user

```xml
<li Class="CM_Custom_Tools.IngestionOutcomeDoers.IngestionOutcomeDoer_ChangeHediffSeverity">
  <hediffDef>AlcoholHigh</hediffDef>
  <divideByBodySize>true</divideByBodySize>
  <isScalar>false</isScalar>
  <severity>-0.10</severity>        
</li>
```