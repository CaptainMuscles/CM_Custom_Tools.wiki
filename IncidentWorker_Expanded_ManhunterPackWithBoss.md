This IncidentWorker will create a manhunter pack with one 'boss' creature of a specified PawnKindDef and a group of other pawns in the same manner as IncidentWorker_Expanded_ManhunterPack. The total point value of the attack will stay the same (so there will be a few less 'follower' animals in this incident than you would get in IncidentWorker_Expanded_ManhunterPack).

`pawnKind` determines the type of the boss creature.

The remaining pawns will be of a random type specified in `pawnKinds`.

`letterLabel` will be used as the title for the alert letter. If not present, the default label for manhunter packs will be used.
`letterText` will be used as the text for the alert letter. If not present, the default text for manhunter packs will be used.

The following example creates a manhunter pack incident with either yorkshire terriers or cats, led by a thrumbo:
```xml
  <CM_Custom_Tools.IncidentDefExpanded>
    <defName>CM_Custom_Tools_Example_BossPetAttack</defName>
    <label>crazy old thrumbo attack</label>
    <targetTags>
      <li>Map_PlayerHome</li>
    </targetTags>
    <workerClass>CM_Custom_Tools.IncidentWorkers.IncidentWorker_Expanded_ManhunterPackWithBoss</workerClass>
    <baseChance>2.0</baseChance>
    <category>ThreatBig</category>
    <pointsScaleable>true</pointsScaleable>
    <tale>ManhunterPack</tale>
    <letterHyperlinkHediffDefs>
      <li>Scaria</li>
    </letterHyperlinkHediffDefs>
    <pawnKind>Thrumbo</pawnKind>
    <pawnKinds>
      <li>YorkshireTerrier</li>
      <li>Cat</li>
    </pawnKinds>
    <letterLabel>Crazy Old Thrumbo Attack</letterLabel>
    <letterText>A crazy old thrumbo is attacking the colony, and it brought all of its pets with it!</letterText>
  </CM_Custom_Tools.IncidentDefExpanded>
```