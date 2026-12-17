# Web Programming - Fall 2026 | Assignment 3

- **Student:** Muhammed Avni Talay
- **Student ID:** 240408022

A University Course Management System built with Node.js demonstrating ES6 Classes, Object Property Descriptors (`Object.defineProperty`), Asynchronous Callbacks (`setTimeout`), and Array Manipulation (`map`, `filter`, `find`, `some`, `reduce`).

## File Organization

- `package.json` — Enables ES Module (`import`/`export`) syntax in Node.js via `"type": "module"`.
- `models.js` — Defines and exports the `Student` class with an immutable `id` property (`writable: false`, `configurable: false`), `addCourse(courseId, grade)`, and `getAverage()`.
- `database.js` — Simulates an asynchronous database query via `fetchStudents(callback)` using a 2-second `setTimeout` delay.
- `analytics.js` — Exports `calculateClassAverage(students, courseId)`, `findTopStudent(students)` (using `.reduce()`), and the higher-order function `filterStudents(students, criteriaFn)`.
- `main.js` — Entry point that fetches raw data, instantiates `Student` objects, verifies `id` immutability, and prints the analytics report.
- `README.md` — Project overview, file organization, and challenges faced.

## How to Run

```bash
node main.js
```

## Challenges Faced

- **Strict mode error when testing immutability:** Because ES Modules run in strict mode, attempting `students[0].id = 999` on a non-writable property throws a `TypeError` and stops execution. Wrapping the assignment in a `try...catch` block allowed the script to confirm that the `id` stayed `1` and continue printing the report.
- **Configuring ES Modules in Node.js:** Adding `"type": "module"` in `package.json` ensured `import`/`export` statements run consistently across Node.js versions without module errors.
- **Handling missing courses and empty arrays:** In `calculateClassAverage`, students are filtered with `find` and `filter` before computing the average, preventing `undefined` errors or division by zero if a course has no enrolled students.
- **Note on sample output values:** Based on the provided dataset, Ali's average is `(90 + 85) / 2 = 87.5` while Zeynep's average is `(70 + 95) / 2 = 82.5`. Therefore, the program accurately outputs Ali as the top student.