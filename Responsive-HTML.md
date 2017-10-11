## Viewport Tag
`<meta name="viewport" content="width=device-width">`

## Media Queries
```
@media screen and (max-width: 768px) {
  // CSS styling here for screens with max width 768px = tablets
}
```
```
@media screen and (max-width: 480px) {
  // CSS styling here for screens with max width 480px = mobiles
}
```

## media queries with LESS
``` css
@desktop:   ~"only screen and (min-width: 960px) and (max-width: 1199px)";
@tablet:    ~"only screen and (min-width: 720px) and (max-width: 959px)";

@media @desktop {
  footer {
    width: 940px;
  }
}

@media @tablet {
  footer {
    width: 768px;
  }
}
```