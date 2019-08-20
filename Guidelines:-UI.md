# Otto General Design Ruleset 

(version 0.4, 07-03-2019)

Hi! 
Albert here.

Let me explain you how I design all the screens for Otto, and what I’ve set as rules for this project. 
If you feel like changing things up, that’s fine. This is an open source project after all. But it's probably a good idea to run it by the Otto Discord, as it will be best to have a uniform UI for the Otto (IMO).

Right, here we go.

## Size.

You'll be working with 320*240 as screen dimension. That's our resolution.

## Quirck.

There are no rules to the amount of quirck in the Otto, really. However, in my (Albert's) opinion it’s good to keep the quirck down to a minimum where it’s at a level where it’s clear to understand what you’re trying to say with given metaphor/abstraction, while still giving enough information and reference to visually understand what’s going on. I also think it’s important to realise that that’s the main goal for the graphics: to understand what you are changing, by simply looking at the visual.

## Font

We picked a font! Yay! We're using Roboto for the Otto now. 
For 'normal' text, we use a 22 point Roboto, Medium weight. 
For 'digits' text, we use a 42 point Roboto, Medium weight.

For the 'normal' text, so far I've only used lowercase characters (even for the first letter. no capitals at all).

## Shapes

Shapes! There’s loads of them in the Otto. What is generally done with the shapes is that when they intersect with another one, you try to give them some space. It’s a bit like giving the other intersecting shape another black outline, so that the other line has a bit more air to breathe.

Shapes are rarely ever just filled with a colour. When they are, they are exceptions. Don't feel forced to make everything without a fill though, if it makes sense to use a fill, use it. Shapes that have to have a fill as a colour, as ought to be filled with lines instead. See the Lines explanation for more details.

### Rounded Corners

Having rounded corners makes everything look a bit more smooth. There’s not a specific amount that is used, it depends what looks good on the object you’re making. Just try and make sure that nothing looks too ‘sharp’, but everything stays clean and polished/smooth.

## Lines

Every line used in Otto is a 6.0 (pt) thickness line. Why is this? Simple. A 2.0 line was simply too thin, we feared that this would be too ‘fragile’ on any display used for the Otto in the future. Make sure everything keeps having a clean look, not a cluttered mess.

One other thing worth mentioning is that all lines in Otto have rounded endcaps. 

## Dotted Lines / Grids

According to Tobias, dotted lines are hard to code. So, unless you’re some kind of code wizard, try to avoid these or try to flatten them so that they’re individual objects. 

## Use of Colour

With Otto we’re trying to use a default set of colours, to give the style a really continuous feel. Currently these colours are:

**Main colours**
* Blue
* Green
* Yellow
* Red

## Background

I wasn’t sure if I had to really list this, but still, here we go: 
The background is always black. No exceptions.

## Canvas

I use this plugin to export from Adobe Illustrator to HTML Canvas.
[Pre-compiled plugins](https://blog.mikeswanson.com/ai2canvas) are the easiest to use. If you want to compile it yourself, [click here.](https://github.com/mikeswanson/Ai2Canvas).

## Encoders / parameters

It's good to know that ALL the UI will have 4 parameters. This has to reflect somehow in your design, as you have to be able to visually control 4 things, as you have 4 encoders at your disposal. Please think of this when you design UI. We're really trying to not overcomplicate things for the user here. :)

## Animation

I'm not sure how the animating part will work yet, this is something that Tobias is working on.
I will update this page when we have a (working) concept for that.

Meanwhile, when you're designing, you can already think of how you'd like things to go about.
It really helps if you use your imagination, and think of where you want this UI to go, and what sort of things it can and should do. Here's an example:

![](http://pvt.albertsm.it/ui/Otto2-11.png)

So the main screen would be on the left, but if you turn all the encoders, it will go all weird like the image on the right. 

## Adaptation

I do want to mention that it may happen that a dev will base things on your concept/idea/design, possibly taking it further, or adapting your design. Please take into consideration that this is for the better of the project. It greatly improves the workflow, and decreases time spent on discussing ideas and explaining your views and ideas of another design.

In extent, I want to mention that this is also something that is usual for people who do the coding part for this project: They will upload their code, and Tobias (or another dev) will review it, use the bits that are good, and comment/adapt the bits that could be changed or need some work.

***

If you have any questions at all, feel free to hop by in the Otto Discord channel. I'll be there.

***

## Examples.

Here's some examples, so you can kind of catch the drift.
![](http://pvt.albertsm.it/ui/Otto2-02.jpg)
> Above you see the _Sacred Geometry_. It's a yet to be produced synthesizer.
> You get to move around the points, which make the lines go to weird constructions.

![](http://pvt.albertsm.it/ui/Otto2-03.jpg)
> Above you see the _Hurricane_. Also a yet to be produced synthesizer.
> You get to move different 'circles' up and down, while they keep revolving around their axes.

![](http://pvt.albertsm.it/ui/Otto2-05.jpg)
> Above you see the _Bainrows_. A yet to be created Effect.
> You get to move different lines, so they go all squiggly.

![](http://pvt.albertsm.it/ui/Otto2-06.jpg)
> Above you see the _Cleopatra_ (I just made that up). Not sure, this could be some kind of EQ.
> It basically is 3 pyramids/triangles stacked, and you can size them up individually.

![](http://pvt.albertsm.it/ui/Otto2-07.jpg)
> Above you see a sequencer. It's not made yet, but it will be a step sequencer. I think. 
> You get to adjust the amount of lines (steps), and probably some other controls. Haven't decided on that yet.
> Sequencer are very welcome additions.

![](http://pvt.albertsm.it/ui/Otto2-09.jpg)
> Above you see the _(not sure)_ (actually not sure of the name). It's Thibault's RingMod.
> It's a sun going down into a lake, and you can move up and down the sun, and you control the ripples of the water. Then you can also (re)size the entire thing.

![](http://pvt.albertsm.it/ui/Otto2-10.jpg)
> Above you see the _Black Hole_ (I just made that up). It's a reverb.
> You get to size the rings, size the whole UI, add more lines, and change the distance between the portals.


***

## Hexcodes, as promised. Also, you made it to the end. Well done.

**Main colours**
* Blue - #189CD9
* Green - #94C11F
* Yellow - #FBB80B
* Red - #E5352B