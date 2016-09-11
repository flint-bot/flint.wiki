This example demonstrates how to use several features of the Flint Framework. The format of this file is intended to be used with a [plugin loader](https://github.com/nmarus/flint/wiki/Example:-Plugin-Loader), but can be easily adapted to the basic examples in the [README.md](https://github.com/nmarus/flint/blob/master/README.md).

You can demo this code by adding the bot 'hotelcalifornia@sparkbot.io' to a room. Note that since this is using a bot account, you will not want to use this in a 1:1 room as it will never trigger. 

```javascript
// requires flint v4.1.x

var util = require('util');
var path = require('path');
var _ = require('lodash');

module.exports = function(flint) {

  // The Flint event is expecting a function that has a bot, person, and id parameter.
  function checkin(eventBot, person, id) {
    // retrieve value of key 'htc'. When this is ran initially, this will return 'undefined'.
    var htc = eventBot.recall('htc');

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

  // set default messages to use markdown globally for this flint instance...
  flint.messageFormat = 'markdown';

  // open the hotel
  flint.hears('open', function(bot, trigger) {
    // retrieve value of key 'htc'. When this is ran initially, this will return 'undefined'.
    var htc = bot.recall('htc');

    // if htc has not been initialized to bot memory...
    if(!htc) {
      // init key
      htc = bot.store('htc', {});

      // store default value
      htc.enabled = false;
    }

    // if not enabled...
    if(!htc.enabled) {
      htc.enabled = true;

      // create event
      bot.on('personExits', checkin);

      // announce Hotel California is open
      bot.say('**Hotel California** mode activated!');
    } else {
      // announce Hotel California is already open
      bot.say('**Hotel California** mode is already activated!');
    }
  });

  // close the hotel
  flint.hears('close', function(bot, trigger) {
    // retrieve value of key 'htc'. When this is ran initially, this will return 'undefined'.
    var htc = bot.recall('htc');

    if(htc && htc.enabled) {
      htc.enabled = false;

      // remove event (removeListener is an inherited function from EventEmitter)
      bot.removeListener('personExits', checkin);

      // announce Hotel California is closed
      bot.say('**Hotel California** mode deactivated!');
    } else {
      // announce Hotel California is already closed
      bot.say('**Hotel California** mode is already deactivated!');
    }

  });

  // default message for unrecognized commands
  flint.hears(/.*/, function(bot, trigger) {
    bot.say('You see a shimmering light, but it is growing dim...');
  }, 20);

};
```