# Pine Script error codes

[![The table of Pine Script errors](media/table.jpg)](https://joshautomated.com/pine-errors)

TradingView gives the errors of Pine Script a number: **CE** for the editor, **CW** for a warning, **RE** for a runtime error on the chart. This is a list of 86 of them, with the words of the message and what it means.

Every one was provoked on purpose in the Pine Editor or on a chart (version 6). Behind each number is a page with the broken script, the exact message and the mended script. To search by a pasted message: [joshautomated.com/pine-errors](https://joshautomated.com/pine-errors).

**The whole script does not compile?** Paste it into the [Pine Script fixer](https://joshautomated.com/tools/pine-script-fixer). It mends old names, brackets, indents and types, turns versions 1 to 5 into version 6, and says what only you can decide. It runs in your browser, nothing is uploaded.

## Runtime errors (RE): the red mark on the chart

The indicator is on the chart, a red **!** stands next to its name, and a window says *Runtime error* with a number. Most of these can be mended in the settings, even if the script is not yours: each page starts with what a user can do.

| Number | Message | What it means |
|---|---|---|
| [RE10000](https://joshautomated.com/pine-errors/re10000) | String is too long | A text has grown beyond what Pine can hold: 40,960 characters. |
| [RE10001](https://joshautomated.com/pine-errors/re10001) | Invalid value of the 'length' argument (0) | A length must be at least 1. Here it is 0 or less, or it is still empty. |
| [RE10004](https://joshautomated.com/pine-errors/re10004) | References too many historical candles | The function is asked to look back over more than 5,000 bars. That is the limit of Pine. |
| [RE10007](https://joshautomated.com/pine-errors/re10007) | Invalid number of bars back | The square brackets look further back than Pine can: close[5300]. 5,000 is the most. |
| [RE10008](https://joshautomated.com/pine-errors/re10008) | Too far from the current bar (-1 bars back) | The brackets hold a negative number: close[-1]. That would be the next bar, and nobody has it yet. |
| [RE10020](https://joshautomated.com/pine-errors/re10020) | Cannot be drawn further than 500 bars | A line, a label or a box reaches more than 500 bars into the future. |
| [RE10022](https://joshautomated.com/pine-errors/re10022) | Loop takes too long to execute (> 500 ms) | One loop ran for more than half a second on a single bar, and TradingView stopped it. |
| [RE10024](https://joshautomated.com/pine-errors/re10024) | Invalid qty value in strategy.entry() | The order asks for an amount that is negative, empty or far too large. |
| [RE10026](https://joshautomated.com/pine-errors/re10026) | Too far from the current bar index | The start of the line or label lies too many bars back, or in front of the first bar of the chart. |
| [RE10035](https://joshautomated.com/pine-errors/re10035) | Cannot create an array with a negative size | A list is made with a negative number of places. |
| [RE10039](https://joshautomated.com/pine-errors/re10039) | Out of table bounds | The script writes into a column or a row that the table does not have. |
| [RE10041](https://joshautomated.com/pine-errors/re10041) | Cannot access the field of an undefined object | The script asks for a field of an object that is still na. There is nothing there to ask. |
| [RE10043](https://joshautomated.com/pine-errors/re10043) | Array is too large | A list holds at most 100,000 values. |
| [RE10044](https://joshautomated.com/pine-errors/re10044) | Index 'from' should be less than index 'to' | array.slice() gets a start that lies behind the end. |
| [RE10045](https://joshautomated.com/pine-errors/re10045) | Index is out of bounds | The script asks a list for a place that it does not have. |
| [RE10052](https://joshautomated.com/pine-errors/re10052) | Cannot call array methods when id of array is na | There is no list yet. The name exists, but nothing was ever put behind it. |
| [RE10061](https://joshautomated.com/pine-errors/re10061) | Invalid value of the 'timeframe' argument | The timeframe that the script asks for does not exist. |
| [RE10066](https://joshautomated.com/pine-errors/re10066) | The chart's timeframe must be greater or equal | The script wants to look inside each bar, and the bars of your chart are already smaller than what it asks for. |
| [RE10075](https://joshautomated.com/pine-errors/re10075) | The row index is out of bounds | The script asks a matrix for a row or a column that it does not have. |
| [RE10082](https://joshautomated.com/pine-errors/re10082) | Matrix.mult: columns must equal rows | Two matrices are multiplied whose shapes do not go together. |
| [RE10108](https://joshautomated.com/pine-errors/re10108) | Cannot call shift() if array is empty | array.shift() or array.pop() is asked to take a value out of a list in which there is none. |
| [RE10137](https://joshautomated.com/pine-errors/re10137) | Too many unique request.*() calls | The script fetches more than 40 other charts. That is the limit of the plan it runs on. |
| [RE10139](https://joshautomated.com/pine-errors/re10139) | Memory limits exceeded | The script keeps more in its memory than TradingView allows. |
| [RE10140](https://joshautomated.com/pine-errors/re10140) | The script creates too many plots | A script may draw at most 64 plots, and some of yours count more than once. |
| [RE10142](https://joshautomated.com/pine-errors/re10142) | No volume is provided by the data vendor | Your data source gives no volume for this market, and the indicator cannot work without it. |
| [RE10143](https://joshautomated.com/pine-errors/re10143) | The requested historical offset is beyond the buffer's limit | The script suddenly looks further back than it did on all bars before, and Pine has not kept that much. |
| [no number](https://joshautomated.com/pine-errors/invalid-symbol) | Invalid symbol | The market that the script asks for does not exist, or it is written in another way. |
| [no number](https://joshautomated.com/pine-errors/too-slow) | Script takes too long to calculate | The whole script needs more time than your plan of TradingView allows. |
| [no number](https://joshautomated.com/pine-errors/unmatched-braces) | Unmatched braces in the pattern | A curly bracket in the pattern of str.format() is never closed. |

## Compile errors (CE): the red line in the Pine Editor

The editor underlines a place and puts the number behind the message.

| Number | Message | What it means |
|---|---|---|
| [CE10004](https://joshautomated.com/pine-errors/ce10004) | Mismatched character | Pine was in the middle of a word or a text and met a character that cannot stand there. |
| [CE10005](https://joshautomated.com/pine-errors/ce10005) | No viable alternative at character | There is a character in this line that Pine Script does not know. The message names it. |
| [CE10006](https://joshautomated.com/pine-errors/ce10006) | Required (...)+ loop did not match anything | A name begins with a digit. Pine reads the digit as a number and is lost at the first letter behind it. |
| [CE10009](https://joshautomated.com/pine-errors/ce10009) | Extraneous input | There is one character too many. The line would be right without it. |
| [CE10013](https://joshautomated.com/pine-errors/ce10013) | Mismatched input | Pine waited for something else at this place. The message says what stood there and what it was waiting for. |
| [CE10015](https://joshautomated.com/pine-errors/ce10015) | Missing closing parenthesis | One bracket is opened and never closed. |
| [CE10027](https://joshautomated.com/pine-errors/ce10027) | You cannot use strategy functions in indicator script | The script starts with indicator(), and further down it gives an order. Only a script that starts with strategy() may do that. |
| [CE10039](https://joshautomated.com/pine-errors/ce10039) | Strategy.entry() cannot have a negative qty | The order asks for a negative amount. The direction never comes from a minus. |
| [CE10041](https://joshautomated.com/pine-errors/ce10041) | Invalid value for max_bars_back | The script asks for more bars of history than Pine keeps. 5,000 is the most. |
| [CE10042](https://joshautomated.com/pine-errors/ce10042) | Strategy.exit must have at least one parameter | strategy.exit() has no target and no stop, so it does not know when to get out. |
| [CE10068](https://joshautomated.com/pine-errors/ce10068) | Invalid argument, possible values | This place takes only one of a few fixed values. The message lists every one of them. |
| [CE10077](https://joshautomated.com/pine-errors/ce10077) | Defval must be between minval and maxval | The default of an input lies below its own minval or above its maxval. |
| [CE10079](https://joshautomated.com/pine-errors/ce10079) | Defval should be in options | The default of an input is not one of its own choices. |
| [CE10080](https://joshautomated.com/pine-errors/ce10080) | Cannot include a timeframe argument | The script has timeframe in its first line and draws labels, lines or boxes. Pine allows one or the other. |
| [CE10087](https://joshautomated.com/pine-errors/ce10087) | Cannot assign a new value to the built-in variable | close, open, high, volume and all other names that Pine brings along can be read, never changed. |
| [CE10088](https://joshautomated.com/pine-errors/ce10088) | Cannot modify global variable in function | A function may read a variable from outside, but it may not change it. |
| [CE10095](https://joshautomated.com/pine-errors/ce10095) | Is already defined | The same name is made twice in the same place. |
| [CE10097](https://joshautomated.com/pine-errors/ce10097) | Value with NA type cannot be assigned | na means “nothing”, and from nothing Pine cannot tell what kind of value will come later. |
| [CE10099](https://joshautomated.com/pine-errors/ce10099) | Only libraries can contain exported functions | Only a library can hand functions on to other scripts. This one is an indicator. |
| [CE10101](https://joshautomated.com/pine-errors/ce10101) | The condition must evaluate to a bool value | The condition of an if must be a question with yes or no as its answer. This is a number. |
| [CE10113](https://joshautomated.com/pine-errors/ce10113) | Function already defined | Two functions have the same name and take the same number of values. Pine cannot tell which one you mean. |
| [CE10115](https://joshautomated.com/pine-errors/ce10115) | Too many arguments passed | The function gets more values than it takes. The message counts them for you. |
| [CE10120](https://joshautomated.com/pine-errors/ce10120) | Does not have an argument with the name | The function is right, the name of the setting is not. Mostly it is a name from an older version of Pine. |
| [CE10123](https://joshautomated.com/pine-errors/ce10123) | An argument of … type was used but … is expected | The function gets the wrong kind of value. The message names three things: what you gave, what kind it is, and what kind is expected. |
| [CE10149](https://joshautomated.com/pine-errors/ce10149) | Is not a valid type keyword | The word in front of the name should say what kind of value it is, and Pine does not know this word. |
| [CE10150](https://joshautomated.com/pine-errors/ce10150) | Cannot be used as a variable or function name | var and some other words belong to the language. They cannot be the name of something. |
| [CE10156](https://joshautomated.com/pine-errors/ce10156) | Syntax error at input | The word or character in the message stands where Pine does not expect it. The mistake is often just before it, or at the end of the line above. |
| [CE10157](https://joshautomated.com/pine-errors/ce10157) | Syntax error after the argument | A value without a name stands behind one that has a name. Pine wants it the other way round. |
| [CE10159](https://joshautomated.com/pine-errors/ce10159) | Is not a valid type qualifier | Two words stand next to each other that Pine does not know as a pair, so it takes the first one for a type. Nearly always it is elseif. |
| [CE10165](https://joshautomated.com/pine-errors/ce10165) | No value assigned to the parameter | The function needs one more value. The message gives its name. |
| [CE10173](https://joshautomated.com/pine-errors/ce10173) | Cannot assign a value of this type | The variable was announced as one kind of value and gets another. |
| [CE10178](https://joshautomated.com/pine-errors/ce10178) | Max_lines_count is greater than the maximum | The script asks for more lines, labels or boxes than Pine will keep. 500 of each is the most. |
| [CE10187](https://joshautomated.com/pine-errors/ce10187) | Cannot compare a value to na directly | na is not a value, it is the absence of one. Nothing is equal to it, so == na has no use. |
| [CE10188](https://joshautomated.com/pine-errors/ce10188) | Cannot use plot in local scope | plot() has to stand at the left edge of the script. It cannot stand inside an if, a for or a function. |
| [CE10197](https://joshautomated.com/pine-errors/ce10197) | Is not a valid statement | A number stands alone, and nothing is done with it. |
| [CE10198](https://joshautomated.com/pine-errors/ce10198) | Object has no field | The object does not have what you ask it for. |
| [CE10235](https://joshautomated.com/pine-errors/ce10235) | Return type of one of the if or switch blocks | An if or a switch that gives a value must give the same kind in every branch. |
| [CE10239](https://joshautomated.com/pine-errors/ce10239) | Quantities of tuple elements do not match | A function gives several values at once, and there are more or fewer names on the left than values on the right. |
| [CE10243](https://joshautomated.com/pine-errors/ce10243) | Scripts must contain one declaration statement | Every script has exactly one line that says what it is: indicator(), strategy() or library(). |
| [CE10246](https://joshautomated.com/pine-errors/ce10246) | An indicator must contain at least one plot | The script works something out and shows nothing. An indicator must draw, color or warn at least once. |
| [CE10248](https://joshautomated.com/pine-errors/ce10248) | Version is not supported | The first line names a version of Pine that does not exist. |
| [CE10271](https://joshautomated.com/pine-errors/ce10271) | Could not find function or function reference | Pine does not know a function with this name. Mostly it is the old name of one that still exists. |
| [CE10272](https://joshautomated.com/pine-errors/ce10272) | Undeclared identifier | Pine does not know the name in quotation marks. It was never made, it is spelt differently, or it lives inside another block. |
| [CE10275](https://joshautomated.com/pine-errors/ce10275) | Timestamp: unrecognized datetime format | timestamp() cannot read the date in the text. |
| [CE10276](https://joshautomated.com/pine-errors/ce10276) | Invalid value for begin_pos of str.substring | str.substring() is asked to start behind the end of the text. |
| [CE10290](https://joshautomated.com/pine-errors/ce10290) | History-referencing operator on fields | You want the value a field had one bar ago. The square brackets then belong to the object, not to the field. |
| [CE10294](https://joshautomated.com/pine-errors/ce10294) | Cannot assign to read only property 'isMutable' | This message is not meant for you. It comes from inside TradingView's own editor, at the moment a script tries to change a name that belongs to Pine. |
| [no number](https://joshautomated.com/pine-errors/compilation-timed-out) | Pine compilation was timed out | After about a minute TradingView gave up reading the script. |
| [no number](https://joshautomated.com/pine-errors/no-such-library) | The user does not have a published library titled | The script uses a library that TradingView cannot find under this name. |

## Warnings (CW)

The script runs. Something in it is probably not what you meant.

| Number | Message | What it means |
|---|---|---|
| [CW10002](https://joshautomated.com/pine-errors/cw10002) | Call might not execute on every bar | A function that needs every bar stands behind an and. When the first half is no, Pine does not even look at the second, and the function misses that bar. |
| [CW10003](https://joshautomated.com/pine-errors/cw10003) | Should be called on each calculation for consistency | A function that remembers earlier bars stands inside an if. On the bars where the if is no, it misses the price, and its result is wrong from then on. |
| [CW10004](https://joshautomated.com/pine-errors/cw10004) | Extract the call from the ternary operator | A function that remembers earlier bars stands in one half of a condition ? a : b. On the other bars it is not worked out, and it misses them. |
| [CW10011](https://joshautomated.com/pine-errors/cw10011) | Shadowing built-in variable | You made a variable with the name of one that Pine brings along. From this line on yours counts, and the price of the same name is hidden. |
| [CW10013](https://joshautomated.com/pine-errors/cw10013) | Shadowing variable which exists in parent scope | Inside the if a second variable with the same name is made. It lives only there, and the one outside never changes. |
| [CW10026](https://joshautomated.com/pine-errors/cw10026) | Inputs with the inline argument might not align correctly | Two settings share one line, and both have a title. They may not stand straight. |
| [PINE_VERSION_OUTDATED](https://joshautomated.com/pine-errors/pine-version-outdated) | This version of Pine Script is outdated | The script is written in an older version of Pine. It still runs, and TradingView recommends version 6. |
| [SHORT_TITLE_TOO_LONG](https://joshautomated.com/pine-errors/short-title-too-long) | The shorttitle is too long | The short name is longer than 10 characters. It is the one that stands on the chart. |

## The five that come up most in scripts written by a chat assistant

They mix the names of old versions with the new ones, and Python with Pine.

```pine
//@version=6
indicator("My script", overlay = true)      // study() is gone
len = input.int(14, "Length", minval = 1)   // input(14, type = input.integer) is gone
ma  = ta.sma(close, len)                    // sma() needs ta. in front
d   = request.security(syminfo.tickerid, "D", close)   // security() needs request. in front
plot(ma, color = color.new(color.blue, 30)) // transp is gone
plot(d)
```

## A number is missing?

Open an issue with the number, the message and the smallest script that shows it.

---

TradingView and Pine Script are trademarks of TradingView, Inc. This list is independent and not affiliated with TradingView. The list may be used anywhere with a link to this page.
