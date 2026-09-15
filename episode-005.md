# Drawing a 9×9 Grid — Part 1

In the previous episode, I placed a Canvas on the page and implemented pasting a Sudoku image onto it.

After using it for a while, I noticed that something was missing. At the moment, I can paste as many images as I want onto the Canvas. If I want to paste a new image, I first have to clear the old one.

And if I am already working on a puzzle, okoze should probably ask for confirmation before clearing it.

So I will add this to the feature list.

🟧 **1Cx Create a New Game**

I haven't decided exactly how this should work yet. I won't implement it for now. I just want it on the feature list so I don't forget about it.

## Separating okoze from the Canvas

In the previous episode, I created three files:

* `index.html`
* `style.css`
* `main.js`

Of these, `main.js` is okoze itself. The other two are just a sample HTML page for embedding okoze in a web page.

I don't want okoze to depend on a particular HTML page. I want it to be something that works with a Canvas.

An HTML page may contain multiple Canvases. So I need a way to tell okoze which Canvas to use.

I'll give the Canvas an `id` of `okoze`.

```html
<canvas id="okoze" width="400" height="300"></canvas>
```

```javascript
const canvas = document.getElementById("okoze");
```

Now the Canvas on the HTML side and okoze itself are separated.

I add a test and make sure it works.

> 🟧 1B1 Canvas Position and Size
>
> 🟢 okoze runs only on canvases with `id="okoze"`

