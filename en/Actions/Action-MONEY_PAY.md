Withdraw money.
 
Optionally sum can be translated to a custom account. This action requires plugin Vault or Craftconomy3.

`MONEY_PAY <Sum> [World] [Currency] [Target] [Source]`


|Parameter|Parameter value| Description |
|---------|---------------|-------------|
|`<Sum>` |`amount:<number>` | Amount of withdrawing money |
|`[World]`|`world:<worldName>`| Using account of defined world. By default using main (first) world. |
|`[Currency]`| `currency:<currency>`| Use account defined currency. This options is available only for Craftconomy3. By default using main currency. |
|`[Target]` | `target:<targetAccount>` | Account-recipient of withdrawing money |
|`[Source]`| `source:<sourceAccount>` | Account-source of withdrawing money. By default - account of player who initiated the activator |