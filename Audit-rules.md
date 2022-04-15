# Design/UX audits

***The following audits are subject to change and are in continuous improvement but the most stable ones are listed below***

## Avoidable Bot Traffic

### Add a robots.txt file to every subdomain so you can specify sitemap locations and set web crawler rules.

`Note:` ***The content that should be crawled by bots depends on the use-case; however, missing, badly configured or too general `robots.txt`files are not recommended.***
   
**Bad**

```
user-agent: *
allow: /*
```

**Good**

```
User-agent: AnnoyingBot
Disallow: /

User-Agent: *
Disallow: /*.json
Disallow: /login
Allow: /
Allow: /sitemap.xml

sitemap: https://example.com/sitemap.xml
```



#### Description

About 37% of current internet traffic and bandwidth is due to bots or web crawlers [Reference](https://www.imperva.com/blog/bad-bot-report-2020-bad-bots-strike-back/). Proper handling of `robot.txt file` and/or `<meta name="robots">` allow to set web crawler rules and thus save precious resources.

## Avoid Inline Assets

### HTML inlining of CSS and JS assets should be limited to a few use cases and never exceed `2kb` in size

**Bad**

`index.html`

```html
<html>
  <head>
    <script>
    document.write('Hi, I a long inline script which exceeds 2kb in size');
    </script>
  </head>
</html>
```

**Good**

`index.html`

```html
<html>
  <head>
    <script src="main.js"></script>
  </head>
</html>
```

`main.js`

```js
document.write('Hi, I'm no longer an inline script');
```

#### Description

We don't recommended inlining static JS and CSS resources greater than 2kb since they can’t be cached on browser memory. However, it is a common practice to inline those render-blocking assets (i.e Critical Path Rendering Optimization), but we believe that if the resource exceeds the `2kb` threshold the performance benefits are not significant (assumption based on the first TCP roundtrip which is set at 14kb).
Finally, we are aware that some frameworks defaults to inline those assets at compilation time but this should be configurable.
