## Introduction to HTML for Beginners

HTML (HyperText Markup Language) is the standard language used to create web pages. It provides the structure of a webpage, allowing you to format text, add images, create links, and more. This article will guide you through the basics of HTML and help you start building your own web pages.

### What is HTML?

HTML is a markup language, which means it uses tags to annotate text and define the structure of web content. These tags tell the web browser how to display the content on the screen. HTML is not a programming language; it is a way to structure content for the web.

### Basic Structure of an HTML Document

An HTML document has a specific structure that includes several key elements:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Webpage</title>
</head>
<body>
    <h1>Welcome to My Website</h1>
    <p>This is a paragraph of text on my first webpage.</p>
</body>
</html>
```

- `<!DOCTYPE html>`: Declares the document type and version of HTML.
- `<html>`: The root element that contains all other HTML elements.
- `<head>`: Contains meta-information about the document, such as the title.
- `<title>`: Sets the title of the webpage, which appears in the browser tab.
- `<body>`: Contains the content of the webpage, such as text, images, and links.

### Common HTML Tags

Here are some of the most commonly used HTML tags:

- **Headings**: Used to create headings of different levels.
  ```html
  <h1>This is a Heading 1</h1>
  <h2>This is a Heading 2</h2>
  ```

- **Paragraphs**: Used to create paragraphs of text.
  ```html
  <p>This is a paragraph.</p>
  ```

- **Links**: Used to create hyperlinks to other pages or resources.
  ```html
  <a href="https://www.example.com">Visit Example</a>
  ```

- **Images**: Used to embed images in a webpage.
  ```html
  <img src="image.jpg" alt="Description of image">
  ```

- **Lists**: Used to create ordered (numbered) and unordered (bulleted) lists.
  ```html
  <ul>
      <li>Item 1</li>
      <li>Item 2</li>
  </ul>
  <ol>
      <li>First item</li>
      <li>Second item</li>
  </ol>
  ```

### Attributes

HTML tags can have attributes that provide additional information about the element. Attributes are always included in the opening tag and usually come in name/value pairs like `name="value"`.

- **Example**:
  ```html
  <a href="https://www.example.com" target="_blank">Visit Example</a>
  ```

In this example, the `href` attribute specifies the URL of the link, and the `target` attribute specifies that the link should open in a new tab.

### Creating Your First Webpage

To create your first webpage, follow these steps:

1. **Open a Text Editor**: Use a simple text editor like Notepad (Windows) or TextEdit (macOS).
2. **Write HTML Code**: Type the basic HTML structure and add some content.
3. **Save the File**: Save the file with a `.html` extension, for example, `index.html`.
4. **Open in a Browser**: Open the saved file in a web browser to see your webpage.

### Learning Resources

Here are some excellent resources to help you learn HTML:

- **[W3Schools HTML Tutorial](https://www.w3schools.com/html/)**: A comprehensive guide with examples and exercises¹.
- **[MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Getting_started)**: Detailed documentation and tutorials³.
- **[HTML.com](https://html.com/)**: Step-by-step guides and tutorials⁴.

### Conclusion

HTML is the foundation of web development, and learning it is the first step towards creating your own websites. By understanding the basic structure and common tags, you can start building and experimenting with your own web pages. Happy coding!