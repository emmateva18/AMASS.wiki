## Contents:
1. [Logic.h](#logic)
2. [Functions overview](#funoverview)
3. [Quality Assurance and Testing](#qatesting)
4. [Blockschemes](#blockschemes)
***
<a name="logic"></a>
## 1. Logic.h
Name of function and its type | Arguments|Short description | Returned value
------------ | ------------- | ------------- | -------------
void init | vector<SCHOOL>& schools | Initializing data in the vector schools of type SCHOOL | Returns nothing
void createStudent | SCHOOL& school, STUDENT student | Creates student in school | Returns nothing
void createTeacher | SCHOOL& school, TEACHER teacher | Creates teacher in school | Returns nothing
void createTeam | SCHOOL& school, TEAM team | Creates team in school | Returns nothing
void createSchool | vector<SCHOOL>& schools, SCHOOL school | Creates school | Returns nothing
void createTeamIdInTeacher | TEACHER& teacher, int teamId | Creates teamId in teacher | Returns nothing
void deleteStudent | SCHOOL& school, int studentId | Deletes student from school by studentId | Returns nothing
void deleteTeacher | SCHOOL& school, int teacherId | Deletes teacher from school by teacherId | Returns nothing
void deleteRoles | SCHOOL& school, int teamId | Deletes role from school by teamId | Returns nothing
void deleteSchool | vector<SCHOOL>& schools, int schoolId | Deletes school by schoolId | Returns nothing
void deleteTeam | SCHOOL& school, int teamId | Deletes team from school by teamId | Returns nothing
void deleteTeamIdInTeacher | TEACHER& teacher, int teamIdIndex | Deletes teamId from teacher by teamIdIndex | Returns nothing
void updateStudentFirstName | STUDENT& student, string newFirstName | Updates students' first name | Returns nothing
void updateStudentMiddleName | STUDENT& student, string newMiddleName | Updates students' middle name | Returns nothing
void updateStudentSurname | STUDENT& student, string newSurname | Updates students' surname | Returns nothing
void updateStudentGrade | STUDENT& student, string newGrade | Updates students' grade | Returns nothing
void updateStudentEmail | STUDENT& student, string newEmail | Updates students' email | Returns nothing
void updateTeacherFirstName | TEACHER& teacher, string newFirstName | Updates teachers' first name | Returns nothing
void updateTeacherMiddleName | TEACHER& teacher, string newMiddleName | Updates teachers' middle name | Returns nothing
void updateTeacherSurname | TEACHER& teacher, string newSurname | Updates teachers' surname | Returns nothing
void updateTeacherEmail | TEACHER& teacher, string newEmail | Updates teachers' email | Returns nothing
void updateTeamIdInTeacher | TEACHER& teacher, int teamIdIndex, int newId | Updates teachers' teamId | Returns nothing
void updateTeamName | TEAM& team, string newName | Updates teams' name | Returns nothing
void updateTeamDesc | TEAM& team, string newDesc | Updates teams' description | Returns nothing
void updateTeamDayOfSetUp | TEAM& team, int newDay | Updates teams' day of set up | Returns nothing
void updateTeamMonthOfSetUp | TEAM& team, int newMonth | Updates teams' month of set up | Returns nothing
void updateTeamYearOfSetUp | TEAM& team, int newYear | Updates teams' year of set up | Returns nothing
void updateTeamStatus | TEAM& team, STATUS newStatus | Updates teams' status | Returns nothing
void updateSchoolName | SCHOOL& school, string newName | Updates schools' name | Returns nothing
void updateSchoolCity | SCHOOL& school, string newCity | Updates schools' city | Returns nothing
void updateSchoolAdress | SCHOOL& school, string newAddress | Updates schools' address | Returns nothing
