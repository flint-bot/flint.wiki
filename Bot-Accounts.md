**When using "Bot Accounts" the major differences are:**

* Webhooks for message:created only trigger when the Bot is mentioned by name
* Unable to read messages in rooms using the Spark API
* Unable to become moderators

**Differences with trigger.args using Flint with a "Bot Account":**

The trigger.args array is a shortcut in processing the trigger.text string. It consists of an array of the words that are in the trigger.message string split by one or more spaces. Punctation is included if there is no space between the symbol and the word. With bot accounts, this behaves a bit differently. 

* If defining a flint.hears() using a string (not regex), trigger.args is a filtered array of words from the message that begin with the first match of the string. 

    * For example if the message.text is `'Yo yo yo Bot, find me tacos!'` (where Bot is the mentioned name of the Bot Account) and the hears string is defined as `'find'`, then: 
        * args[0] : `'find'`
        * args[1] : `'me'`
        * etc..
 
    * If the message text is "Hey, Find me tacos, Bot!", then: 
        * args[0] : `'Find'`
        * args[1] : `'me'`
        * args[2] : `'tacos,'`
        * args[3] : `'Bot!'`

* If defining a flint.hears() using regex, the trigger.args array is the entire message.