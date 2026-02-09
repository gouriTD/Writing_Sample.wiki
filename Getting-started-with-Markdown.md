# Getting started with Markdown
> This page describes different formatting elements used in Markdown.  
> *Read time 5 mins*

# Table of contents:
1. [Headings](#headings)
2. [Text Formatting](#text-formatting)
3. [Code Block](#code-block)
4. [Tables](#tables)
6. [Lists](#lists)
7. [Links](#links)
8. [Images](#images)
9. [Emojis](#emojis)
10. [Youtube video with thumbnail](#youtube-with-thumbnail)
5. [Contact](#contact-)
6. [Reference](#references-)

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
 --- | ---
| Concept | This is how tables are built using markdown. use the following syntax to achieve the following design |
| Syntax | For syntax we have to create the heading using |<space><text><space>| , before creating rows with content we need to add the following separator: |<space>---<space>|
| Variations | This is the default variation of table supported |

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
> There are 2 variations of lists available, ordered and unordered list , with examples shown below:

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
![Aurora](https://github.com/gouriTD/Writing_Sample/blob/main/Aurora_image.jpg)  

> <mark>ℹ️ Markdown does not support image resizing natively. Use HTML <img> tags to control image dimensions as shown below. </mark> 
<img src="https://github.com/gouriTD/Writing_Sample/blob/main/Aurora_image.jpg" alt="Aurora" width="400" />

## Emojis
**I love markdown** 😍  
**Learning is so enjoying**😇

## Youtube with thumbnail
<div align="left">
   <a href="https://www.youtube.com/watch?v=hNuAv-42jzY">
     <img src="https://i.ytimg.com/vi/hNuAv-42jzY/maxresdefault.jpg" width="300" height="200" alt="thumbnail"/>
   </a>
</div>

## Contact :
**Contact** : [gouri30@gmail.com](mailto:gouri30@gmail.com) 

## References : 
<div align="left">
   <a href="https://www.youtube.com/watch?v=_PPWWRV6gbA">
     <img src="https://i.ytimg.com/vi/_PPWWRV6gbA/maxresdefault.jpg" width="300" height="200" alt="thumbnail"/>
   </a>

</div>
