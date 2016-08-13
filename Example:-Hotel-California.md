This example demonstrates how to use several features of the Flint Framework. This example specifically is focusing on the bot.store() and bot.recall() methods. The format of this file is intended to be used with a [plugin loader](https://github.com/nmarus/flint/wiki/Example:-Plugin-Loader), but can be easily adapted to the basic examples.

```javascript
module.exports = function(flint) {

  // set default messages to use markdown globally for this flint instance...
  flint.messageFormat = 'markdown';

  flint.hears(/.*/, function(bot, trigger) {
    
    /* 
     * bot.recall(key) - Returns the value of a key in the bot store. This can be any type of data.
     * 
     * If the key exists, bot.recall will return a reference to that key in the object store of the bot.
     *
     * If the key does NOT exist, it will return 'undefined'.
     */

    /* 
     * bot.store(key, value) - save a key and value to the bot store
     * 
     * If key exists, bot.store() will return 'undefined'
     *
     * If key does NOT exist, bot.store() will create key with the specified value. It will return a reference to     
     * that key in the object store of the bot.
     */

    /* 
     * bot.forget([key]) - Forgets a key in the bot store
     * 
     * If key exists, bot.store() will return 'undefined'
     *
     * If key does NOT exist, bot.store() will create key with the specified value. It will return a reference to     
     * that key in the object store of the bot.
     */
    
    // retrieve value of key 'htc'. When this is ran initially, this will return 'undefined'. 
    var htc = bot.recall('htc');  
    
    // if bot has htc key in it's store... 
    if(htc) { // aka if htc is not false'y (null, undefined, boolean:false, the number 0)
      // get value of key, and link the var 'htcEnabled' to the bots object store
      htc = bot.recall('htc');
    } 
    
    // else, htc key does not exist. (this will happen on first time running as 'htcEnabled' will be 'undefined'
    else {
      // init key
      htc = bot.store('htc', {});
    
      // store default value
      htc.enabled = false; // setting initially to default
    }

    // This function is called by the event defined below - flint.on(personExits)
    // While this could be part of the event itself, is separated from the event so that removing it when htc is
    // disabled is easier. 
    //
    // The Flint event is expecting a function that has a bot, person, and id parameter. 
    function checkin(eventBot, person, id) { 
 
      // Here we are using the recall() function as the event is defined at the flint level. This means that
      // flint will trigger this even for every person that exists a room it is in. This if statement verifies if     
      // htc is enabled for the bot object returned by the event trigger. 
      //
      // if room bot has htcEnabled...
      if(eventBot && eventBot.active && htc.enabled) { 
        // wait 5 seconds, add person back, and let them know they can never leave!
        setTimeout(() => {
          var email = person.emails[0];
          var name = person.displayName.split(' ')[0]; // reference first name

          // add person back to room...
          eventBot.add(email);

          // let person know  where they ended up... 
          eventBot.say('<@personEmail:%s|%s>, you can **check out any time you like**, but you can **never** leave!', email, name);
        }, 5000); // 5000 ms = 5 seconds
      } 
    }
    
    // if htc mode active (turn off)
    if(_.toLower(trigger.args[1]) === 'close') {
      if(htc.enabled) {
        htc.enabled = false; //only need to referece the variable here as it is linked to the bots object store

        // remove event (removeListener is an inherited function from EventEmitter)
        flint.removeListener('personExits', checkin);
      }
      
      bot.say('**Hotel California** mode deactivated!');
    }
    
    // else htc mode not active (turn on)
    else if(_.toLower(trigger.args[1]) === 'open') {
      if(!htc.enabled) {
        htc.enabled = true; //only need to referece the variable here as it is linked to the bots object store

        // create event
        bot.on('personExits', checkin);
      }

      bot.say('**Hotel California** mode activated!');       
    }

    else {
      bot.say('You see a shimmering light, but it is growing dim...');
    }
  });
};
```