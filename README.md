# FSD Lab Programs

Full Stack Development lab: 15 programs (1–16, without 7), each with the shortest working code.

## All Questions

1. **Registration Form with Validation** — Design a registration form containing: Username, Email, Mobile Number, Password, Confirm Password, Branch Selection (dropdown), Upload Profile Picture, Register and Reset buttons. Write a JavaScript program that validates: (i) Username must be at least 6 characters, (ii) Email must follow correct format, (iii) Mobile number must contain exactly 10 digits, (iv) Password must include letters and numbers, (v) Confirm Password must match, (vi) Error messages should appear next to each field. After successful validation, display the user details in a formatted card using DOM elements.

2. **DOM Manipulation** — Create an HTML page with a list of items, a few buttons and some paragraphs. Write JavaScript to: (a) Change the background color of an element by its id. (b) Change the text color of all list items (`<li>`) to blue. (c) Change the text of all buttons to "Clicked!" when clicked. (d) Increase the font size of all paragraphs. (e) Select the first element with a specific class and change its text.

3. **Event Handling** — Write a JavaScript program that demonstrates how to handle events from different HTML elements. The program should: (1) Trigger an alert when the user clicks anywhere on the body of the page. (2) Change the text of a button when it is clicked and display a success message below the button. (3) Dynamically update a paragraph with the text entered in a text box as the user types. (4) Display a password strength message (weak, medium, or strong) based on the length of the entered password, updating the message as the user types. Ensure that the program uses appropriate event handlers for each element and explains the purpose of each event handler in the program.

4. **React Class Component Lifecycle** — Demonstrate all the methods of mounting and updating phase of React class Component by changing the city name from "Mysore" to "Bangalore" after 2 seconds and display the same.

5. **React Error Boundaries** — Illustrate a React program to implement error boundaries to find (1) Division by zero error. (2) Array index out of bound.

6. **React Functional Component (useState & useEffect)** — Implement a React functional component that: (1) Accepts an age prop and displays it inside a heading (`<h1>`). (2) Includes an input field and a button that allows the user to update the age in the heading using a state variable (utilizing useState & useEffect).

8. **Console Input to File** — Write a Node.js program to read input from the console and store it in a file using file server module.

9. **Custom Modules** — Apply the concept of custom modules in Node.js. (1) Create a custom module fileOperations.js with functions to read a file, write to a file and append data to a file. (2) Use this module in another file app.js to demonstrate its functionality by performing file operations.

10. **EventEmitter** — Illustrate how to add an event listener, emit an event to trigger the listener and then remove the event listener in Node.js.

11. **Web Page Events** — Build a webpage that handles events: onclick, onmouseover, onkeyup, onfocus.

12. **MongoDB Native Driver** — Develop a Node.js program using the MongoDB native driver to accomplish the following: (1) Read a list of employee records from a file named employees.json. (2) Connect to a MongoDB database CompanyDB and insert the records into a collection called employees. (3) Update the record of the employee with empId = 101 by changing the value of the designation field. (4) Retrieve all employee records and write them into a file named updated_employees.json. (5) Display a message confirming that the export process has been successfully completed.

13. **Express.js CRUD API** — Develop an Express.js API for Teacher Records that performs CRUD operations: (i) Add routes to create, fetch all, fetch by ID, update, and delete teacher details. (ii) Ensure JSON data is parsed using middleware and invalid requests return error messages. (iii) Include fields: name, department, experience, and email. Return meaningful success messages for each action.

14. **MongoDB Operations** — Demonstrate the following MongoDB operations: (1) Write a script to create a new database named CollegeDB and a collection named students. (2) Insert three documents into the students collection with fields name, age, sem, usn and grade. (3) Insert multiple documents into a collection named courses with fields courseName, courseCode, and credits. (4) Write queries to retrieve all documents from the students collection. (5) Retrieve all documents where the age is greater than 18. (6) Write a query to find all students with a grade of "A". (7) Write a query to find all courses with credits greater than or equal to 3.

15. **Mongo Shell Script (Export / Import)** — Demonstrate the following operations using Mongo shell script: (1) Switch to the WorkDB database. (2) Create a teachers collection. (3) Insert documents with fields name, subject and experience. (4) Use the Mongo shell to export the students collection to a JSON file. (5) Import the JSON file back into a new collection named studentsBackup.

