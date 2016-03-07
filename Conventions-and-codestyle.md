- Every document in the db should have a `createdAt` field 

- Use details in the commit message if needed, don't overuse the commit message itself 
  if on terminal you can run    
  ```bash
  $ git commit -m "message" -m "details"
  ```

- At **Least** one line should be preserved between different code blocks ( methods, functions, conditionals, .. )    

##### Do :
```js
Template.questionDetailed.onRendered(function() {
  $('.date.meta').popup({ inline: true });

  $('pre code').each(function(i, block) {
    hljs.highlightBlock(block);
  });

});

Template.questionDetailed.helpers({
  detailedDate() {
    return moment(this.createdAt, 'ddd, MMM DD YYYY HH:mm:ss ZZ').format('LLL');
  },

});

```
##### Do **NOT**:
```js
Template.questionDetailed.onRendered(function() {
  $('.date.meta').popup({ inline: true });
  $('pre code').each(function(i, block) {
    hljs.highlightBlock(block);
  });
});
Template.questionDetailed.helpers({
  detailedDate() {
    return moment(this.createdAt, 'ddd, MMM DD YYYY HH:mm:ss ZZ').format('LLL');
  },
});
```

- Add comments for the main blocks in HTML, you don't need to comment everything but main blocks are necessary

- Indent HTML inside spacebars blocks ( except `{{#markdown}}{{/markdown}}` )

- Use the following names for common callback arguments `event`, `template`, `err`

- Strings used as keys in db should be in **camelCase**, even for abbreviations so :    
  **use** `userId` **instead of** `userID`

- Always use semi-colons

- Javascript string literals are wrapped into '**single quotes**'

- **2 space indentation** is used for JS, HTML and SCSS

- Use [meteor style-guide recommendation](https://github.com/meteor/meteor/wiki/Meteor-Style-Guide#braces-are-optional-around-single-statement-blocks) for block braces