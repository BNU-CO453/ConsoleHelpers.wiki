## Desription
The user can select to convert any distance measured in miles, metres or feet to an equivalent distance in miles, metres or feet.
## Features
1. The user can select units from miles, metres and feet
2. The user can convert a distance in one unit into another unit
## Design
![From Unit to Unit](https://github.com/BNU-Comp20/CO453_ConsoleApps_Answer/blob/master/CO453-ConsoleAppAnswer/Images/FromUnitToUnit.jpg)

## Screen Shots
![Task 21](https://github.com/BNU-CO453/ConsoleHelpers/blob/master/ConsoleHelpers/Images/MilesToFeet2.jpg)

## Testing Valid Data
| Test  | Data   | Expected   | Actual  |  Comments |
|---|:-:|:-:|:-:|---|
| Miles to Feet  | fromUnit = 3, fromValue = 1.0, toUnit = 1  | toValue = 5280  |  toValue = 5280 |  ok |
| Miles to Feet  | fromUnit = 3, fromValue = 2.0, toUnit = 1  | toValue = 10560  | toValue = 10560  |  ok |
| Miles to Metres  | fromUnit = 3, fromValue = 1.0, toUnit = 2  | toValue = 1609.34  |   |  |
| Miles to Metres  | fromUnit = 3, fromValue = 2.0, toUnit = 2  | toValue = 3218.68  |   |   |
| Feet to Miles  | fromUnit = 1, fromValue = 5280, toUnit = 3  | toValue = 1.0  |   |  |
| Feet to Miles  | fromUnit = 1, fromValue = 10560, toUnit = 3  | toValue = 2.0  |   |   |
| Feet to Metres  | fromUnit = 1, fromValue = 3.28084, toUnit = 2  | toValue = 1.0  |   |  |
| Feet to Metres | fromUnit = 1, fromValue = 6.56168, toUnit = 2  | toValue = 2.0  |   |   |
| Metres to Miles  | fromUnit = 2, fromValue = 1609.34, toUnit = 3  | toValue = 1.0  |   |  |
| Metres to Miles | fromUnit = 2, fromValue = 3218.68, toUnit = 3  | toValue = 2.0  |   |   |
| Metres to Feet  | fromUnit = 2, fromValue = 1.0, toUnit = 1  | toValue = 3.28084  |   |  |
| Metres to Feet | fromUnit = 2, fromValue = 2.0, toUnit = 1  | toValue = 6.56168  |   |   |

## Testing Invalid Data
| Test  | Data   | Expected   | Actual  |  Comments |
|---|:-:|:-:|:-:|---|
| Select Unit Invalid value  | fromUnit = 55| Error Message  |   |   |
| Select Unit Invalid number  | fromUnit = "Miles"| Error Message  |   |   |
| Invalid Distance  | fromValue = "1.0Km" | Error Message  |   |  |

## Evaluation

A short summary of the limitations of the application, and suggestions for future enhancements or improvements.  Include the applications features and the code design, implementation and testing but no more than the 3 most important limitations and no more than 3 enhancements.  See the example below.
### Limitations
1. The application only does one conversion
2. Only 3 units can be selected
3. The output sometimes shows too many decimal places
### Enhancements
1. The application should repeatedly offer the user another conversion
2. The application could also offer kilometres
3. The output to be rounded to 2 decimal places
