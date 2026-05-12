# Getting Started with Markdown
> This page describes different formatting elements used in Markdown.  
> It serves as a reference guide for both beginners and advanced Markdown users.  
> *Read time 5 mins*

# Table of contents:
1. [Headings](#headings)
2. [Text Formatting](#text-formatting)
3. [Code Block](#code-block)
4. [Tables](#tables)
5. [Lists](#lists)
6. [Links](#links)
7. [Images](#images)
8. [Emojis](#emojis)
9. [Youtube video with thumbnail](#youtube-with-thumbnail)
10. [Markdown Best Practices](#markdown-best-practices)
11. [Contact](#contact-)
12. [Reference](#references-)

## Headings: 
> Below shows different heading variations from h1 to h6

# heading - h1
## heading - h2
### heading - h3
#### heading - h4
##### heading - h5
###### heading - h6
####### heading - h7 -> This heading is not rendered because only h1–h6 are supported.

## Text Formatting
| Text formatting style | Example |
| --------------------- | ------- |
| Italics | *Italics* |
| Bold | **Bold** |
| Bold with Italics | ***Bold with Italics*** |
| Strike through | ~~Strike-through~~  |
| Inline code | `let mystring = "hello world"` |
| Text Highlighting | <mark>Highlighted</mark> |
| Superscript | x<sup>n</sup>, x<sup>3</sup>+1 |
| Subscript | H<sub>2</sub>O, CO<sub>2</sub> |

## Code Block  
```json
{
  "name": "Markdown Guide",
  "version": "1.0",
  "isPublic": true,
  "topics": [
    "Headings",
    "Text Formatting",
    "Lists",
    "Tables"
  ],
  "author": {
    "name": "test",
    "email": "test@example.com"
  }
}

```

## Tables:
> An example of a <mark>default table</mark>:  

| Key | Description |
| --- | ----------- |
| Concept | This demonstrates how tables are created in Markdown. |
| Syntax | The heading row is created using |<space><text><space>|. Before adding content rows include a separator row using |<space>---<space>|.
| Variations | This is the default table format in Markdown. |

> The text in the table columns can be <mark>left , centre and right aligned,</mark> eg: shown below:

*Example 1: <mark>left aligned text</mark>*


| Concept | Description | Example |
 :--- | :--- | :---
| Heading | Title | h1-h6 |
| Paragraph | Text | sample text |
| Code block | code sample | written using back ticks |

*Example 2: <mark>center aligned text</mark>*

| Concept | Description | Example |
 :---: | :---: | :---:
| Heading | Title | h1-h6 |
| Paragraph | Text | sample text |
| Code block | code sample | written using back ticks |

*Example 3: <mark>right aligned text</mark>*

| Concept | Description | Example |
 ---: | ---: | ---:
| Heading | Title | h1-h6 |
| Paragraph | Text | sample text |
| Code block | code sample | written using back ticks |

## Lists
> Markdown supports two types of lists: ordered and unordered.

*Ordered List*
1. Item 1  
2. Item 2   
   2.1 Item 2.1  
   2.2 Item 2.2  
   2.3 Item 2.3  

*Unordered List*
- Item1  
- Item2  
  - Item 2.1  
  - Item 2.2   
    - Item 2.2.1
    - Item 2.2.2

## Links
[Open Google link](https://www.google.com)  
[Open Udemy](https://www.udemy.com/)  

## Images  
![Aurora sky over mountains](https://github.com/gouriTD/Writing_Sample/blob/main/Aurora_image.jpg)  

> <mark>ℹ️ Markdown does not support image resizing natively. Use HTML <img> tags to control image dimensions as shown below. </mark> 
<img src="https://github.com/gouriTD/Writing_Sample/blob/main/Aurora_image.jpg" alt="Aurora" width="400" />

## Emojis
**I love markdown** 😍  
**Learning is enjoyable**😇

## Youtube with thumbnail
<div align="left">
   <a href="https://www.youtube.com/watch?v=hNuAv-42jzY">
     <img src="https://i.ytimg.com/vi/hNuAv-42jzY/maxresdefault.jpg" width="300" height="200" alt="thumbnail"/>
   </a>
</div>

## Markdown Best Practices

- Keep headings consistent.
- Use descriptive link text.
- Avoid large paragraphs.
- Prefer code blocks over inline code for large snippets.
- Use tables for structured data.
- Keep line lengths readable.
- Use bullet lists for step-by-step instructions.

## Contact :
**Contact** : [gouri30@gmail.com](mailto:gouri30@gmail.com) 

## References : 
<div align="left">
   <a href="https://www.youtube.com/watch?v=_PPWWRV6gbA">
     <img src="https://i.ytimg.com/vi/_PPWWRV6gbA/maxresdefault.jpg" width="300" height="200" alt="thumbnail"/>
   </a>

</div>
