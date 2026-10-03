# 1. HTML e CSS
# 2. JavaScript
# 3. Node.js e npm
# 4. Assincronismo

---

.\
.\
.\
.\
.

---

# 1. HTML e CSS

# HTML and CSS for React

Every React component ultimately produces HTML and is styled with CSS. Therefore, you don't need to be an expert, but you do need to master the essentials.

---

# HTML

## 1. Basic Structure

```html
<!DOCTYPE html>
<html lang="pt-BR">

<head>
<meta charset="UTF-8" />

<title>My Page</title>

</head>

<body>
<h1>Hello, World</h1>

</body>
</html>
```

- `head`: page information (title, metadata, CSS)
- `body`: visible content

## 2. Text Elements

- Titles: `h1` to `h6`
- Paragraph: `p`
- Emphasis: `strong`, `em`
- Line Break: `br`
- Links: `<a href="...">`

## 3. Lists
```html
<ul> <!-- unordered list -->

<li>Item</li>
</ul>

<ol> <!-- numbered list -->

<li>Item</li>
</ol>
```
Very important: in React you will generate `<li>` with `map`.

## 4. Images and media
```html
<img src="foto.jpg" alt="Image description" />
```
The `alt` attribute is essential for accessibility.

## 5. Forms
One of the most important topics for React:

```html
<form>

<label for="email">E-mail</label>

<input type="email" id="email" placeholder="your@email.com" />

<select>

<option value="sp">São Paulo</option>

</select>

<textarea></textarea>

<input type="checkbox" />
<input type="radio" />

<button type="submit">Submit</button>
</form>

```

Types of `input` to know: `text`, `email`, `password`, `number`, `date`, `checkbox`, `radio`.

## 6. Semantic HTML
Use the right tag for each function, instead of `div` for everything:

| Tag | Usage |
|---|---|
| `header` | Header |
| `nav` | Navigation menu |
| `main` | Main content |
| `section` | Content section |
| `article` | Standalone content |
| `aside` | Sidebar content |
| `footer` | Footer |

This improves accessibility and SEO.

## 7. Tables
`table`, `thead`, `tbody`, `tr`, `th`, `td`

## 8. Generic Elements
- `div`: generic block
- `span`: generic inline text

## 9. Important Attributes

`id`, `class`, `href`, `src`, `alt`, `type`, `value`, `disabled`, `required`

> **Attention:** In React, `class` becomes `className` and `for` becomes `htmlFor`, because JSX is JavaScript and these words are reserved.

---

# CSS

## 1. How to Apply CSS
```html
<!-- Inline (avoid) -->
<p style="color: red;">Text</p>

<!-- External file (most common) -->
<link rel="stylesheet" href="estilo.css" />
```

## 2. Selectors
```css
   p { } /* per tag */
   .card { } /* per class */
   #titulo { } /* per id */
   div p { } /* descendant */
   .btn:hover { } /* pseudo-class */
   a::after { } /* pseudo-element */
```

Prefer **classes** for styling. It's what you'll use most in React.

## 3. Text and color properties

```css
.title { 
   color: #333; 
   font-family: Arial, sans-serif; 
   font-size: 24px; 
   font-weight: bold; 
   text-align: center; 
   background-color: #f5f5f5;
}

```

## 4. Units
- `px`: fixed
- `rem`: relative to the base font size (recommended)
- `%`: relative to the parent element
- `vh` / `vw`: relative to the screen

## 5. Box Model (fundamental)

Every element is a box with 4 layers:

```
margin (outer space)
└ border (border)
└ padding (inner space)
└ content
```

```css
.box {

   margin: 16px;
   padding: 12px;
   border: 1px solid #ccc;
   border-radius: 8px;

}

* {
box-sizing: border-box; /* greatly simplifies size calculations */
}
```

## 6. Display

```css
display: block; /* occupies the entire line */
display: inline; /* stays on the line */
display: inline-block;

display: none; /* hides */
display: flex;

display: grid;

```

## 7. Flexbox (essential)

Aligns items in **one direction**. You will use this all the time.

``css
.container {
display: flex;
flex-direction: row; /* or column */
justify-content: space-between; /* primary axis */
align-items: center; /* secondary axis */
gap: 16px;

}
```

Classic example: centering something on the screen.

``css
.center {
display: flex;
justify-content: center;

align-items: center;
height: 100vh;

}
```

## 8. Grid

Organizes into **rows and columns**:

```css
.galeria {
display: grid;
grid-template-columns: repeat(3, 1fr);
gap: 16px;

}
```

## 9. Positioning

```css
position: static; /* default */
position: relative;
position: absolute;
position: fixed; /* fixed on screen */
position: sticky; /* sticks when scrolling */
```

## 10. Responsiveness
Make the site work on mobile, tablet and desktop:

```css
.container {
width: 100%;
max-width: 1200px;
margin: 0 auto;

}

/* Media query */
@media (max-width: 768px) {

.menu {
flex-direction: column;

}
}
```

Tip: think **mobile first** (start with mobile and then adapt to larger screens).

## 11. CSS Variables

```css
:root {
--main-color: #6366f1;

}

.button {
background: var(--main-color);

}
```

## 12. Basic Transitions and Animations
```css
.button {
transition: background 0.3s;

}
.button:hover {
background: #4f46e5;
}
```

## 13. Specificity and cascading

Understanding which rule wins when there is a conflict:

`inline` > `#id` > `.class` > `tag`


# 2. JavaScript
# 3. Node.js e npm
# 4. Assincronismo