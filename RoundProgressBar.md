`title`:
this keyword is a string specifying the name of the component.                                                                **DEBUGGING PURPOSES ONLY**

`type`:
this keyword is a string which must be set to **RoundProgressBar**

`pos`:
this keyword is a 2 elements array specifying the x and y position of the component. Valid array element types:  
- **number**: this represent the position of the component as well as the eventual position of reference for the next component
- **string**: a string must contain a number which will be added to the latest reference position. If the number/sign is preceded by the letter d then the reference position for the next component will not change.

`size`:
this keyword is a 2 elements number array specifying the width and height of the component

`alignment`:
this keyword is a number which specifies the alignment of the component relative to the specified _pos_. (Default value is **7**)  
![](https://i.imgur.com/UunIlmV.png)

`colors`:
this keyword is a 2 elements string array which specifies the html color of the filled and unfilled portions of the _RoundProgressBar_ 

`angle`:
this keyword is a 2 elements number array which specifies the starting and ending angle. The order of the angles defines the filling direction being either clockwise or counterclockwise.

`thickness`:
this keyword is a number which specifies the thickness of the _RoundProgressBar_

`metric`:
this keyword contains a subschema with keywords:
- `name`: this keyword is either an array with the tree path to the desired metric or a string starting with the character * specifying the name of the desired _computed__metric_
- `bounds`: this keyword is a 2 elements array specifying the minimum and maximum value covered by the _RoundProgressBar_. The element can either be a number or a string if we want to refer to variables in the file _settings.json_. Referred to variables must be preceded by a *.   
The following operations are supported (each operator between variables and/or numbers must be preceded and followed by a space):  
<space><space>- Negation of variable value. Example: -*var_1  
<space><space>- Addition between numbers and/or variables. Example: *var_1 + *var_2  
<space><space>- Subtraction between numbers and/or variables. Example: *var_1 - *var_2  
<space><space>- Multiplication between numbers and/or variables. Example: *var_1 * *var_2  
<space><space>- Division between numbers and/or variables. Example: *var_1 / 100  

Example:  
```json
{
  "title": "CPU Usage",
  "type": "RoundProgressBar",
  "pos": [ "d", "d+7" ],
  "size": [ 150, 150 ],
  "alignment": 5,
  "angle": [ 225, -45 ],
  "colors": [ "#cd3413", "#141414" ],
  "thickness": 10,
  "metric": {
    "name": [ "msi", "CPU usage" ],
    "bounds": [ 0, 100 ]
  }
}
```
