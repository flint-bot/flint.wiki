This example demostrates integrating with a external API. The format of this file is intended to be used with a [plugin loader](https://github.com/nmarus/flint/wiki/Example:-Plugin-Loader), but can be easily adapted to the basic examples in the [README.md](https://github.com/nmarus/flint/blob/master/README.md).

You can demo this code by adding the bot 'code@sparkbot.io' to a room. Note that since this is using a bot account, that when interacting in a 1:1 room, you can simply use the command. i.e. `readme name/repo`

```javascript
var GitHubApi = require("github");
var request = require('request');
var util = require('util');
var path = require('path');
var _ = require('lodash');

var github = new GitHubApi();

module.exports = function(flint) {
  flint.messageFormat = 'markdown';

  flint.hears('gist', function(bot, trigger) {
    var gist = path.basename(trigger.args[1]);
    github.gists.get({id: gist}, function(err, res) {
      if(!err)  {
        var files = res.files;
        var sources = _.keys(files);
        _.forEach(sources, source => {
          var code = util.format('```\n%s\n```\n', new Buffer(files[source].content)).toString();
          bot.say(code);
        });
      } else {
        bot.say('Sorry, that is an invalid Gist ID');
      }
    });
  }, '**gist <gist id>** - Gets github gist by id or url');

  flint.hears('fetch', function(bot, trigger) {
    var url = trigger.args[1];

    request.get(url, function(err, res, body) {
      if(!err) {
        var fetched = util.format('```\n%s\n```\n', body);
        bot.say(fetched);
      }
    });
  }, '**fetch <url>** - Render URL that references raw code');

  flint.hears('readme', function(bot, trigger) {
    var user = trigger.args[1].split('/')[0];
    var repo = trigger.args[1].split('/')[1];
    github.repos.getReadme({user: user, repo: repo}, function(err, res) {
      if(!err)  {
        var readme = new Buffer(res.content, 'base64').toString();
        bot.say(readme);
      } else {
        bot.say('Sorry, that is an invalid Git Repository');
      }
    });
  }, '**readme <name/repo>** - Get README from a github repo');

  flint.hears(/(help|\?|\/\?)/i, function(bot, trigger) {
    bot.say(flint.showHelp('Code Bot Usage:', 'For feedback please send email to: nmarus@presidio.com'));
  });
};
```