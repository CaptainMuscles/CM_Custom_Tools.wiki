This IncidentWorker will create a manhunter pack with the specific requested PawnKindDef.

If `pawnKind` is set, then that pawn kind will be used.

If not, a random pawn kind from `pawnKinds` will be used.

The following example creates a manhunter pack incident with either yorkshire terriers, or cats:
```xml
  <CM_Custom_Tools.IncidentDefExpanded>
    <defName>CM_Custom_Tools_Example_PetAttack</defName>
    <label>cute animals of doom</label>
    <targetTags>
      <li>Map_PlayerHome</li>
    </targetTags>
    <workerClass>CM_Custom_Tools.IncidentWorkers.IncidentWorker_Expanded_ManhunterPack</workerClass>
    <baseChance>2.0</baseChance>
    <category>ThreatBig</category>
    <pointsScaleable>true</pointsScaleable>
    <tale>ManhunterPack</tale>
    <letterHyperlinkHediffDefs>
      <li>Scaria</li>
    </letterHyperlinkHediffDefs>
    <pawnKinds>
      <li>YorkshireTerrier</li>
      <li>Cat</li>
    </pawnKinds>
  </CM_Custom_Tools.IncidentDefExpanded>
```