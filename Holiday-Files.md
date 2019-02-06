# Holiday Files

A holiday file is a generated list of holidays to add the the date box. The syntax for the file should be as followed:

### File Format

Suggested file format is .txt.

### Commenting Lines

Lines beginning with the `#` character will not be read.

### Syntax

A line containing a holiday should use the following syntax:

`mm-dd:Name of Holiday`

Note that the month comes _before_ the day. This is contrary to how much of the world does it, but as I live in the US, it was written to match. I apologize to the rest of the world for the way we do things.

Example:

`02-14:Valentine's Day`

Additionally, there are _no spaces_ between the date and the name of the holiday.

**Incorrect:**

`02-14: Valentine's Day`

Additionally, because the the parser splits each line with colons (`:`), you will receive unexpected results if the name of the holiday has a colon in it. `04-15:Birthday: John Smith` will _only_ add the word "Birthday." Suggested format would be `04-15:John Smith's Birthday` instead.