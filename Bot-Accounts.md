When using "Bot Accounts" the major differences are:

* Webhooks for message:created only trigger when the Bot is mentioned by name
* Unable to read messages in rooms using the Spark API
* Unable to become moderators

Differences with trigger.args using Flint with a "Bot Account":

* If defining a flint.hears() using a string, trigger.args is a filtered array of words from the message that begin with the first match of the string. 

    * For example if the message.text is `'Bot, find me tacos!'` (where Bot is the mentioned name of the Bot Account) and the hears string is defined as `'find'`, then: 
        * args[0] : `'find'`
        * args[1] : `'me'`
        * etc..
 
    * If the message text is "Find me tacos, Bot!", then: 
        * args[0] : `'Find'`
        * args[1] : `'me'`
        * args[2] : `'tacos,'`
        * args[3] : `'Bot!'`
