## How to Compile:
Run this command in terminal:
> mvn clean compile

## How to Run:
Run this command in terminal:
> mvn exec:java -Dexec.mainClass="uwi.comp3607.jeopardy.App"


**The game will prompt for a question file:**

> Enter path to game file (CSV/JSON/XML):


**You may enter:**

> * sample_game_CSV.csv

> * sample_game_JSON.json

> * sample_game_XML.xml

## File Format Details

**CSV Format**
> Category,Value,Question,OptionA,OptionB,OptionC,OptionD,CorrectAnswer

**JSON Format**
> [

>   {

>     "category": "Science",

>     "value": 100,

>     "question": "What is H2O?",

>     "optionA": "Water",

>     "optionB": "Oxygen",

>     "optionC": "Helium",

>     "optionD": "Carbon",

>     "correctAnswer": "A"

>   }

> ]

**XML Format**
<questions>

  <question>

    <category>History</category>

    <value>100</value>

    <text>Who discovered America?</text>

    <A>Columbus</A>

    <B>Drake</B>

    <C>Magellan</C>

    <D>Cook</D>

    <answer>A</answer>

  </question>

</questions>

