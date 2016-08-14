This example demonstrates how to use several features of the Flint Framework. This example specifically is focusing on the bot.store() and bot.recall() methods, but also shows how to attach events to the bot class instead of the flint class. The format of this file is intended to be used with a [plugin loader](https://github.com/nmarus/flint/wiki/Example:-Plugin-Loader), but can be easily adapted to the basic examples  in the [README.md](https://github.com/nmarus/flint/blob/master/README.md).

You can demo this code by adding the bot 'hotelcalifornia@sparkbot.io' to a room. Note that since this is using a bot account, you will not want to use this in a 1:1 room as it will never trigger. 

```javascript
var _ = require('lodash');

module.exports = function(flint) {
  // set default messages to use markdown globally for this flint instance...
  flint.messageFormat = 'markdown';

  flint.hears(/.*/, function(bot, trigger) {
    // retrieve value of key 'htc'. When this is ran initially, this will return 'undefined'.
    var htc = bot.recall('htc');

    // if bot has htc key in it's store...
    if(htc) {
      // get value of key, and link the var 'htc' to the bots object store
      htc = bot.recall('htc');
    }

    // else, htc key does not exist...
    else {
      // init key
      htc = bot.store('htc', {});

      // store default value
      htc.enabled = false;
    }

    // The Flint event is expecting a function that has a bot, person, and id parameter.
    function checkin(eventBot, person, id) {

      // if room bot has htc.enabled...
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
        htc.enabled = false;

        // remove event (removeListener is an inherited function from EventEmitter)
        bot.removeListener('personExits', checkin);
      }
      bot.say('**Hotel California** mode deactivated!');
    }

    // else htc mode not active (turn on)
    else if(_.toLower(trigger.args[1]) === 'open') {
      if(!htc.enabled) {
        htc.enabled = true;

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