16. **MongoDB Aggregation** — Write a MongoDB aggregation query for the following to analyse an employees collection with an example for each: (1) Group the employees by their department and calculate the total number of employees in each department. (2) The average salary of employees in each department. (3) Sort the aggregated results by the total number of employees in descending order. (4) Example data in the employees collection.

---

## How to Run

| Programs | Run with |
|---|---|
| 1, 2, 3, 11 | Open `index.html` in a browser |
| 4, 5, 6 | `npm create vite@latest app -- --template react`, replace `index.html`, `vite.config.js` and `src/main.jsx` with the setup files below, put the program files in `src/`, then `npm install` and `npm run dev` |
| 8, 9, 10 | `node app.js` |
| 12 | `npm install mongodb`, then `node app.js` (MongoDB server must be running) |
| 13 | `npm install express`, then `node server.js` (test with Postman or curl on port 3000) |
| 14, 15, 16 | `mongosh script.js` (run 14 before 15) |

React setup files (same for programs 4, 5 and 6):

**`index.html`**

```html
<!DOCTYPE html>
<html>
<body>
<div id="root"></div>
<script type="module" src="/src/main.jsx"></script>
</body>
</html>

```

**`main.jsx`**

```jsx
import { createRoot } from 'react-dom/client';
import App from './App';
createRoot(document.getElementById('root')).render(<App />);

```

**`vite.config.js`**

```js
import react from '@vitejs/plugin-react';
export default { plugins: [react()] };

```

---

## Program 1 — Registration Form with Validation

> Design a registration form containing: Username, Email, Mobile Number, Password, Confirm Password, Branch Selection (dropdown), Upload Profile Picture, Register and Reset buttons. Write a JavaScript program that validates: (i) Username must be at least 6 characters, (ii) Email must follow correct format, (iii) Mobile number must contain exactly 10 digits, (iv) Password must include letters and numbers, (v) Confirm Password must match, (vi) Error messages should appear next to each field. After successful validation, display the user details in a formatted card using DOM elements.

**`index.html`**

```html
<!DOCTYPE html>
<html>
<head><title>Registration</title><link rel="stylesheet" href="style.css"></head>
<body>
<form id="f">
  Username <input id="user"><span></span><br>
  Email <input id="email"><span></span><br>
  Mobile <input id="mob"><span></span><br>
  Password <input type="password" id="pass"><span></span><br>
  Confirm Password <input type="password" id="cpass"><span></span><br>
  Branch <select id="branch"><option>CSE</option><option>ISE</option><option>ECE</option></select><br>
  Profile Picture <input type="file" id="pic" accept="image/*"><br>
  <button>Register</button> <button type="reset">Reset</button>
</form>
<div id="card"></div>
<script src="script.js"></script>
</body>
</html>

```

**`style.css`**

```css
span{color:red}
#card{border:1px solid #999;border-radius:8px;padding:10px;width:250px;margin-top:10px}
#card:empty{display:none}
#card img{width:80px}

```

**`script.js`**

```js
f.onsubmit = e => {
  e.preventDefault();
  const checks = [
    [user, user.value.length >= 6, 'Min 6 characters'],
    [email, /^\S+@\S+\.\S+$/.test(email.value), 'Invalid email'],
    [mob, /^\d{10}$/.test(mob.value), 'Must be 10 digits'],
    [pass, /[a-z]/i.test(pass.value) && /\d/.test(pass.value), 'Need letters and numbers'],
    [cpass, cpass.value == pass.value, 'Passwords do not match']
  ];
  let ok = true;
  for (const [el, valid, msg] of checks) {
    el.nextElementSibling.textContent = valid ? '' : msg;
    if (!valid) ok = false;
  }
  if (ok) card.innerHTML = `
    ${pic.files[0] ? `<img src="${URL.createObjectURL(pic.files[0])}">` : ''}
    <h3>${user.value}</h3>
    <p>Email: ${email.value}</p>
    <p>Mobile: ${mob.value}</p>
    <p>Branch: ${branch.value}</p>`;
};

```

---

