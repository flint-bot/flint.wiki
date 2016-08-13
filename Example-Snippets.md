## Example Snippets

These are not complete working examples, but rather parts that would of a larger application. This extends on the basic examples found in the README.md

#### Markdown

```js
bot.say('markdown', '**Hello**, please check out my webpage [here.](http://google.com)');
```

```js
// set markdown to be the default message format... 
flint.messageFormat = 'markdown';

flint.hears('hello', function(bot, trigger) {
  bot.say('**Hello**, please check out my webpage [here.](http://google.com)');
});
```

#### Using Mention Event

```js
flint.on('mentioned', function(bot, trigger) {
  bot.say('markdown', '***Automated message:*** I am currently out of the office... For immediate assistance, please try [here](http://google.com).');
});
```
