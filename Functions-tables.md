## Contents:
1. [Logic.h](#logic)
2. [AdvancedFileOperations.h](#advancedFileOperations)
3. [BasicFileOperations.h](#BasicFileOperations)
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

<a name="advancedFileOperations"></a>
 ## 2. AdvancedFileOperations.h
Name of function and its type | Arguments|Short description | Returned value
------------ | ------------- | ------------- | -------------
void readRecord | std::fstream& file, STUDENT& student | Reads record for student in the file | Returns nothing
void readRecord | std::fstream& file, TEACHER& teacher | Reads record for teacher in the file | Returns nothing
void readRecord | std::fstream& file, DATE& date | Reads record for date in the file | Returns nothing
void readRecord | std::fstream& file, TEAM_MEMBER& member | Reads record for team member in the file | Returns nothing
void readRecord | std::fstream& file, TEAM& member | Reads record for member in the file | Returns nothing
void readRecord | std::fstream& file, SCHOOL& school | Reads record for school in the file | Returns nothing
void readDataBase | std::vector<SCHOOL>& schools | Reads record of school from file | Returns nothing
void saveDataBase | std::vector<SCHOOL>& schools | Saves record of school from file | Returns nothing
void save | std::fstream& file, ROLE role | Saves records for role in file | Returns nothing
void save | std::fstream& file, STUDENT student | Saves records for role in file | Returns nothing
void save | std::fstream& file, TEACHER teacher | Saves records for teacher in file | Returns nothing
void save | std::fstream& file, DATE date | Saves records for date in file | Returns nothing
void save | std::fstream& file, TEAM_MEMBER member | Saves records for team member in file | Returns nothing
void save | std::fstream& file, TEAM team | Saves records for team in file | Returns nothing
void save | std::fstream& file, SCHOOL school | Saves records for school in file | Returns nothing

<a name="BasicFileOperations"></a>
## 3. BasicFileOperations.h

Name of function and its type | Arguments|Short description | Returned value
------------ | ------------- | ------------- | -------------
void saveStr | std::fstream& file, std::string str | Saves variable of type string in file | Returns nothing
void saveBool | std::fstream& file, bool a | Saves variable of type bool in file | Returns nothing
void saveInt | std::fstream& file, int integer | Saves variable of type int in file | Returns nothing
void saveShortInt | std::fstream& file, uint16_t num | Saves variable of type short int in file | Returns nothing
void saveVec | std::fstream& file, std::vector<int> vec | Saves vector of type int in file | Returns nothing
void saveVec | std::fstream& file, std::vector<std::string> vec | Saves vector of type string in file | Returns nothing
void readStr | std::fstream& file, std::string& str | Read variable of type string from file | Returns nothing
void readInt | std::fstream& file, int& num | Read variable of type int from file | Returns nothing
void readShortInt | std::fstream& file, uint16_t& num | Read variable of type short int from file | Returns nothing
void readBool | std::fstream& file, bool& a | Read variable of type bool from file | Returns nothing
void readVec | std::fstream& file, std::vector<std::string>& vec | Read vector of type string from file | Returns nothing
void readVec | std::fstream& file, std::vector<int>& vec | Read vector of type int from file | Returns nothing
