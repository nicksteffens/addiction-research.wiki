# Configuration Options

Inside of [controllers.js](https://github.com/nicksteffens/addiction-research/blob/master/www/js/controllers.js) there is a config factory with configuration data

Here Are options:
---
- geolocation
  * disable _for debugging polling_
  * timeout _polling timeout default is every 10 seconds, in milliseconds_
- api  _urls to database_
  * answers
  * login
  * questions
  * user
- notifications:
  * disable
  * every _how often they are schduled possible choices_
    * 'minute'
    * 'weekly'
    * 'monthly'