## Program 2 — DOM Manipulation

> Create an HTML page with a list of items, a few buttons and some paragraphs. Write JavaScript to: (a) Change the background color of an element by its id. (b) Change the text color of all list items (`<li>`) to blue. (c) Change the text of all buttons to "Clicked!" when clicked. (d) Increase the font size of all paragraphs. (e) Select the first element with a specific class and change its text.

**`index.html`**

```html
<!DOCTYPE html>
<html>
<head><title>DOM</title><link rel="stylesheet" href="style.css"></head>
<body>
<div id="box">Box</div>
<ul><li>Apple</li><li>Banana</li><li>Mango</li></ul>
<p class="note">Paragraph 1</p>
<p class="note">Paragraph 2</p>
<button>Button 1</button> <button>Button 2</button>
<script src="script.js"></script>
</body>
</html>

```

**`script.js`**

```js
box.style.background = 'yellow';                                                               // a
document.querySelectorAll('li').forEach(li => li.style.color = 'blue');                        // b
document.querySelectorAll('button').forEach(b => b.onclick = () => b.textContent = 'Clicked!'); // c
document.querySelectorAll('p').forEach(p => p.style.fontSize = '24px');                        // d
document.querySelector('.note').textContent = 'First .note changed';                           // e

```

---

## Program 3 — Event Handling

> Write a JavaScript program that demonstrates how to handle events from different HTML elements. The program should: (1) Trigger an alert when the user clicks anywhere on the body of the page. (2) Change the text of a button when it is clicked and display a success message below the button. (3) Dynamically update a paragraph with the text entered in a text box as the user types. (4) Display a password strength message (weak, medium, or strong) based on the length of the entered password, updating the message as the user types. Ensure that the program uses appropriate event handlers for each element and explains the purpose of each event handler in the program.

**`index.html`**

```html
<!DOCTYPE html>
<html>
<head><title>Events</title><link rel="stylesheet" href="style.css"></head>
<body>
<button id="btn">Click me</button><p id="msg"></p>
<input id="txt" placeholder="Type here"><p id="out"></p>
<input type="password" id="pw" placeholder="Password"><p id="str"></p>
<script src="script.js"></script>
</body>
</html>

```

**`style.css`**

```css
body{font-family:sans-serif;min-height:100vh}

```

**`script.js`**

```js
// 1. click: alert when anywhere on the body is clicked
document.body.onclick = (e) => {
  if (['LABEL', 'INPUT', 'BUTTON'].includes(e.target.tagName)) return;
  alert('Body clicked');
};

// 2. click: change the button text and show a success message
btn.onclick = () => { btn.textContent = 'Clicked!'; msg.textContent = 'Success!'; };

// 3. input: copy the text box into the paragraph as the user types
txt.oninput = () => out.textContent = txt.value;

// 4. input: show password strength from its length as the user types
pw.oninput = () => {
  const n = pw.value.length;
  str.textContent = n < 6 ? 'Weak' : n < 10 ? 'Medium' : 'Strong';
};

```

---

## Program 4 — React Class Component Lifecycle

> Demonstrate all the methods of mounting and updating phase of React class Component by changing the city name from "Mysore" to "Bangalore" after 2 seconds and display the same.

**`App.jsx`**

```jsx
import City from './City';
export default () => <City />;

```

**`City.jsx`**

```jsx
import { Component } from 'react';

export default class City extends Component {
  constructor(props) { super(props); this.state = { city: 'Mysore' }; console.log('constructor'); }
  static getDerivedStateFromProps() { console.log('getDerivedStateFromProps'); return null; }
  componentDidMount() { console.log('componentDidMount'); setTimeout(() => this.setState({ city: 'Bangalore' }), 2000); }
  shouldComponentUpdate() { console.log('shouldComponentUpdate'); return true; }
  getSnapshotBeforeUpdate() { console.log('getSnapshotBeforeUpdate'); return null; }
  componentDidUpdate() { console.log('componentDidUpdate'); }
  render() { console.log('render'); return <h1>City: {this.state.city}</h1>; }
}

```

---

## Program 5 — React Error Boundaries

> Illustrate a React program to implement error boundaries to find (1) Division by zero error. (2) Array index out of bound.

