# `Mocha: A JavaScript Test Framework`

## `Author`: <a href="Akila-Page" style="text-decoration: none;">Akila Nipo</a>


## `Overview`
Mocha is a widely-used JavaScript test framework that runs on Node.js and in the browser. It allows developers to write and execute tests for their applications efficiently, offering a flexible and extensible environment that supports various testing styles and methodologies.

---

## `Key Features of Mocha`

- [**Organized Test Structure**](https://mochajs.org/#wallabyjs) 

- [**Asynchronous Testing**](https://mochajs.org/#delayed-root-suite)

- [**Customizable Assertions**](https://mochajs.org/#assertions) 

- [**Browser Compatibility**](https://mochajs.org/#running-mocha-in-the-browser)

- [**Reporting Options**](https://mochajs.org/#test-duration)  

- [**Lifecycle Hooks**](https://mochajs.org/#hooks)

 ➡️ [**For more, explore Mocha's features here**](https://mochajs.org/#features)

---

## 📋 `Setting Up Mocha  : A Quick Guide`

### 1️⃣ Prerequisites
- **Ensure Node.js is installed** 
---

## 2️⃣ Install Mocha

- ### **`Local installation`**
  ```bash
  npm install mocha

- ### **`Global installation`**
  ```bash
  npm install -g mocha

- ### **`Install as a development dependency`**
  ```bash
   npm install --save-dev mocha
  ```
---

## 3️⃣ Add a Test Script in `package.json`

Open your **`package.json`** file and add the following under **`"scripts"`**:

```json
"scripts": {
  "test": "mocha"
}

```
---

## 4️⃣ Create a Test Directory and Files

I've created a folder named `test/` in the root of my project.

Inside the **`test/`** folder, I have created a test file (e.g., **`syllabusFilter.test.js`**).

---

## 5️⃣ Write a Test for Sample Test Case 
In this step,I've written test cases for the **`fetchCourseData`** function from my **`syllabusFilterController.js`**. Here’s how you to set it up:

🔹 **5.i) `fetchCourseData` method:**
<p align="center">
  <img src="images/JSDoc/JSDoc_logo2.png" alt="check">
</p>

🔹  **5.ii) Import necessary libraries in `test/syllabusFilterController.js`**
<p align="center">
  <img src="images/JSDoc/JSDoc_logo2.png" alt="check">
</p>

🔹  **5.iii) should return an error if department not found:** This test ensures that the **`fetchCourseData`** function correctly returns an error with the message 'Department not found' when an invalid department name is provided.

🔹  **5.iv) should return an error if session not found:** This test verifies that the **`fetchCourseData`** function returns the appropriate error message 'Session not found' when a valid department is given but an invalid session is requested.

🔹  **5.v) should return an error if the exam year does not exist:** This test checks that the **`fetchCourseData`** function responds with the error message 'Exam year not found' when valid department and session parameters are supplied, but the specified exam year does not exist.
<p align="center">
  <img src="images/JSDoc/JSDoc_logo1.png" alt="Image 1" style="width: 30%; display: inline-block;">
  <img src="images/JSDoc/JSDoc_logo2.png" alt="Image 2" style="width: 30%; display: inline-block;">
  <img src="images/JSDoc/JSDoc_logo3.png" alt="Image 3" style="width: 30%; display: inline-block;">
</p>

---


## 6️⃣ **Run Tests**  
Execute the following command to run your tests:

```bash
npx mocha .\syllabusFilter.test.js
```
<p align="center">
  <img src="images/JSDoc/JSDoc_logo2.png" alt="check">
</p>

---

## 7️⃣ **Test Output**

<p align="center">
  <img src="images/JSDoc/JSDoc_logo2.png" alt="check">
</p>

---

## **`Assertions`**

[**Click Here**](https://mochajs.org/#assertions) 

---

## `Mocha Vs Other Unit Testing Tools`

### 📌Mocha vs. Jest

| **Feature**                           | **Mocha**                                                                                 | **Jest**                                                                |
|------------------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| **Flexibility & Customization**    | Modular and allows using custom libraries (Chai, Sinon) for assertions and mocking.                  | More opinionated, with built-in tools for assertions, mocking, etc.                |
| **Integration with Other Tools**   | Easily integrates with various third-party tools and libraries.                                      | Less flexible; optimized for its own ecosystem and tools.                          |
| **Large Projects (Test Coverage)** | Greater configurability for handling large and complex projects.                                     | Simpler, but might lack granular control for large-scale test setups.              |
| **Parallelism & Process Control**  | Fine-grained control over test execution order and environment setup.                                | Runs tests in parallel by default; less flexible for customized test execution.     |
| **Legacy Projects & Ecosystem**    | Better suited for legacy projects with older or non-standard codebases.                              | More modern and suited for newer projects, but less adaptable to legacy setups.     |
| **Browser Testing**                | Easily supports testing in real browser environments.                                                | Typically focused on Node.js, with browser simulation via JSDOM.                   |
| **Reporters & Output Customization**| Large variety of customizable reporters for test results.                                             | Fewer built-in options for customizing test output.                                |
| **Non-Node.js Environments**       | Works well in both Node.js and browser-based environments.                                            | Optimized for Node.js environments, less flexible for non-Node.js contexts.         |


---

### 📌Mocha vs. Cypress

| Feature                          | Mocha                                                   | Cypress                                                |
|----------------------------------|---------------------------------------------------------|-------------------------------------------------------|
| **Focus**                     | Primarily for unit and integration testing.            | Focused on end-to-end testing for web applications.    |
| **Browser Testing**           | Can run tests in both Node.js and browsers.            | Runs tests in the browser and simulates user interactions. |

---

### 📌Mocha vs. Jasmine

| Feature                          | Mocha                                                   | Jasmine                                               |
|----------------------------------|---------------------------------------------------------|-------------------------------------------------------|
| **Flexibility**               | More flexible, allowing different assertion libraries.  | More opinionated with built-in assertions.            |
| **Setup**                     | Simpler to set up.                                     | Can be more complex due to its built-in features.     |

---

## `References`:[Mocha](https://mochajs.org/)


<table style="width:100%; border-collapse: collapse; text-align: left;">
  <thead>
    <tr style="background-color: #4CAF50; color: white;">
      <th style="padding: 10px;">🧑‍💻 Contributor</th>
      <th style="padding: 10px;">📝 Tasks</th>
      <th style="padding: 10px;">📊 Progress</th>
      <th style="padding: 10px;">🔀 Branch</th>
      <th style="padding: 10px;">📌 Status</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color: #f2f2f2;">
      <td style="padding: 10px;">IA (Iffat Ara Sanzida)</td>
      <td style="padding: 10px;">
        ✅ Admin Page <br>
        ✅ View/Add Product Request <br>
        ✅ Documentation, Unit Testing, TDD
      </td>
      <td style="padding: 10px;">
        <div style="position: relative; height: 24px; background-color: #ddd; border-radius: 12px; overflow: hidden;">
          <div style="width: 100%; height: 100%; background-color: #4CAF50;"></div>
        </div>
        <small>100% Complete</small>
      </td>
      <td style="padding: 10px;">`rent_sanzida`</td>
      <td style="padding: 10px;">
        <span style="background-color: #4CAF50; color: white; padding: 5px 10px; border-radius: 12px;">🎯 Completed</span>
      </td>
    </tr>
    <tr>
      <td style="padding: 10px;">JF (Jannat Fardous)</td>
      <td style="padding: 10px;">
        ✅ Payment App <br>
        ✅ Payment Form (Success Message) <br>
        ✅ Unit Testing, TDD, Documentation
      </td>
      <td style="padding: 10px;">
        <div style="position: relative; height: 24px; background-color: #ddd; border-radius: 12px; overflow: hidden;">
          <div style="width: 100%; height: 100%; background-color: #4CAF50;"></div>
        </div>
        <small>100% Complete</small>
      </td>
      <td style="padding: 10px;">`rent_jannat`</td>
     <td style="padding: 10px;">
  <span style="
    background-color: #28a745;  /* Solid green background */
    color: white;
    font-weight: bold;
    padding: 8px 14px;
    border-radius: 15px;
    display: inline-block;
    font-family: Arial, sans-serif;
    text-transform: uppercase;
    letter-spacing: 1px;
  ">
    ✅ Completed
  </span>
</td>

    </tr>

    <tr style="background-color: #f2f2f2;">
      <td style="padding: 10px;">SB (Sumaita Binte)</td>
      <td style="padding: 10px;">
        ✅ Search App <br>
        ✅ Search Bar Added
      </td>
      <td style="padding: 10px;">
        <div style="position: relative; height: 24px; background-color: #ddd; border-radius: 12px; overflow: hidden;">
          <div style="width: 70%; height: 100%; background-color: #FF9800;"></div>
        </div>
        <small>70% Complete</small>
      </td>
      <td style="padding: 10px;">`rent_sumaita`</td>
      <td style="padding: 10px;">
        <span style="background-color: #FF9800; color: white; padding: 5px 10px; border-radius: 12px;">🔄 In Progress</span>
      </td>
    </tr>

    <tr>
      <td style="padding: 10px;">FR (Farida Rahman)</td>
      <td style="padding: 10px;">
        ✅ Delivery App <br>
        ✅ Models Added & Registered
      </td>
      <td style="padding: 10px;">
        <div style="position: relative; height: 24px; background-color: #ddd; border-radius: 12px; overflow: hidden;">
          <div style="width: 100%; height: 100%; background-color: #4CAF50;"></div>
        </div>
        <small>100% Complete</small>
      </td>
      <td style="padding: 10px;">`rent_farida`</td>
      <td style="padding: 10px;">
        <span style="background-color: #4CAF50; color: white; padding: 5px 10px; border-radius: 12px;">🎯 Completed</span>
      </td>
    </tr>

    <tr style="background-color: #f2f2f2;">
      <td style="padding: 10px;">AA (Aariz Ahmed)</td>
      <td style="padding: 10px;">
        ✅ Branch Creation & Cloning Completed <br>
        ⏳ Will Start Development
      </td>
      <td style="padding: 10px;">
        <div style="position: relative; height: 24px; background-color: #ddd; border-radius: 12px; overflow: hidden;">
          <div style="width: 50%; height: 100%; background-color: #607D8B;"></div>
        </div>
        <small>50% Complete</small>
      </td>
      <td style="padding: 10px;">`rent_aariz`</td>
      <td style="padding: 10px;">
        <span style="background-color: #607D8B; color: white; padding: 5px 10px; border-radius: 12px;">⏳ Pending</span>
      </td>
    </tr>
  </tbody>
</table>
---

