`title`:
this keyword is a string specifying the name of the component.                                                                **DEBUGGING PURPOSES ONLY**

`type`:
this keyword is a string which must be set to **StaticText**

`pos`:
this keyword is a 2 elements array specifying the x and y position of the component. Valid array element types:  
- **number**: this represent the position of the component as well as the eventual position of reference for the next component
- **string**: a string must contain a number which will be added to the latest reference position. If the number/sign is preceded by the letter d then the reference position for the next component will not change.

`alignment`:
this keyword is a number which specifies the alignment of the component relative to the specified _pos_. (Default value is **7**)  
![](https://i.imgur.com/UunIlmV.png)

`stylesheet`:
this keyword is a string containing css code used to style the _StaticText_.

`text`:
this keyword is either a string or an array of strings defining the text of the component. Variables defined in the file _settings.json_ may be referred to by using the * as starting character of the string.

Example:  
```json
{
  "title": "CPU Name",
  "type": "StaticText",
  "pos": [ 150, 0 ],
  "alignment": 8,
  "stylesheet": "color:#e1e1e1;font-weight:bold;font:16pt;",
  "text": "*cpu_name"
}
```