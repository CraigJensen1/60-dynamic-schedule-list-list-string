# Lesson: 60: Dynamic Schedule (List<List<string>>)

Cheat concern: medium

## Estimated time

~40 minutes

## Goal

Write a C# program that stores a week of classes in a list of lists and shows the classes for a chosen day.

## Concepts

List<List<string>>, choosing an inner list by position, int.Parse(), checking a range with Count, and string.Join().

## Instructions (step by step)

Lesson: Dynamic Schedule (List<List<string>>). The student writes a C# program that stores a week of classes in a list of lists and shows the classes for a chosen day.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. The week. Recap lists of lists from assignment 59. The student creates five inner lists, one for each weekday, with a different number of classes. Position 0 is Monday. Leave one day empty.
3. Ask for a day. The student asks for a number from 0 to 4. The question should say which day is which number. A yellow warning about a possible null value after Console.ReadLine is fine for now.
4. Show the classes. The number picks the inner list, and string.Join or a loop prints it as in the example. Only one loop, or none, is needed.
5. Outside the range. The student checks the number before using it, with 0 and Count. A day with no classes also gets its own message.
6. Test it. Have the student try 0, 4, the empty day, 5 and -1.
7. Explain it. Ask the student, in their own words, how one number leads to all classes of a day.

Common mistakes: using the number before checking it so the program stops with an error, a check with <= Count, five separate lists with a long if, printing the inner list itself, looping over the whole week when one day is asked.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Decide what a user should see for a day without classes and for a day that does not exist. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Create the schedule**
   Student must show: A list of lists holds five weekdays, with a different number of classes on some days.
3. **Show one day**
   Student must show: The program asks for a day number and shows all classes of that day.
4. **Handle special days**
   Student must show: A number that is not a day, and a day without classes, each get a clear message.
5. **Test the days**
   Student must show: The student ran the first day, the last day, the empty day and two numbers outside the range.
6. **Explain it**
   Student must show: The student explains in their own words how one number leads to all classes of a day.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 35 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 20 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 15 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Picking a whole inner list

```csharp
var menus = new List<List<string>>
{
    new List<string> { "rice", "beans" },
    new List<string> { "pasta" }
};
List<string> second = menus[1];
Console.WriteLine(string.Join(", ", second));
```

### Is the position there?

```csharp
string[] lockers = { "red", "blue", "gray" };
int wanted = 3;
bool exists = wanted >= 0 && wanted < lockers.Length;
Console.WriteLine(exists);
```

### An empty list

```csharp
var messages = new List<string>();
if (messages.Count == 0)
    Console.WriteLine("Nothing new");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
