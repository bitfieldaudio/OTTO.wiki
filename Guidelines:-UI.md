# Otto General Design Ruleset 

(version 0.2, 07-08-2018)

Hi! 
Albert here.

Let me explain you how I design all the screens for Otto, and what I’ve set as rules for this project. 
If you feel like changing things up, that’s fine. This is an open source project after all. But it's probably a good idea to run it by the Otto Discord, as it will be best to have a uniform UI for the Otto (IMO).

Right, here we go.

## Size.

You'll be working with 320*240 as screen dimension. That's our resolution.

## Quirck.

If you are familiar with the OP-1, you will probably know that one of the charms the device has, is its quircky visuals and animations. Giving a beat more punch, by displaying a boxer with a glove, who is ready to give a punch. What’s not to like?

Now, there are no rules to the amount of quirck in the Otto, really. However, in my (Albert's) opinion it’s good to keep the quirck down to a minimum where it’s at a level where it’s clear to understand what you’re trying to say with given metaphor/abstraction, while still giving enough information and reference to visually understand what’s going on. I also think it’s important to realise that that’s the main goal for the graphics: to understand what you are changing, by simply looking at the visual.

##

## Font

We picked a font! Yay! We're using Roboto for the Otto now. 
I'll write up more details on this later.

> We **had** created a special font for the Otto, conveniently called ‘Otto’. 
> We'll probably leave this font, and pick/create another at a point in the future.
> Therefor, everything that is written below here used to be relevant in the past, but you can ignore it for now:

> There’s 4 versions:
> * Light
> * Regular
> * Bold
> * Monospace

> Now, obviously the different weights have different uses. 
> Light is used when letters are displayed at a large size, for instance on the metronome screen, or the mixer screen.
> Regular is used anywhere it fits, really. Most of the text looks great in this weight. Personally, I find that if the letters have to be displayed at a really small size, Bold works best. It seems to give the best thickness and level of detail to the letters to make them readable no matter how small you make it.

> Now, last but not least, Monospace. 
> Monospace is used for everything that contains just the numbers. This is to ensure the letters always stay in place. For instance, the timer on the tapedeck is a monospace. To explain it in a quick sense: a number is placed in a sort of rectangle when creating the font. In the monospace, each rectangle has the same dimensions (whereas in a normal font, the 1 would be more narrow than for instance the 4). This way you can keep the numbers tidy, even when they jump from a narrow 11, to a more wide 22, to a higher (and wider) number such as 154.

## Shapes

Shapes! There’s loads of them in the Otto. What is generally done with the shapes is that when they intersect with another one, you try to give them some space. It’s a bit like giving the other intersecting shape another black outline, so that the other line has a bit more air to breathe.

Shapes are rarely ever just filled with a colour. When they are, they are exceptions. Don't feel force to make everything without a fill though, if it makes sense to use a fill, use it. Shapes that have to have a fill as a colour, as ought to be filled with lines instead. See the Lines explanation for more details.

### Rounded Corners

Whilst the OP-1 uses hard corners that arent rounded, we do. It makes everything look a bit more smooth. There’s not a specific amount that is used, it depends what looks good on the object you’re making. Just try and make sure that nothing looks too ‘sharp’, but everything stays clean and polished/smooth.

## Lines

Currently almost every line used in Otto is a 6.0 (pt) thickness line. Why is this? Simple. A 2.0 line was simply too thin, we feared that this would be too ‘fragile’ on any display used for the Otto in the future. Make sure everything keeps having a clean look, not a cluttered mess.

One other thing worth mentioning is that all lines in Otto have rounded endcaps. 

## Dotted Lines / Grids

According to Topisani, dotted lines are hard to code. So, unless you’re some kind of code wizard, try to avoid these or try to flatten them so that they’re individual objects. 

## Use of Colour

With Otto we’re trying to use a default set of colours, to give the style a really continuous feel. Currently these colours are:

**Main colours**
* Blue
* Green
* Yellow
* Red

If you want to use other colours than the ones used in Otto, that’s fine. Do however make sure the colours fit together, as we really value this at Otto. We might ask you to try the default colours though, again, uniformity is the goal here. (very contradictory, i know).

## Background

I wasn’t sure if I had to really list this, but still, here we go: The background is always black. No exceptions.

## Canvas

I use this plugin to export from Adobe Illustrator to HTML Canvas.
[Click here.](https://github.com/mikeswanson/Ai2Canvas)

## Encoders / parameters

It's good to know that ALL the UI will have 4 parameters. This has to reflect somehow in your design, as you have to be able to visually control 4 things, as you have 4 encoders at your disposal. Please think of this when you design UI. We're really trying to not overcomplicate things for the user here. :)

## Animation

I'm not sure how the animating part will work yet, this is something that Tobias is working on.
I will update this page when we have a (working) concept for that.

Meanwhile, when you're designing, you can already think of how you'd like things to go about.
It really helps if you use your imagination, and think of where you want this UI to go, and what sort of things it can and should do. Here's an example:

![](http://pvt.albertsm.it/ui/Otto2-11.png)

So the main screen would be on the left, but if you turn all the encoders, it will go all weird like the image on the right. 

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