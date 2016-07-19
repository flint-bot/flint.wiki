## Examples

#### Markdown

```js
bot.say({markdown: '**Hello**, please check out my webpage [here.](http://google.com)'});
```

#### Using Mention Event

```js
flint.on('mentioned', function(bot, trigger) {
  bot.say({markdown: '***Automated message:*** I am currently out of the office... For immediate assistance, please try [here](http://google.com).'});
});
```