Web development
==================

Tips and tricks
---------------

In Order to help web development you need to change the web folder directly to your source/www folder.
To do that, in your IDE, when start debugging, add the optionnal parameter to relocate www folder :

```json
{
   "server" : {
      "www" : " ../../sources/www"
   }
}
```

Web clients available
==================

Actually only one web client works with Yadoms, wrote in HTML/JS. It works well, but is not fully responsive.
[[Default web client]]

So a new one client is currently in development, based on the Angular framework.
[[New web client]]