**`App.jsx`**

```jsx
import ErrorBoundary from './ErrorBoundary';
import DivisionByZero from './DivisionByZero';
import ArrayOutOfBound from './ArrayOutOfBound';

export default () => (
  <>
    <ErrorBoundary><DivisionByZero /></ErrorBoundary>
    <ErrorBoundary><ArrayOutOfBound /></ErrorBoundary>
  </>
);

```

**`ErrorBoundary.jsx`**

```jsx
import React, { Component } from 'react'

export class ErrorBoundary extends Component {
  render() {
    return (
      <div>
        
      </div>
    )
  }
}

export default ErrorBoundary

```

**`DivisionByZero.jsx`**

```jsx
export default function DivisionByZero() {
  const a = 10, b = 0;
  if (b === 0) throw new Error('Division by zero');
  return <p>{a / b}</p>;
}

```

**`ArrayOutOfBound.jsx`**

```jsx
export default function ArrayOutOfBound() {
  const arr = [1, 2, 3], i = 5;
  if (i >= arr.length) throw new Error('Array index out of bound');
  return <p>{arr[i]}</p>;
}

```

---

## Program 6 — React Functional Component (useState & useEffect)

> Implement a React functional component that: (1) Accepts an age prop and displays it inside a heading (`<h1>`). (2) Includes an input field and a button that allows the user to update the age in the heading using a state variable (utilizing useState & useEffect).

**`App.jsx`**

```jsx
import Age from './Age';
export default () => <Age age={20} />;

```

**`Age.jsx`**

```jsx
import { useState, useEffect } from 'react';

export default function Age({ age }) {
  const [a, setA] = useState(age);
  const [input, setInput] = useState('');
  useEffect(() => console.log('Age updated to', a), [a]);
  return (
    <>
      <h1>Age: {a}</h1>
      <input value={input} onChange={e => setInput(e.target.value)} />
      <button onClick={() => setA(input)}>Update</button>
    </>
  );
}
a
```

---

## Program 8 — Console Input to File

> Write a Node.js program to read input from the console and store it in a file using file server module.

**`app.js`**

```js
const readline = require('readline');
const fs = require('fs');
const rl = readline.createInterface({
input: process.stdin,
output: process.stdout
 });
rl.question("Enter the text to be saved" , (answer) => {
  fs.writeFile("data.txt",answer,(err)=>{if (err) throw err;
    console.log("Data has been saved");
    rl.close();
  })
    

})
```

---

## Program 9 — Custom Modules

> Apply the concept of custom modules in Node.js. (1) Create a custom module fileOperations.js with functions to read a file, write to a file and append data to a file. (2) Use this module in another file app.js to demonstrate its functionality by performing file operations.

**`fileOperations.js`**

```js
const fs= require("fs");
const readfile= (name) => fs.readFileSync(name,"utf8");
const writefile = (name,d) => fs.writeFileSync(name,d);
const appendfile = (name,d)=> fs.appendFileSync(name,d);

module.exports={readfile,writefile,appendfile};
```

**`app.js`**

```js
const fo = require("./fileOperations");
fo.writefile("data.txt","This is the prep for FSD lab examination\n");
fo.appendfile("data.txt","Appended text");

fo.readfile("data.txt");
```

---

## Program 10 — EventEmitter

> Illustrate how to add an event listener, emit an event to trigger the listener and then remove the event listener in Node.js.

**`app.js`**

```js
const EventEmitter = require("events");
const  emitter = new EventEmitter();

function greeting(){
    console.log("Hey Everyone")
}

emitter.on("greetevent", greeting);
emitter.emit("greetevent");

emitter.removeListener("greetevent", greeting);
emitter.emit("greetevent");
console.log("Listeners are removed");
```

---

## Program 11 — Web Page Events

> Build a webpage that handles events: onclick, onmouseover, onkeyup, onfocus.

**`index.html`**

```html
<!DOCTYPE html>
<html>
<head><title>Web Events</title><link rel="stylesheet" href="style.css"></head>
<body>
<button id="btn">Click me</button>
<div id="box">Hover over me</div>
<input id="txt" placeholder="Type here">
<input id="fx" placeholder="Focus me">
<p id="out"></p>
<script src="script.js"></script>
</body>
</html>

```

