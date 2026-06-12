# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: HTML Structure

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**Your Answer:**
The `<head>` is for all the behind-the-scenes stuff like page titles, character sets, and linking your CSS files, so it doesn't actually show up on the page itself. The `<body>` is where all your actual content lives, like headings, paragraphs, and images. Basically, if you can see it on the screen it goes in the body.

## Question 2: Semantic HTML

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Your Answer:**
Using semantic tags makes your code way cleaner and tells screen readers and search engines exactly what each part of the page actually is. If you just use a bunch of `<div>` tags everywhere, it's super confusing for accessibility and makes debugging a total headache. It's just way better for SEO and structure.

## Question 3: CSS Selectors

Given the following HTML:

```html
<ul>
  <li class="vegetable">Carrots</li>
  <li class="vegetable">Broccoli</li>
  <li class="fruit" id="favorite">Mango</li>
</ul>
```

Write THREE different CSS rules:

1. One that makes ALL list items have a `yellow` background
2. One that makes only the vegetables have `green` text color
3. One that makes only the Mango `bold`

**Your Answer:**

```css
/\* 1\. all list items yellow background \*/ li {
  background-color: yellow;
}

/\* 2\. vegetables green text \*/ .vegetable {
  color: green;
}

/\* 3\. mango bold text \*/ \#favorite {
  font-weight: bold;
}
```

## Question 4: The Box Model

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

**Your Answer:**
The content is the actual text or image inside the element, and padding adds space right around that content inside the element's box. The border goes around the padding like a frame, and the margin is the extra space outside the border to push other elements away. It's layers of spacing to control how everything sits on the page.

## Question 5: Box-Sizing

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

**Your Answer:**
By default, adding padding and borders makes an element wider than the width you actually set, which completely messes up layouts. `box-sizing: border-box` fixes this by forcing the padding and border to be included inside the width you specified. Putting it in a CSS reset saves you from doing annoying math every time you want to style a box.

## Question 6: Display Property

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

**Your Answer:**
`block` elements take up the whole width of the page and start on a new line, while `inline` elements only take up as much space as their content and sit next to each other, but you can't change their width or height. `inline-block` is the best of both because it lets elements sit side-by-side but still lets you style their height, width, and margins. You'd use `inline-block` for something like a row of navigation buttons or a grid of product cards.
