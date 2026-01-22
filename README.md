## Lab: Testing and Automating API Workflows with GitHub Actions

### Lab Objectives

By the end of this lab, students will be able to:

1. Write **unit tests** for API route functions.
2. Write **integration tests** for API endpoints.
3. Configure **GitHub Actions** to automatically run tests on push and pull requests.

## **Prerequisites**

Students should have:

* Node.js and npm installed
* A basic Express.js API project with existing routes
* Git and GitHub account
* Familiarity with Jest (or another JS testing framework)

---

## **Lab Setup**

1. Clone the starter API repository:

   ```bash
   git clone https://github.com/your-org/express-api-starter.git
   cd express-api-starter
   npm install
   ```
2. Verify the API runs locally:

   ```bash
   npm start
   ```

   API should be accessible at `http://localhost:3000`.

---

## **Lab Steps**

### **Step 1: Writing Unit Tests**

**Objective:** Test the core logic of your API routes without making HTTP requests.

1. Create a `tests` folder in the project root.
2. Create a file `userController.test.js`.
3. Write a unit test for a function that calculates user data, e.g., `calculateUserAge()`.

**Example:**

```javascript
const { calculateUserAge } = require('../controllers/userController');

test('calculateUserAge returns correct age', () => {
  const birthDate = '2000-01-01';
  const age = calculateUserAge(birthDate);
  expect(age).toBeGreaterThan(20);
});
```

4. Run tests locally:

```bash
npm test
```

**Expected Outcome:** Unit test passes, confirming function correctness.

---

### **Step 2: Writing Integration Tests**

**Objective:** Test API endpoints as a whole (including request and response).

1. Install supertest (or similar library) for HTTP testing:

   ```bash
   npm install --save-dev supertest
   ```
2. Create `api.test.js` in `tests` folder.
3. Write an integration test for your `/users` endpoint:

```javascript
const request = require('supertest');
const app = require('../app'); // your Express app

describe('GET /users', () => {
  it('should return a list of users', async () => {
    const response = await request(app).get('/users');
    expect(response.status).toBe(200);
    expect(Array.isArray(response.body)).toBe(true);
  });
});
```

4. Run tests locally to verify they pass:

```bash
npm test
```

---

### **Step 3: Automating Tests with GitHub Actions**

**Objective:** Run tests automatically on every push to GitHub.

1. Create a folder `.github/workflows`.
2. Create a workflow file `test.yml`:

```yaml
name: Run API Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
      - run: npm install
      - run: npm test
```

3. Commit and push your changes to GitHub:

```bash
git add .
git commit -m "Add unit & integration tests with GitHub Actions"
git push
```

4. Go to your repository → **Actions tab** → verify workflow runs and passes.

---

## **Lab Completion Checklist**

* [ ] Unit tests written and passing
* [ ] Integration tests written and passing
* [ ] GitHub Actions workflow created and successfully runs tests

If you want, I can also **create a ready-to-use starter repo structure with example tests and GitHub Actions workflow** so students can start coding immediately.

Do you want me to do that?
