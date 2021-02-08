Logging is currently done using [winston.js](https://github.com/winstonjs/winston).

## Usage
`const logger = require('../logs/logger.js');` -- put along with your other imports

```
let serverName = message.channel.guild.name;
let channelName = message.channel.name;
```
put these somewhere near the top of your module, where your logger can access them

## General format of a log:
`logger.info('[{server name}] [{channel name}] [{command}] {logging message}');`

## Example:
```logger.info(`[${serverName}] [${channelName}] [modpoke] SQL query: ${sql}`);```

You can use logger.info, logger.warn, or logger.error for your log messages. These should suffice for most use cases.