**`style.css`**

```css
#box{padding:20px;border:1px solid #999;margin:10px 0}

```

**`script.js`**

```js
btn.onclick = () => out.textContent = 'Button clicked';
box.onmouseover = () => box.style.background = 'yellow';
txt.onkeyup = () => out.textContent = 'You typed: ' + txt.value;
fx.onfocus = () => fx.style.background = 'lightblue';

```

---

## Program 12 — MongoDB Native Driver

> Develop a Node.js program using the MongoDB native driver to accomplish the following: (1) Read a list of employee records from a file named employees.json. (2) Connect to a MongoDB database CompanyDB and insert the records into a collection called employees. (3) Update the record of the employee with empId = 101 by changing the value of the designation field. (4) Retrieve all employee records and write them into a file named updated_employees.json. (5) Display a message confirming that the export process has been successfully completed.

**`employees.json`**

```json
[
  { "empId": 101, "name": "Asha", "designation": "Web Developer" },
  { "empId": 102, "name": "Ravi", "designation": "ML Engineer" }
]

```

**`app.js`**

```js
const { MongoClient } = require('mongodb');
const fs = require('fs');

(async () => {
  const client = await MongoClient.connect('mongodb://127.0.0.1:27017');
  const col = client.db('CompanyDB').collection('employees');
  await col.deleteMany({}); // clear old runs so records aren't duplicated
  await col.insertMany(JSON.parse(fs.readFileSync('employees.json')));
  await col.updateOne({ empId: 101 }, { $set: { designation: 'Senior Developer' } });
  const all = await col.find({}, { projection: { _id: 0 } }).toArray();
  fs.writeFileSync('updated_employees.json', JSON.stringify(all, null, 2));
  console.log('Export completed successfully');
  await client.close();
})();

```

---

## Program 13 — Express.js CRUD API

> Develop an Express.js API for Teacher Records that performs CRUD operations: (i) Add routes to create, fetch all, fetch by ID, update, and delete teacher details. (ii) Ensure JSON data is parsed using middleware and invalid requests return error messages. (iii) Include fields: name, department, experience, and email. Return meaningful success messages for each action.

**`server.js`**

```js
const express = require('express');
const app = express();
app.use(express.json());

let teachers = [], nextId = 1;
const find = id => teachers.find(t => t.id == id);
const notFound = res => res.status(404).json({ error: 'Teacher not found' });

app.post('/teachers', (req, res) => {
  const { name, department, experience, email } = req.body;
  if (!name || !department || experience == null || !email)
    return res.status(400).json({ error: 'name, department, experience and email are required' });
  const t = { id: nextId++, name, department, experience, email };
  teachers.push(t);
  res.status(201).json({ message: 'Teacher created', teacher: t });
});

app.get('/teachers', (req, res) => res.json(teachers));

app.get('/teachers/:id', (req, res) => {
  const t = find(req.params.id);
  t ? res.json(t) : notFound(res);
});

app.put('/teachers/:id', (req, res) => {
  const t = find(req.params.id);
  if (!t) return notFound(res);
  Object.assign(t, req.body, { id: t.id });
  res.json({ message: 'Teacher updated', teacher: t });
});

app.delete('/teachers/:id', (req, res) => {
  if (!find(req.params.id)) return notFound(res);
  teachers = teachers.filter(t => t.id != req.params.id);
  res.json({ message: 'Teacher deleted' });
});

app.use((err, req, res, next) => res.status(400).json({ error: 'Invalid JSON' }));

app.listen(3000, () => console.log('Server running on http://localhost:3000'));

```

---

## Program 14 — MongoDB Operations

> Demonstrate the following MongoDB operations: (1) Write a script to create a new database named CollegeDB and a collection named students. (2) Insert three documents into the students collection with fields name, age, sem, usn and grade. (3) Insert multiple documents into a collection named courses with fields courseName, courseCode, and credits. (4) Write queries to retrieve all documents from the students collection. (5) Retrieve all documents where the age is greater than 18. (6) Write a query to find all students with a grade of "A". (7) Write a query to find all courses with credits greater than or equal to 3.

**`script.js`**

