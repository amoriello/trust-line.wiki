
## Password Generation and storage
### Password generation
Password are generated on the Trustline-Token with Entropy Library (see [Entropy Wiki section](https://github.com/amoriello/trust-line/wiki/Entropy)) using the full [printable ASCII range](https://en.wikipedia.org/wiki/ASCII) (0x20 up to 0x7E), but these characters:
```
const uint8_t exclude[] = {'|', ' ', '\'', '\"', '`'};
```

(you know, [reasons...](https://twitter.com/qwzybug/status/544568638443757568))


They are encrypted on the token using the passwordKey. Encrypted version is sent back to - and stored by - the app.

### Password storage
No clear password are stored. Only encrypted passwords are stored, and synchronized across devices using iCloud.