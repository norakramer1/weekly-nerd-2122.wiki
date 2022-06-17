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

But you can also define and `@layer statement without assigning it anything by using `@layer reset;` Cascade layers are sorted by which one appears first, so if you have a layer called `theme` which you declare first and a layer called `base` which is declared second, `theme` is first and then `base`. If you wan to come back and add styles to `theme` later in your code, it appends that CSS to `theme` so it will be higher than `base`.
