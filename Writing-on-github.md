# Content

1. [Getting started with writing and formatting on GitHub](https://github.com/MichaelaStauner/myproject/wiki/Writing-on-github#1-getting-started-with-writing-and-formatting-on-github)

    1.1. [About writing and formatting on GitHub](https://github.com/MichaelaStauner/myproject/wiki/Writing-on-github#11-about-writing-and-formatting-on-github)

    1.2. [Basic writing and formatting syntax](https://github.com/MichaelaStauner/myproject/wiki/Writing-on-github#12-basic-writing-and-formatting-syntax)

2. [Working with advanced formatting](https://github.com/MichaelaStauner/myproject/wiki/Writing-on-github#2-working-with-advanced-formatting)
  1. [Organizing information with tables](https://github.com/MichaelaStauner/myproject/wiki/Writing-on-github#21-organizing-information-with-tables)
  2. [Creating and highlighting code blocks](https://github.com/MichaelaStauner/myproject/wiki/Writing-on-github#22-creating-and-highlighting-code-blocks)
  3. [Autolinked references and URLs](https://github.com/MichaelaStauner/myproject/wiki/Writing-on-github#23-autolinked-references-and-urls)

3. [Working with saved replies](https://github.com/MichaelaStauner/myproject/wiki/Writing-on-github#3-working-with-saved-replies)
  * [Creating a saved reply](https://github.com/MichaelaStauner/myproject/wiki/Writing-on-github#31-creating-a-saved-reply)
  * [Changing a saved reply](https://github.com/MichaelaStauner/myproject/wiki/Writing-on-github#32-changing-a-saved-reply)

## 1. Getting started with writing and formatting on GitHub


### 1.1 About writing and formatting on GitHub

Markdown is an easy-to-read, easy-to-write syntax for formatting plain text. (see also https://de.wikipedia.org/wiki/Markdown)  
Interact with other users in pull requests, issues and wikis with @mentions, issue and PR reference and emoji

####Text formatting toolbar
Every comment field contains a text formatting toolbar, allowing you to format your text without learning Markdown syntax.

### 1.2 Basic writing and formatting syntax

#### Headings 
Add one to six # symbols before your heading text.

#### Quoting text
quote a text with >. So f.e.
> Quoted text

#### Quoting code with `
Use `git status` to list all new or modified files that haven't yet been committed.

#### Links and Lists and Task lists
- [ ] checkbox 1
- [ ] checkbox 2
- [x] checkbox 3
- [ ] checkbox 4

#### Mentionin users and teams
mention user or team on GitHub by typing @ plus username or team name to trigger a notification.  
--> no functionality in wiki

#### emoji
Write emoji by typing `:EMOJICODE:`  
example: :+1: :shipit: (for more see http://www.webpagefx.com/tools/emoji-cheat-sheet/)

#### Paragraphs and line breaks

#### Ignoring Markdown formatting - Escaping
Let's rename \*our-new-project\* to \*our-old-project\*.

## 2. Working with advanced formatting


### 2.1 Organizing information with tables

#### Creating a table
With pipes | and hyphens -.

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

Cells can vary in width and do not need to be perfectly aligned within columns. 

| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |

#### Formatting content within table
| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |

### 2.2 Creating and highlighting code blocks

#### Fenced code blocks
You can create fenced code blocks by placing triple backticks ``` before and after the code block.
```
function test() {
  console.log("notice the blank line before this function?");
}
```

#### Syntac highlighting
```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

### 2.3 Autolinked references and URLs

#### URLs
GitHub automatically creates links from standard URLs. (or see
[Basic writing and formatting syntax](https://github.com/MichaelaStauner/myproject/wiki/Writing-on-github#12-basic-writing-and-formatting-syntax))

#### Issues and pull requests

Issue URL: https://github.com/MichaelaStauner/myproject/issues/1  
converted short link: #1  --> not in wiki

## 3. Working with saved replies

not intressting for wiki itself....

### 3.1 Creating a saved reply

text

### 3.2 Changing a saved reply

text
