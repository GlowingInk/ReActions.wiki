This activator is initiates player clicks sign defined as activator.
 
`/react add SIGN <ActivatorId> [click:left | right | any] [line1:<TextInLine1>] [line2:<TextInLine2>] [line3:<TextInLine3>] [line4:<TextInLine4>]`
 
also you can point to sign-block and type command
 
`/react add SIGN <ActivatorId> [click:left | right | any]`
 
#### Examples:
`/react add SIGN SignActivator line1:[REACTIONS]`

Now you can place sign with text `[REACTIONS]` and initiate activator using right-click for this sign.
 
`/react add SIGN SignActivator click:left line1:[CLICKLEFT]`

Now you can place sign with text `[CLICKLEFT]` and initiate activator using only left-click for this sign.

#### Temporary placeholders provided by this activator
|Placeholder| Description|
|-----------|------------|
| %sign_loc% | Location of sign |
| %sign_line1% | Text in line No 1 |
| %sign_line2% | Text in line No 2 |
| %sign_line3% | Text in line No 3 |
| %sign_line4% | Text in line No 4 |
| %click% | `LEFT` or `RIGHT` according to clicked mouse button |