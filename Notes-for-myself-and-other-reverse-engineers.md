I'm using Firefox for these steps. If you use Chrome, there may be differences in the process that I am unaware of. You can view Minehut's built vue code by going into Developer Tools (CTRL + SHIFT + I), then you can open the Debugger panel, then on the right side, open `Main Thread`, then `minehut.com`, then `js`, and you will see a list of "chunk" files. These files contain the Minehut panel's built Vue code.

In this built Vue code, note these things:<br>
`this` -> `app.__vue__`<br>
`n` -> `app.__vue__._c || app.__vue__.$createElement`
