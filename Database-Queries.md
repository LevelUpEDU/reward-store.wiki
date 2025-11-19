## Table of Contents

- [Imports](#imports)
- [Common Queries](#common-queries)
  - [Create](#create)
    - [Creating a student](#creating-a-student)
    - [Registering a student](#registering-a-student)
    - [Creating an instructor](#creating-an-instructor)
    - [Creating a course](#creating-a-course)
    - [Creating a quest](#creating-a-quest)
    - [Creating a submission](#creating-a-submission)
  - [Read](#read)
    - [Getting Students](#getting-students)
    - [Getting Instructors](#getting-instructors)
    - [Getting courses](#getting-courses)
    - [Getting Students in a Course](#getting-students-in-a-course)
    - [Getting available quests for a student](#getting-available-quests-for-a-student)
    - [Getting quests](#getting-quests)
    - [Getting submissions](#getting-submissions)
- [Advanced Queries](#advanced-queries)
  - [Verifying A Submission](#verifying-a-submission)

## Imports

Import the queries you need:

```ts
import { 
  createCourse, 
  getStudentPoints, 
  verifySubmission 
} from '@/db'
```
To see which ones are available check the `src/db/queries/` folder and choose the relevant file.

Types can be accessed from `/@types/db` (for annotating return types):

```ts
import type { 
  Student, 
  Instructor, 
  Course, 
  Quest, 
  Submission, 
  Transaction 
} from '@/types/db'
```


## Common Queries

### Create 

Creating a student

```ts
const student = await createStudent('student@school.edu', 'Firstname Lastname')
```

Registering a student. Takes a `student id` (string) and `course id` (number)
```ts
const registration = await registerStudentForCourse('student@school.edu', 1)
```

#### Creating an instructor

```ts
const instructor = await createInstructor('instructor@school.edu', 'Firstname Lastname')
```

#### Creating a course

```ts
const course = await createCourse({
  instructorEmail: 'instructor@school.edu',
  title: 'Course Name',
  description: 'Description of the course',
});
```

#### Creating a quest

```ts
const quest = await createQuest({
  courseId: 1,
  createdBy: 'instructor@school.edu',
  title: 'Example text defining some task to complete',
  points: 100,
  expirationDate: new Date('2025-12-31'), // optional
})
```

#### Creating a submission

Once the student makes a submission, it will be in pending status for the instructor to retrieve.

```ts
const submission = await createSubmission({
  email: 'student@school.edu',
  questId: 5,
})
```

### Read

#### Getting Students

Students can be found by `student email` (string):

```ts
const student = await findStudentByEmail('student@school.edu')
```

#### Getting student points

```ts
const points = await getStudentPoints('student@school.edu')
```

#### Getting Instructors

Instructors can be found by `instructor email` (string):

```ts
const instructor = await findInstructorByEmail('instructor@school.edu')
```

#### Getting courses

Courses can be retrieved by `course id` (number), for an instructor using `instructor email` (string) or for a student by `student email` (string).

```ts
const course = await getCourseById(1)
```

```ts
const courses = await getCoursesByInstructor('instructor@school.edu')
```

```ts
const myCourses = await getStudentCourses('student@school.edu')
```

#### Getting Students in a Course

This can be done by providing the `course id` (number)

```ts
const students = await getStudentsInCourse(1)
```

#### Getting available quests for a student

A student can get all outstanding quests by providing `student email` (string) and `course id` (number):

```ts
const availableQuests = await getQuestsForStudent('student@school.edu', 1)
```

#### Getting quests

Quests can be retrieved by `course id` or `quest id`

```ts
const quests = await getQuestsByCourse(1)
const quest = await getQuestById(5)
```


#### Getting submissions

Submissions can be retrieved by the submission Id, by 'pending' status (waiting for verification) or by student email.

```ts
const submission = await getSubmissionById(10)
const pending = await getPendingSubmissions()
const mySubmissions = await getStudentSubmissions('student@school.edu')
```

## Advanced Queries

#### Verifying A Submission

The instructor needs to first call `getPendingSubmissions()`

```ts
const result = await verifySubmission(
  submission.id,
  'instructor@school.edu',
  true // 'approves' submission
)
```

