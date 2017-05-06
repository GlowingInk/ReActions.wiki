Modify text on existing sign (set new text or clear defined lines)

`SIGN_SET_LINE loc:<location> [newText] [clearLine]`

|Parameter|Parameter value| Description |
|---------|---------------|-------------|
|`<location>`|[`<Location>`](Location-Format)| Sign location |
|`[newText]`| `[line1:<Text>]` `[line2:<Text>]` `[line3:<Text>]` `[line4:<Text>]` | New text for defined lines<br />Example:<br />`SIGN_SET_LINE loc:world,100,100,100 line1:Hello line2:fromgate` |
|`[clearLine]`| `clear:<lineNumber>` `[,<lineNumber>]...` | Line to clear (text will removed)<br />Example:<br />`SIGN_SET_LINE  loc:world,100,100,100 clear:1,2` |
 
