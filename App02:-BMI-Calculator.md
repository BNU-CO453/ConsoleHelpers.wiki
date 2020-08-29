## Desription
The user can enter their weight and height and the application will display the users BMI and how healthy there are.
## Features
1. The user can select to enter imperial or metric units
2. The user can enter their wight and height and the application will calculate their BMI
3. The application will display a message of how healthy they are
4. The application will display a BAME health message
## Design
![Application Design]()

## Screen Shots
![Application Screenshot]()

## Testing Valid Data
| Test  | Data   | Expected   | Actual  |  Comments |
|---|:-:|:-:|:-:|---|
| Highest underweight  | weight = 45.5, height = 1.60 | BMI = 17.0, category = underweight  |   |   |
| Lowest normal  | weight = 45.5, height = 1.549 | BMI = 18.0, category = normal  |   |   |

## Testing Invalid Data
| Test  | Data   | Expected   | Actual  |  Comments |
|---|:-:|:-:|:-:|---|
| Select Unit Invalid value  | Unit = 55| Error Message  |   |   |
| Select Unit Invalid number  | Unit = "Kilograms"| Error Message  |   |   |
| Invalid weight (kg)  | weight = 500 | Error Message  |   |  |
| Invalid height (metres)  | height = 500 | Error Message  |   |  |
## Evaluation
### Limitations
1. Limitation 1
2. Limitation 2
3. Limitation 3
### Enhancements
1. Enhancement 1
2. Enhancement 2
3. Enhancement 3
