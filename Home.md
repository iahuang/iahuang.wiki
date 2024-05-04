# Hello, world!

This is a paragraph.

```javascript
console.log("Hello, world!");
```

> This is a blockquote.
> > This is a nested blockquote.
>> This is still part of the nested blockquote.
> > # this is a heading in a blockquote
> This is no longer part of the nested blockquote.
 > ```javascript
> console.log("This is a valid code block in the same blockquote");
> 0 spaces
  >  1 space
 >   2 spaces
 >    3 spaces
 > ```
 >```javascript
> console.log("But this is not a valid code block in the same blockquote. Can you tell why?");
> ```
>
> Here's a divider inside a blockquote:
> ---
> This is a paragraph after the divider.
> Here's a list
> 1. Item 1
>    Content below item 1
> 2. Item 2
>    a. Item 2a
>    b. Item 2b
> 3. ### Heading Item 3


This is another paragraph.

- The following is an invalid code block, because one of the lines is indented by less than the start of the code block,
    leading to ambiguity as to the base indentation level of the code block.
    ```javascript
    console.log("Hello, world!");
 // wtf oh no
    ```

    but the below code block is valid

    ```javascript
    console.log("Hello, world!");
    ```