ActiveWorkflow is an automation platform on which different agents are combined in
workflows. In this documentation for our ActiveWorkflow agents you will find information
on the SMS agent and the voice agent.

### Function

The SMS agent allows you to integrate an automated SMS dispatch into your workflow.

#### Installation

Please find detailed installation instructions in
the [SMS Agent repository](https://github.com/sms77io/active-workflow-sms/blob/master/README.md)

#### Setting options

`apiKey` Your API key from sms77.io. The option can also be defined as environment
variable SMS77_API_KEY.

`debug` _true_ or _false_ Enable the debug function if you don't want to actually send
your SMS, but test the dispatch

`delay` _null_ sends the SMS immediately A value in _Unix timestamp_ or format _yyyy-mm-dd
hh:ii_ sends the SMS at the time you set

`flash` _true_ or _false_ Enable to send a flash SMS

`foreign_id` _null_ does not set a foreign ID Alternatively enter value to be returned on
callback. Max. 64 characters, allowed characters: a-z, A-Z, 0-9, .-_@

`from` _null_ sends stored default sender Alternatively enter your sender name here,
maximum of eleven alphanumeric characters

`label` _null_ sends SMS without a label Alternatively enter
a [label](https://help.sms77.io/en/labels-1) here

`no_reload` _true_ or _false_ _true_
disables reload block and enables resending of identical messages within 180 seconds after
sending

`performance_tracking` _true_ or _false_ _true_
enables [performance tracking](https://help.sms77.io/en/performance-tracking-1) for URL in
SMS text

`text` _null_ does not send any text in the SMS Alternatively enter the desired content of
the message here

`to` Recipient number - you may set numbers, but also contacts and group names. Separate
multiple recipients by commas.

`ttl` _null_ sets the default validity period of 48 hours. Alternatively, specify the
desired validity period in minutes

`udh` _null_ uses
default [user data header](https://en.wikipedia.org/wiki/User_Data_Header) If you specify
a value yourself and the variable

`text` contains hexcode, the message will be sent as 8-bit binary SMS

`unicode` _true_ or _false_ _true_ forces a Unicode encoding. By default, Unicode SMS will
be recognized automatically.

`utf8` _true_ or _false_ _true_ enforces UTF8 character set and overrides API
auto-detection

### Support

Need help installing or using our ActiveWorkflow
agents? [Contact us](mailto:support@sms77.io)!