# Week07_ProgrammingAssignment_BrittanyKennedy

This C++ program helps vegetarian weightlifters plan and evaluate their daily and weekly nutrition. It calculates macro targets, validates user input, logs weekly calories, generates reports, and evaluates nutrition based on goals. This week adds structs for a richer weekly summary.

*Key Features*
- Menu Navigation: View macros, generate reports, check nutrition + recipe, view weekly logs, view weekly struct summary, start new session.
- Input Validation: Clean string/int/double handling with buffer clearing.
- Console Colors: Highlights sections, headers, and errors.
- Macro Calculations: Daily grams, per meal breakdowns, and weekly totals.
- Report Generation: Creates a formatted report.txt.


*NEW THIS WEEK — Structs*

nutritionSession Struct
- Stores grouped daily nutrition data:
  - date
  - calories
  - protein, carbs, fats
  - metCalorieGoal (boolean)
    
Array of Structs
  - nutritionSession weeklySessions[7]
  - Declared locally in main() as required.
  - Complements the existing dailyCaloriesLog[] array.
    
New Struct Functions
  - fillSessionsFromCalories()
    - Populates each struct based on calorie log and macro calculations.
    - Assigns day labels and evaluates calorie goal completion.
  - displayWeeklySessions()
    - Prints a formatted table showing all struct data for the week.
    - Includes a Yes/No column based on the boolean field.
