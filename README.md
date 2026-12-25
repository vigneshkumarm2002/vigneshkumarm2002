![Vigneshkumar M — Web developer. A rainbow spiral drawn in square steps, inspired by my Drawing Board project.](./canvas.svg)

I like building tools for everyday tasks and small games that start with a single click. Most of my work is in **React** and **Next.js**. When I want to understand how something moves on screen, I reach for plain JavaScript and a canvas.

### Try a project

| Live app | What to try | Code |
| :--- | :--- | :--- |
| [Trippy](https://trippy-travel-planner.netlify.app/) | Plan a weekend away and add activities to your itinerary. | [Source](https://github.com/vigneshkumarm2002/trippy) |
| [CashSync](https://cash-sync.netlify.app/) | Log a purchase, then try the text and date filters. | [Source](https://github.com/vigneshkumarm2002/CashSync) |
| [Weathery](https://vigneshkumarm2002.github.io/weather-dashboard/) | Look up a city and see how the weather changes over the next few hours. | [Source](https://github.com/vigneshkumarm2002/weather-dashboard) |

### Two experiments from 2023

The spiral above is a challenge you can try in [**Drawing Board**](https://vigneshkumarm2002.github.io/Drawing-Board/). Use the arrow keys to move right, down, left, then up. Make each side a little longer. The [drawing code](https://github.com/vigneshkumarm2002/Drawing-Board/blob/main/src/index.js) shifts the hue by 10° with every step.

In [**Arrow Game**](https://vigneshkumarm2002.github.io/ArrowGame/), click a circle to fire an arrow. Turn the speed up and watch where the tip lands. The trick in the [animation loop](https://github.com/vigneshkumarm2002/ArrowGame/blob/main/canvas.js) is stopping exactly at the edge, even when the next frame would overshoot it.

Found a bug or have an idea? Open an issue in the project you tried. A short example of what happened helps me reproduce it.
