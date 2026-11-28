# Control Chart Playground

Paste your numbers and get a control chart that explains itself in plain English.

**Live page:** https://mizsashagunn.github.io/control-chart-playground/

![A control chart with a sudden drop flagged in red, and plain-English findings above it](screenshot.png)

## What it does

- Draws an **individuals chart** and a **moving range chart** (together called an I-MR chart) from any list of numbers.
- Works out the center line and control limits from all your points, or from a **baseline** (the first points, before a change).
- Checks four common rules and says what each one means:
  1. A point outside the control limits
  2. 8 points in a row on one side of the average (a shift)
  3. 6 points in a row all going up or all going down (a trend)
  4. 2 out of 3 points far from the average (an early warning)
- Lets you add an optional target line and unit.
- Downloads the chart as a picture.
- Includes five sample data sets to try: steady, a sudden drop, a slow slide, one odd week, and after a fix.

## How to use it

Open `index.html` in any browser. Paste numbers one per line, or separated by commas or spaces. Lines like `Week 3, 78.5` keep their labels.

You can paste straight from a spreadsheet: two columns (label and number) work, and a header row is skipped. European number formats work too: `78,5` is read as 78.5 and `1.234,5` as 1234.5. The page tells you when it reads a comma that way.

## Design

The style is clean and focused, built to tell the story in the data: gray for context, colour only where you should look (blue for flagged points), a headline that states the takeaway, and labels placed directly on the lines instead of a legend. All text meets WCAG AA contrast in light and dark mode, and the colours avoid red/green so they work for colour-blind readers.

## The math

Limits = average ± 2.66 × the average moving range, which is about 3 standard deviations (standard deviation estimated as the average moving range ÷ 1.128). The moving range chart's upper limit is 3.267 × the average moving range. Rules 1, 2 and 4 come from the Western Electric rules, and rule 3 (the trend) comes from the Nelson rules.

This is a learning tool, not professional statistical advice.

## Privacy

Everything runs in your browser. Your numbers are not saved or sent anywhere. The page has no cookies, analytics or tracking, loads nothing from other websites, and uses your device's built-in font.

The live site is hosted on GitHub Pages. GitHub may log visitors' IP addresses for security. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Credits

Made by Sasha Gunn. Built with [Claude](https://claude.ai).
Released under the [MIT License](LICENSE).
