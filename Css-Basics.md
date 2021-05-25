# Introduction

If HTML gives structure to a website, then CSS is what makes it pretty. CSS is cascading stylesheets- in other words- it's layers of styling that you can apply to different HTML elements.

## Two Ways to Apply CSS

### Inline



### Selector

# Meta

Meta is anything that is not a part of "data" on page. This includes stylings, title and extra script files. In order to separate meta from actual content, we use a `<Head>` and `<Body>` tags.

## Body

Place all page content in here.

So if we have this on a page:

```html
<h1>Hey!<h1>
<p>Content should be inside page body.</p>
```

Convert it to:

```html
<body>
    <h1>Hey!<h1>
    <p>Content should be inside page body.</p>
</body>
```

## Head

Place page metadata in here. This separation is useful, because head is loaded before the body. Inside a head, we can load all the meta and then apply it to the body.

Head also includes the title of page (which will appear on the tab opened).

A head with title:

```html
<head>
    <title>My title</title>
</head>
```

Renders as:

![Title tag in action showing "My title" inside a tab name](./images/month2/My-Title.png)

## HTML

There is a tag called `html` as well. It's used to 

<head>
</head>

## Doctype



# CSS

### Block vs Inline Elements

The elements we know so far fit into one of 2 categories: they either fit inside a box or they don't.

**Block-level elements have a context box around them**. By default, the box will stretch through the whole width of a page and won't allow any elements appear next to it. Examples: `<h1>`, `<p>`, `<body>`, `<br>`...

**Inline elements are something that fits in a line or next to it**. There is no magic box and it will try to appear next to another inline element. Examples: `<s>`, `<b>`, `<i>`...

Block-level elements can contain both block-level and inline elements. However, inline elements cannot contain block-level elements- they can only contain other inline-elements.

Using styling, you can override the default placement of elements with block tags, but this is beyond the basic html- it's related to styling and we will cover it later.

### Content Box

Block-level items are always placed inside a content box. There are 3 ways you can format the content and the box. That is best illustrated by this image:

![Content box formatting consists of 3 areas: padding, border, margin](./images/month2/Box-Model.png)

- Padding- space between content and a border;
- Border- contour of content box;
- Margin- space between border and the next content box or end of page.

#### div

`div` tag is a tag that does nothing by itself. Except- it adds a content box around it. So when you have a bunch of inline elements and want to separate them from each other- you can wrap them in a div.