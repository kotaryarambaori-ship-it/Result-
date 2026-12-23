# Student Result Portal

Roll-number based marksheet portal with a password-protected admin area and PostgreSQL storage.

## Features
- Students search using only their roll number.
- Shows student details, subject marks, total, percentage and PASS/FAIL.
- Print marksheet or save it as PDF from the browser.
- Admin can add/update and delete student records.
- Saving an existing roll number updates that record.
- Supports 10th, 12th, B.A. 1, B.A. 2 and B.A. 3.

## Render deployment
1. Create a PostgreSQL database in Render.
2. Create a Web Service from this GitHub repository.
3. Build command: \`npm install\`
4. Start command: \`npm start\`
5. Add environment variables:
   - \`DATABASE_URL\`: Internal Database URL from Render PostgreSQL.
   - \`ADMIN_PASSWORD\`: Set your own strong admin password.
   - \`JWT_SECRET\`: A long random secret string, different from the admin password.
   - \`NODE_ENV\`: \`production\`
6. Deploy. The app creates its students table automatically.

## Add results
Open Admin Login, enter the configured password and add a student. Enter subjects one per line, for example: Hindi, 78, 100. The default pass rule is at least 33% in every subject.

No real student records are included. Admin must enter verified student details and marks before a roll number can return a result. The sample marksheet illustration is only a design preview.