```js
// Run: mongosh script.js
db = db.getSiblingDB('CollegeDB');   // 1. create/switch to CollegeDB
db.dropDatabase();                   // start fresh on every run
db.createCollection('students');     // 1. students collection

db.students.insertMany([             // 2. three students
  { name: 'Asha', age: 20, sem: 5, usn: '4NI23CS001', grade: 'A' },
  { name: 'Ravi', age: 18, sem: 3, usn: '4NI24CS002', grade: 'B' },
  { name: 'Kiran', age: 21, sem: 7, usn: '4NI22CS003', grade: 'A' }
]);

db.courses.insertMany([              // 3. multiple courses
  { courseName: 'Full Stack Development', courseCode: 'CS51', credits: 4 },
  { courseName: 'Operating Systems', courseCode: 'CS52', credits: 3 },
  { courseName: 'Environmental Studies', courseCode: 'HS53', credits: 1 }
]);

print('4. All students');            printjson(db.students.find().toArray());
print('5. Age > 18');                printjson(db.students.find({ age: { $gt: 18 } }).toArray());
print('6. Grade A');                 printjson(db.students.find({ grade: 'A' }).toArray());
print('7. Courses with credits >= 3'); printjson(db.courses.find({ credits: { $gte: 3 } }).toArray());

```

---

## Program 15 — Mongo Shell Script (Export / Import)

> Demonstrate the following operations using Mongo shell script: (1) Switch to the WorkDB database. (2) Create a teachers collection. (3) Insert documents with fields name, subject and experience. (4) Use the Mongo shell to export the students collection to a JSON file. (5) Import the JSON file back into a new collection named studentsBackup.

**`script.js`**

```js
// Run program 14 first (it creates CollegeDB.students). Then: mongosh script.js
const fs = require('fs');

db = db.getSiblingDB('WorkDB');      // 1. switch to WorkDB
db.dropDatabase();                   // start fresh on every run
db.createCollection('teachers');     // 2. teachers collection

db.teachers.insertMany([             // 3. insert teachers
  { name: 'Dr. Rao', subject: 'DBMS', experience: 12 },
  { name: 'Ms. Priya', subject: 'Java', experience: 5 }
]);

// 4. export CollegeDB.students to students.json
const students = db.getSiblingDB('CollegeDB').students.find().toArray();
fs.writeFileSync('students.json', EJSON.stringify(students, null, 2));
print('Exported students.json');

// 5. import students.json into a new collection studentsBackup
db.studentsBackup.insertMany(EJSON.parse(fs.readFileSync('students.json', 'utf8')));
print('studentsBackup:'); printjson(db.studentsBackup.find().toArray());

// Same export/import with the MongoDB command-line tools (run in Terminal, not mongosh):
//   mongoexport --db=CollegeDB --collection=students --out=students.json --jsonArray
//   mongoimport --db=WorkDB --collection=studentsBackup --file=students.json --jsonArray

```

---

## Program 16 — MongoDB Aggregation

> Write a MongoDB aggregation query for the following to analyse an employees collection with an example for each: (1) Group the employees by their department and calculate the total number of employees in each department. (2) The average salary of employees in each department. (3) Sort the aggregated results by the total number of employees in descending order. (4) Example data in the employees collection.

**`script.js`**

```js
// Run: mongosh script.js
db = db.getSiblingDB('EmployeeDB');
db.employees.drop();                 // start fresh on every run

db.employees.insertMany([            // 4. example data
  { name: 'Asha', department: 'IT', salary: 60000 },
  { name: 'Ravi', department: 'IT', salary: 50000 },
  { name: 'Sara', department: 'IT', salary: 70000 },
  { name: 'Meena', department: 'Sales', salary: 45000 },
  { name: 'John', department: 'Sales', salary: 35000 },
  { name: 'Kiran', department: 'HR', salary: 40000 }
]);

printjson(db.employees.aggregate([
  { $group: {
      _id: '$department',
      totalEmployees: { $sum: 1 },        // 1. employees per department
      avgSalary: { $avg: '$salary' }      // 2. average salary per department
  } },
  { $sort: { totalEmployees: -1 } }       // 3. sort by count, descending

]).toArray());


```

---

