---
layout: post_ru
title: "How the Eye Reads a Chart"
categories: [BI analytics]
tags: [BI, DataAnalytics, Career, Analytics, Dashboards, Perception]
---
### Hierarchy of Perceptual Accuracy
People compare values with varying accuracy depending on which visual channel encodes the magnitude. The classic Cleveland and McGill (1984) hierarchy, from best to worst:

1. Position on a common scale.
2. Position on non-aligned scales.
3. Length.
4. Angle and slope.
5. Area.
6. Volume.
7. Color hue.

#### The lower the channel in this list, the larger the error — and the more you have to rely on direct labels.

### Position and Length: Why Bars Start at Zero
In a bar chart, the value is encoded by length. Truncate the axis, and length is no longer proportional to the value: the difference between 51% and 54% against a base of 50 looks like a twofold increase.

![Bar chart](https://raw.githubusercontent.com/mishandri/mishandri.github.io/refs/heads/main/_posts/pics/bi-02-linechart.png)

For scatter plots and lines, the working channel is position, so a non-zero baseline is acceptable as long as it is labeled. For bars and area — zero only.

### Area and Angle Deceive
A circle with a twice-larger radius has four times the area. If point size is set by radius, the eye will read the difference as 4x, while the underlying data may differ by only 2x.

![Pie chart](https://raw.githubusercontent.com/mishandri/mishandri.github.io/refs/heads/main/_posts/pics/bi-02-piechart.png)

In a pie chart, the value is encoded by angle. Angles of 28% and 24% are nearly impossible to tell apart visually — especially without labels and with a shifted starting point.

### Color Is a Weak Quantitative Channel
Hue is poor at conveying magnitude: people cannot order "yellow — orange — red" into a scale without a legend. Color works for categories (up to 7–8 values) and as a supporting accent — but not as the sole carrier of a number.

![Bar chart with labels](https://raw.githubusercontent.com/mishandri/mishandri.github.io/refs/heads/main/_posts/pics/bi-02-barchart_color.png)

If a magnitude matters, add length, position, or a direct label.

### Example: Bubble Chart
Suppose you need to compare the revenue of 20 stores. A dot radius proportional to revenue is a mistake: a store with 2 million in revenue looks four times as large as one with 1 million.

The correct approach: make area proportional to the value — that is, radius proportional to its square root. Even better: sorted bars, where comparison happens by length.

![Scatter plot on a map](https://raw.githubusercontent.com/mishandri/mishandri.github.io/refs/heads/main/_posts/pics/bi-02-scatter.png)

### Limitations and Trade-offs
- The precise hierarchy holds in the lab; on real-world data it is disrupted by labels, gridlines, and overlapping elements.
- A logarithmic scale changes perception: equal distances mean equal ratios, not differences.
- On small screens, area and color are the first to lose legibility.
- Sometimes a weak visual encoding is used deliberately — to emphasize the overall shape, while exact numbers are given in a table.

### What to Choose for a Task
| Task | Channel | Form |
|---|---|---|
| Compare values | position, length | bar, dot |
| Show a trend | position, slope | line |
| Show spread | position | histogram, box plot |
| Show correlation | position on two axes | scatter plot |
| Show composition | length | stacked bar chart |

### Checklist
- Which channel encodes the primary value?
- Does the scale start at zero where length matters (e.g., for bars)?
- Is circle size set by radius instead of area (this distorts perception)?
- Are key values labeled directly?
- Is color used to convey quantities (it works better for categories)?
- Is the scale meaning clear without referring to a legend?

> The more precisely the visual channel (length, area, color, etc.) is chosen, the fewer labels are needed — and the harder it is to accidentally distort the data.

> Choosing the right visualization channel makes a chart clearer: fewer labels are needed, and the risk of misreading decreases.

> When the visual channel matches the data type precisely, the chart becomes self-explanatory: no redundant labels are needed, and it is harder to misinterpret.
