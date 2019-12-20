### 1) Upload the BotFire.php file

### 2) Create a new file
bot.php

```php
<?php

include_once('BotFire.php');
use Models\BotFire as bot;

// Replace your robot token
bot::setToken('289116***:AAEmyUfyQJ_2_tiu0JL5jccG7aw8F*****');
bot::autoInput();

$get_text = 'Received text : ' . bot::get('text');

bot::this()->message( $get_text )->send();
```

### 3) set webhook

```
https://api.telegram.org/bot<your_bot_token>/setWebhook?url=https://your-server-url/bot.php
```

### 4) Send a text to the robot to test

<br>

<p align="center">
  <img style="margin:auto;" src="https://imgur.com/download/IAYjC8G">
</p>
