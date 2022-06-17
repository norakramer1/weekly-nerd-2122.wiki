In one of the weekly nerds the existence of CSS layers was presented to us. I had never heard of this and found it a very interesting but complex concept. Bram.us gave a talk about the future of CSS and explained to us what CSS layers are and how you can use them. He started with an introduction on CSS cascade, which is the algorithm CSS uses to declare competing declarations of an element to see which one has a higher value and thus wins. There are a couple of criteria that CSS looks at: Origin and Importance, Context, Style Attribute, Specificity, Order of Appearance. These are things that CSS already does and that you are probably familiar with. So in this article I want to focus on Layers only.

## What are cascade Layers?
With the `@layer` rule in CSS you can divide your CSS up in multiple layers. This is not the same as layering in CSS using `z-index` for example. 

## Using Cascade layers
You can start by using `@layer` and assigning it a name and giving it values like you would with `@keyframes` or `@media`. 

```
@layer reset {
  body {
    margin: 0;
  }
}

```

But you can also define and `@layer` statement without assigning it anything by using `@layer reset;` Cascade layers are sorted by which one appears first, so if you have a layer called `theme` which you declare first and a layer called `base` which is declared second, `theme` is first and then `base`. If you wan to come back and add styles to `theme` later in your code, it appends that CSS to `theme` so it will be higher than `base`. You do not have to name a layer you can use it by just saying `@layer` but this does mean you can't appens styles to it, declaring it more than once makes more unnamed layers.


## Unlayered styles
Styles that do not have layers will be collected in it's own layer and will be positioned last in the Layer Order, below all other layers. This way unlayered styles will always override layered styles.

## Nesting layers
Let's say you have a `theme` layer and a `base` layer again, and `base` also had a layer, you can use them like this


```

@layer theme {
  body {
margin: 0;
}

@layer base {
  @layer innerbase { 
    body { 
margin: 0; 
}
  }

```

## Layers and @media
When `@layer` is used in a media query and it does not currently equate to `true`, the layer will not be used in the Layer Order. When that changes and the media query equates to true `@layer` will be re-evaluated.

Support for @layer has experimental support in most browsers.


## Sources:

- B., & B. (2021, 15 september). The Future of CSS: Cascade Layers (CSS @layer). Bram.Us. Geraadpleegd op 17 juni 2022, van https://www.bram.us/2021/09/15/the-future-of-css-cascade-layers-css-at-layer/

- CSS Tricks. (z.d.). css cascade layers - Google Zoeken. Geraadpleegd op 17 juni 2022, van https://www.google.com/search?q=css+cascade+layers&oq=css+cascade+layers&aqs=chrome..69i57j0i512j0i20i263i512j0i22i30l2j69i65j69i60l2.3173j0j7&sourceid=chrome&ie=UTF-8

- Smashing Magazine. (2022, 24 januari). Getting Started With CSS Cascade Layers. Geraadpleegd op 17 juni 2022, van https://www.smashingmagazine.com/2022/01/introduction-css-cascade-layers/
