# Ochieng Tailors - HTML Learning Project

## Overview

This project is a simple tailoring business website created using HTML. The website introduces the tailoring business, displays available services, shows pricing information, and provides navigation links for visitors.

The project demonstrates the use of semantic HTML elements to structure a business website.

---

# HTML Elements Used

## 1. `<!DOCTYPE html>`

Declares the document as an HTML5 document.

```html
<!DOCTYPE html>
```

---

## 2. `<html>`

The root element that contains the entire webpage.

```html
<html lang="en">
```

### Purpose

* Defines the document as HTML.
* Specifies English as the language.

---

## 3. `<head>`

Contains metadata about the webpage.

```html
<head>
```

### Elements Inside Head

#### `<meta>`

Defines character encoding.

```html
<meta charset="UTF-8">
```

#### `<title>`

Sets the title displayed on the browser tab.

```html
<title>Ochieng Ochieng Tailoring</title>
```

---

## Important Correction

In the original code, the `<body>` element is incorrectly placed inside the `<head>` section.

Incorrect:

```html
<head>
    <meta charset="UTF-8">
    <title>Ochieng Ochieng Tailoring</title>
    <body>
```

Correct structure:

```html
<head>
    <meta charset="UTF-8">
    <title>Ochieng Ochieng Tailoring</title>
</head>

<body>
```

---

## 4. `<body>`

Contains all visible content displayed on the webpage.

```html
<body>
```

---

## 5. `<header>`

Represents the introductory section of the webpage.

```html
<header>
    <h1>Ochieng Tailors</h1>
</header>
```

### Purpose

* Displays the business name.
* Provides branding.

---

## 6. `<h1>`

Main heading of the page.

```html
<h1>Ochieng Tailors</h1>
```

### Purpose

* Identifies the website.
* Helps search engines understand the page topic.

---

## 7. `<nav>`

Defines the navigation menu.

```html
<nav>
```

Contains links to different sections of the website.

```html
<a href="#">Home</a>
<a href="#">Services</a>
<a href="#">Contact</a>
```

### Purpose

* Allows users to navigate the site.
* Improves website organization.

---

## 8. `<a>`

Creates hyperlinks.

Example:

```html
<a href="#">Home</a>
```

### Purpose

* Connects users to other pages or sections.

---

## 9. `<main>`

Contains the primary content of the webpage.

```html
<main>
```

### Purpose

* Holds the most important content.
* Improves accessibility and SEO.

---

## 10. `<section>`

Groups related content together.

```html
<section>
```

The website contains three sections:

### Welcome Section

```html
<section>
    <h2>Welcome</h2>
</section>
```

### Services Section

```html
<section>
    <h2>Services</h2>
</section>
```

### Pricing Section

```html
<section>
    <h2>Pricing</h2>
</section>
```

---

## 11. `<h2>`

Secondary headings used inside sections.

Examples:

```html
<h2>Welcome</h2>
<h2>Services</h2>
<h2>Pricing</h2>
```

### Purpose

* Organizes content into categories.

---

## 12. `<ul>`

Creates an unordered (bulleted) list.

```html
<ul>
```

### Purpose

* Displays services clearly.

---

## 13. `<li>`

Represents a list item.

Examples:

```html
<li>Suits</li>
<li>Shirts</li>
<li>Alterations</li>
```

### Purpose

* Lists tailoring services.

---

## 14. `<table>`

Creates a table.

```html
<table>
```

### Purpose

* Displays pricing information.

---

## 15. `<tr>`

Defines a table row.

Example:

```html
<tr>
    <th>Services</th>
    <th>Price</th>
</tr>
```

---

## 16. `<th>`

Defines a table heading.

Examples:

```html
<th>Services</th>
<th>Price</th>
```

### Purpose

* Labels table columns.

---

## 17. `<td>`

Defines table data.

Examples:

```html
<td>Suit</td>
<td>$100</td>
```

### Purpose

* Stores information within table cells.

---

## 18. `<footer>`

Represents the footer section of the webpage.

```html
<footer>
```

### Purpose

* Displays contact or copyright information.

---

## 19. `<p>`

Defines a paragraph.

```html
<p>Contact Us</p>
```

### Purpose

* Displays footer text.

---

# Website Structure

```text
HTML
│
├── Head
│   ├── Meta Charset
│   └── Title
│
└── Body
    ├── Header
    │   └── H1
    │
    ├── Navigation
    │   └── Links
    │
    ├── Main
    │   ├── Welcome Section
    │   ├── Services Section
    │   │   └── Unordered List
    │   └── Pricing Section
    │       └── Table
    │
    └── Footer
        └── Paragraph
```

---

# Improvements To Can Make

### Add Real Navigation Links

```html
<a href="index.html">Home</a>
<a href="services.html">Services</a>
<a href="contact.html">Contact</a>
```

### Add More Pricing Rows

```html
<tr>
    <td>Shirt</td>
    <td>$30</td>
</tr>

<tr>
    <td>Alteration</td>
    <td>$15</td>
</tr>
```

### Add Images

```html
<img src="suit.jpg" alt="Custom Tailored Suit">
```

### Add Contact Information

```html
<p>Phone: +254 700 000 000</p>
<p>Email: info@ochiengtailors.com</p>
```

### Add CSS Styling

Use CSS to improve:

* Colors
* Fonts
* Layout
* Navigation menu
* Table appearance

---

# Learning Outcomes

After completing this project, you should understand:

* Semantic HTML structure
* Headers and navigation
* Website sections
* Lists
* Tables
* Hyperlinks
* Footers
* Business website layout

This project is a strong beginner-level business website and a good foundation before learning CSS and JavaScript.
