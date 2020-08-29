## Desription
The user can enter their weight and height and the application will display the users BMI and how healthy there are.
## Features
1. The user can select to enter imperial or metric units
2. The user can enter their wight and height and the application will calculate their BMI
3. The application will display a message of how healthy they are
4. The application will display a message about BAME 
## Design
![From Unit to Unit](https://github.com/BNU-Comp20/CO453_ConsoleApps_Answer/blob/master/CO453-ConsoleAppAnswer/Images/FromUnitToUnit.jpg)

## Screen Shots
![Task 21](https://github.com/BNU-CO453/ConsoleHelpers/blob/master/ConsoleHelpers/Images/MilesToFeet2.jpg)

## Testing Valid Data
| Test  | Data   | Expected   | Actual  |  Comments |
|---|:-:|:-:|:-:|---|
| Highest underweight  | weight = 3, height = 1.0 | BMI = 5280, category = underweight  |   |   |
| Lowest normal  | weight = 3, height = 1.0 | BMI = 5280, category = normal  |   |   |

## Testing Invalid Data
| Test  | Data   | Expected   | Actual  |  Comments |
|---|:-:|:-:|:-:|---|
| Select Unit Invalid value  | fromUnit = 55| Error Message  |   |   |
| Select Unit Invalid number  | fromUnit = "Miles"| Error Message  |   |   |
| Invalid weight  | weight = ".0Km" | Error Message  |   |  |

## Evaluation
### Limitations
1. Limitation 1
2. Limitation 2
3. Limitation 3
### Enhancements
1. Enhancement 1
2. Enhancement 2
3. Enhancement 3
