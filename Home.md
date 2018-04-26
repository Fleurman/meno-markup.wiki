# Meno Markup Wiki
![Logo](https://github.com/Fleurman/meno-markup/blob/master/logo/128.png?raw=true)

Meno is a client-side `HTML` markup solution. 
It consist of a `Javascript` module and a `CSS` stylsheet (embedded in the module).
The Meno language is made to be readable and only uses these 9 characters `[ ] - : ; < > ^ _`.

You can use it online [here](https://fleurman.neocities.org/menowriter)

## How-to use
There are multiples ways you can use the Meno:
- **Without the meno.js**
  - Write with the [online editor](https://fleurman.neocities.org/menowriter) and use the generated `HTML`

- **With the meno.js**
  - Use `meno.writeTo(element,file)` to parse the content of a file into an HTML element
  - Use `meno.displayTo(element,raw)` to parse raw Meno into an HTML element
  - Use `meno.convert()` to parse all internal Meno into HTML articles.