There are also some unfinished tests for 1B1, but those are demo-page features rather than okoze itself, so I'll move them to the project's [`docs/todo.md`](https://github.com/kibi2/okoze/blob/main/docs/todo.md).

> 🔴 Display the Canvas at the maximum available window size (demo feature)
>
> 🔴 Resize the Canvas when the window size changes (demo feature)

## 🟧 1B3 Draw and Position a 9×9 Grid

This is the feature I will implement in this episode.

It can be divided into two parts:

* Draw a 9×9 grid.
* Move and position the grid so that it matches the Sudoku image.

Before doing that, I want to get a rough idea of what Canvas can actually do.

I searched for `"Canvas JavaScript tutorial"` and looked through the following documentation:

**[Canvas Tutorial](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial)**

It looks like Canvas can do quite a lot. That's reassuring.

## Draw a centered square over the image

> 🔴 Draw a centered square over the image (side length = 80% of the image's shorter side)

This is the first test I need to pass.

Before drawing the 9×9 grid, I'll start by drawing just its outer rectangle.

Next, I need to decide how to represent a rectangle.

I will use object-oriented programming for okoze, so I'll create a class to represent a rectangle.

## Designing the Rectangle Class

This section gets into some fairly detailed design considerations. Feel free to skip ahead if you're not interested.

Let's call the class `Box2d`.

How should it represent a rectangle? Here are three possibilities:

* **Option 1:** Store the origin, width, and height.
* **Option 2:** Store the origin and the coordinates of the opposite corner.
* **Option 3:** Store the minimum and maximum X coordinates and the minimum and maximum Y coordinates.

If all coordinates are integers, there isn't much difference between these approaches.

But once coordinates become floating-point values, things get more interesting.

Computer arithmetic with real numbers can introduce precision problems. One example is the familiar floating-point issue where `1 / 3 * 3` does not necessarily produce exactly `1`.

One particular problem, called *catastrophic cancellation*, occurs when subtracting two nearly equal floating-point numbers and losing a significant number of digits. If you're interested, search for "catastrophic cancellation" or "floating-point error."

I won't go into the details here, but the choice of representation can affect what happens when a shape is moved.

With Option 2, the width and height are calculated from the two corner points, so they can change slightly as the shape is moved.

With Option 1, the coordinates of the opposite corner have to be calculated from the origin, width, and height. In some situations, points that originally had exactly the same coordinates can end up with slightly different coordinates.

There are limits to how faithfully we can reproduce a mathematical model on a computer.

For now, I'll live with tiny changes in width and height. On the other hand, having points that were supposed to coincide drift apart is a little more troublesome, so I'll go with Option 2.

Another way to reduce these problems is to avoid modifying the coordinates themselves when moving a shape and instead use a coordinate transformation matrix.

If maintaining coincident points is important, another approach is to share the same point objects rather than storing separate point coordinates. I won't go that far this time.

Options 2 and 3 contain essentially the same information. I chose Option 2 simply because I wanted the implementation to remember the positions of the two points directly.

I also need a class for coordinates.

I'll call it `Vec2d`, short for "2D vector." A coordinate can be interpreted as a position vector, so a vector seems like a natural representation. It stores an X coordinate and a Y coordinate.

I also need to decide on the coordinate system.

For this kind of puzzle, the origin is at the top-left, with the X axis pointing right and the Y axis pointing down.

This is the same convention used by spreadsheets, and it is also the coordinate system used by Canvas, so I can use it as-is.

## Creating `class Vec2d`

```js
export class Vec2d {
    constructor(vx, vy) {
        this.vx = vx
        this.vy = vy
    }
    getX() {
        return this.vx
    }
    getY() {
        return this.vy
    }
}
```

I had AI generate the initial version.

The AI suggested `Vec2d.x` and `Vec2d.y`, but I changed them to `vx` and `vy`.

Explaining why would take a while, so I'll cover that separately in another column.

It would be convenient to make the X and Y coordinates public, but for now I'll keep them private and provide `getX()` and `getY()` accessors.

My general policy for now is to keep members private and provide accessors. If that turns out to be inconvenient, I'll reconsider it later.

## Creating `class Box2d`

```js
import { Vec2d } from "./vec2d.js";

export class Box2d {
    constructor(point1, point2) {
        let minX = Math.min(point1.getX(), point2.getX())
        let maxX = Math.max(point1.getX(), point2.getX())
        let minY = Math.min(point1.getY(), point2.getY())
        let maxY = Math.max(point1.getY(), point2.getY())

        this.min = new Vec2d(minX, minY)
        this.max = new Vec2d(maxX, maxY)
    }

    getMin() {
        return this.min
    }

    getMax() {
        return this.max
    }
}
```

A `Box2d` is constructed from two opposite corners. The order of the two points doesn't matter.

Internally, I store those two points as `min` and `max`, with the smaller coordinate values in `min` and the larger ones in `max`.

A rectangle has four corners, but I don't want the choice of which corners to remember to have any special meaning, so I use a fixed representation.

`getMin()` and `getMax()` return the internal `Vec2d` objects directly. I haven't settled on the final design here yet.

## Creating a Drawing Class

The actual drawing is done on the Canvas, but I'll put a drawing class called `Graph2d` in between.

This should give me a convenient place to handle things like zooming, panning, and other camera operations later.

```js
export class Graph2d {
    constructor(ctx) {
        this.ctx = ctx
    }

    draw(box) {
        let min = box.getMin()

        this.ctx.strokeRect(
            min.getX(),
            min.getY(),
            box.getWidth(),
            box.getHeight()
        )
    }
}
```

`Graph2d` is inspired by Java's `Graphics2D`.

For now, `draw()` only accepts `Box2d`. If I add more classes later, I'll handle them according to their type.

I also need to add the corresponding methods to `Box2d`.

```js
export class Box2d {
    getWidth() {
        return this.max.getX() - this.min.getX()
    }

    getHeight() {
        return this.max.getY() - this.min.getY()
    }

    draw(graph) {
        graph.draw(this)
    }
}
```

## Completing `main.js`

Now I'll add the code to create a `Box2d` and draw it in `main.js`.

```js
import { Vec2d } from "./vec2d.js";
import { Box2d } from "./box2d.js";
import { Graph2d } from "./graph2d.js";

const canvas = document.getElementById("okoze");
const ctx = canvas.getContext("2d");
const graph2d = new Graph2d(ctx);

const boxSize = Math.min(canvas.width, canvas.height) * 0.8;

const box = new Box2d(
    new Vec2d(
        (canvas.width - boxSize) / 2,
        (canvas.height - boxSize) / 2
    ),
    new Vec2d(
        (canvas.width + boxSize) / 2,
        (canvas.height + boxSize) / 2
    )
);

box.draw(graph2d);
```

## Test

When I ran it, I got an error.

```text
main.js:1 Uncaught SyntaxError: Cannot use import statement outside a module
```

I asked AI about it, and it suggested adding `type="module"` to the script tag in `index.html`.

```html
<script type="module" src="./main.js"></script>
```

That fixed the import error.

However, the image was being drawn on top of the rectangle.

So I changed the drawing order so that the image is drawn first and the rectangle is drawn afterward.

```js
ctx.drawImage(image, xPos, yPos, width, height);
box.draw(graph2d);
```

The test passes.

Implementation complete.

🟢 Draw a centered square over the image (side length = 80% of the image's shorter side)

## Links

[Source code](https://github.com/kibi2/okoze/tree/episode-005), [Live demo](https://kibi2.github.io/okoze/episode-005/)

## Next Episode

I ran out of time before implementing the second half of the feature: moving the rectangle.

In the next episode, I'll implement the code to move the rectangle so that it aligns with the Sudoku grid in the image.


