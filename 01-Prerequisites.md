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


# 2. JavaScript
# 3. Node.js e npm
# 4. Assincronismo