# Picimo App Setup

First, you need to create a *Picimo.App* instance.

_Example:_

```javascript

var app = new Picimo.App({ alpha: true });  // create a transparent webgl canvas and
                                            // append it to document.body

```

The picimo canvas size will follow the size of the parent dom element. In this example the size of the picimo canvas _is always the same as the size of the document body_.

Picimo will always append the classname 'picimo' the the canvas dom element.


_Complete Fullscreen Example:_

```html
<!DOCTYPE html>
<html>
  <head>
    <title>picture in motion</title>
    <style>
      * {
          padding: 0;
          margin: 0;
      }
      html, body {
          height: 100%;
      }
      body {
          background-color: #000;
      }
      .picimo {
          position: fixed;
          top: 0;
          left: 0;
      }
    </style>
  </head>
<body>
  <script src="picimo.js"></script>
  <script>
      window.app = new Picimo({ alpha: true });
  </script>
</body>
</html>
```
## Picimo.App Interface Definition

```
[Constructor (optional HTMLCanvasElement? canvas = null,
              optional PicimoAppOptions? options = null)]
interface Picimo.App {

    readonly attribute HTMLCanvasElement             canvas;
    readonly attribute Picimo.sg.Scene               scene;

    readonly attribute Picimo.sprites.SpriteFactory  sprites;
    readonly attribute Picimo.webgl.TextureManager   texture;
    readonly attribute Picimo.webgl.ShaderManager    shader;

    Promise<Picimo.core.TextureAtlas>  loadTextureAtlas (string url);
    Promise<Picimo.core.Texture>       loadTexture      (string url);

};

dictionary PicimoAppOptions {
    boolean?                    alpha         = false;
    boolean?                    antialias     = false;
    boolean?                    stats         = false;
    HTMLCanvasElement?          canvas        = null;
    HTMLElement?                appendTo      = null;
    string|Picimo.utils.Color?  bgColor       = "#000000";
    string?                     assetBaseUrl  = null;
};
```