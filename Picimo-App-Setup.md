# Picimo App Setup

First, you need to create a Picimo.App instance.

_Example:_

```javascript

var app = new Picimo.App({ alpha: true });  // create a transparent picimo canvas

```

## Picimo.App Interface Definition

```
[Constructor (optional HTMLCanvasElement? canvas = null,
              optional PicimoAppOptions? options = null)]
interface Picimo.App {
    readonly attribute Picimo.sg.Scene scene;
};

dictionary PicimoAppOptions {
    boolean                    alpha?         = false;
    boolean                    antialias?     = false;
    boolean                    stats?         = false;
    HTMLCanvasElement          canvas?        = null;
    HTMLElement                appendTo?      = null;
    string|Picimo.utils.Color  bgColor?       = "#000000";
    string                     assetBaseUrl?  = null;
};
```