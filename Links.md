## Functionality

Can deal with:  
* Regular links  
[https://www.youtube.com]()  
* No scheme (auto _https://_)  
[vk.com]()  
* Hieroglyphs in query  
[https://www.youtube.com/c/モエソデmoesode/videos]()  
* Cyrillic in domain  
[https://стопкоронавирус.рф]()  
[https://www.лекарство.net]()  
* IPv4  
[1.2.3.4]()  
* Invalid IPv4  
1.2.3.256  
* Complex links  
[http://example.com:8080/test?param=value&p=1#anchor]()
* But not containing login data  
<span>http://</span><span>username:password</span>@example.com:8080/test?param=value&p=1#anchor

## Configuration

`enable-links: <false/true>`  
`enable-ip-links: <false/true>`  
`format-links: <format>`, with default `'&n%s'`: `&n` is for `§n` (underlining code), and `%s` is for url from the message  
`tooltip-links: <format>`, with default `''` (no tooltip)

## Permissions

`clickablelinks.use.links`  
`clickablelinks.use.iplinks`  