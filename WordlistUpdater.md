> This is an SuperCensor 3.0 function designed for advanced users only.

If you wish to update your WordList automatically from a URL, the WordlistUpdater is right choice for you. That way, for example, you will not need to edit wordlist manually on every single server at your network. Its like an Auto updater but for Wordlist.

Using WordlistUpdater, special file with definitions will be generated and updated on every plugin startup or plugin reload (using /sc reload command)

#### The JSON message format

```json
{
   "checksum":"849f917f4f6faca76698f82f81dfcff9",
   "wordlist":[
      "your",
      "array",
      "with",
      "words"
   ]
}
```

`checksum` is made by joining all values from wordlist together (without spaces)
```
yourarraywithwords
```
and calculating `md5` checksum from that string.

#### Configuration - web server

First, you need to somehow supply the URL with the JSON formatted message. For that, you can use any source you want such as pastebin.com

Using pastebin.com you can register, login and create new paste for SuperCensor to update from. After editing content of the paste, every server using this paste raw URL as a source will be updated.

But the best and recommended way of doing it is using your own webserver. With that, you can use PHP script that you can find on bottom of this page.

#### Configuration - SuperCensor plugin

You can enable WordlistUpdater in two ways.

By editing config.yml file
```yaml
WordlistUpdater:
  Enabled: true
  URL: YOUR URL WITH WORDLIST
  SaveTo: remotewordlist.yml
```

OR by opening SuperCensor.jar file using archive manager (such as 7zip) and editing `wordlistupdater.yml` with the same data as shown above. That way you can pack edited .yml file back to SuperCensor.jar file and redistribute it on, lets say, all of your network's servers. That way, you will not need to edit wordlist manually on every single server at your network.


#### Web server scripts examples
PHP
```php
$wordlist = array("your", "array", "with", "words");

$joinedWordlist = implode("", $wordlist);
$checksum = md5($joinedWordlist);

$json = array("checksum" => $checksum, "wordlist" => $wordlist);

echo json_encode($json);
```