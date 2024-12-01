
Question:
You are given a list of Student objects. Each Student object contains the following attributes:

name (String): The name of the student.

age (int): The age of the student.

grade (char): The grade of the student (A, B, C, D, or F).

You need to implement a custom comparator to sort the students based on the following criteria:

Primary Sort: First, sort students by their grade in descending order (i.e., 'A' > 'B' > 'C' > 'D' > 'F'). 

Secondary Sort: If two students have the same grade, sort them by age in ascending order (youngest first). 

Tertiary Sort: If two students have the same grade and age, sort them by name in ascending lexicographical order (alphabetical order).


Requirements:
Implement the Student class with the necessary attributes and a constructor. 

Implement a custom comparator to sort the list of students according to the specified criteria.

