# React Job Portal (MERN Stack)

A full-stack job board and recruitment app built with MongoDB, Express, React and Node.js. Employers post jobs and choose from the applicants. Job seekers browse jobs, apply with a cover letter and a resume, and see whether they were shortlisted.

![Home page of the job portal](docs/images/home.png)

## Screenshots

| Browse all jobs | See the details and apply |
| :---: | :---: |
| ![List of all available jobs](docs/images/jobs.png) | ![Job details with the Apply Now button](docs/images/job-details.png) |
| **Post a job** | **Shortlist or reject applicants** |
| ![Form for posting a new job](docs/images/post-job.png) | ![Applications with resumes and the Shortlist and Reject buttons](docs/images/applicants.png) |

The people, jobs and numbers in the pictures are made up.

## Features

**For job seekers**

- Browse all open jobs and read the full details
- Apply with a cover letter and a picture of your resume (PNG, JPEG or WEBP, up to 2 MB)
- Follow every application: pending, shortlisted or rejected
- Delete an application you no longer want

**For employers**

- Post jobs with a category, a location and a fixed salary or a salary range
- Edit or delete your own jobs, or mark them as expired to take them off the list
- Read every application you receive with its cover letter and resume, then shortlist or reject it

**Under the hood**

- Passwords are hashed with bcrypt, and the login token (JWT) is kept in an httpOnly cookie
- The backend checks your login and your role before it changes anything
- Only the employer who posted a job can edit or delete it, and only the employer who received an application can decide on it
- The layout adapts to phones, tablets and desktops

## Built with

| Part | Tools |
| --- | --- |
| Frontend | React 18, Vite, React Router, Axios |
| Backend | Node.js, Express, Mongoose |
| Database | MongoDB |
| Login | JSON Web Tokens, bcrypt |
| Resume upload | Cloudinary |

## Run it on your computer

You need:

- [Node.js](https://nodejs.org) 22 or newer
- A MongoDB database, either [installed on your computer](https://www.mongodb.com/docs/manual/installation/) or in the cloud with [MongoDB Atlas](https://www.mongodb.com/atlas)
- A [Cloudinary](https://cloudinary.com) account for the resume uploads. Everything except applying for a job works without it

1. Download the project and install both parts:

   ```sh
   git clone https://github.com/exclusiveabhi/react-job-portal.git
   cd react-job-portal/backend
   npm install
   cd ../frontend
   npm install
   ```

2. Open `backend/.env` and fill in your own values:

   | Name | Value |
   | --- | --- |
   | `PORT` | `4000`, because the frontend expects this port |
   | `FRONTEND_URL` | `http://localhost:5173` |
   | `DB_URL` | The address of your MongoDB, for example `mongodb://127.0.0.1:27017` |
   | `JWT_SECRET_KEY` | A long random text that only you know |
   | `JWT_EXPIRE` | How long a login stays valid, for example `7d` |
   | `COOKIE_EXPIRE` | How many days the login cookie is kept, for example `7` |
   | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | The three values from your Cloudinary dashboard |

   Git tracks this file. To keep your values out of your commits, run this once in the `backend` folder:

   ```sh
   git update-index --skip-worktree .env
   ```

3. Start the backend in the `backend` folder:

   ```sh
   npm start
   ```

4. Open a second terminal and start the frontend in the `frontend` folder:

   ```sh
   npm run dev
   ```

5. Open http://localhost:5173, register as an employer and post a job. Then log out, register as a job seeker and apply for it.

## API

The backend runs at `http://localhost:4000/api/v1`.

<details>
<summary>All 15 endpoints</summary>

| Request | Who can use it | What it does |
| --- | --- | --- |
| `POST /user/register` | Everyone | Creates an account as a job seeker or an employer |
| `POST /user/login` | Everyone | Logs in |
| `GET /user/logout` | Everyone | Logs out |
| `GET /user/getuser` | Logged-in users | Returns your own account |
| `GET /job/getall` | Everyone | Lists all jobs that have not expired |
| `GET /job/:id` | Logged-in users | Returns one job |
| `POST /job/post` | Employers | Posts a job |
| `GET /job/getmyjobs` | Employers | Lists your own jobs |
| `PUT /job/update/:id` | The employer who posted it | Changes a job |
| `DELETE /job/delete/:id` | The employer who posted it | Deletes a job |
| `POST /application/post` | Job seekers | Sends an application with a resume |
| `GET /application/jobseeker/getall` | Job seekers | Lists the applications you sent |
| `DELETE /application/delete/:id` | The job seeker who sent it | Deletes an application |
| `GET /application/employer/getall` | Employers | Lists the applications you received |
| `PUT /application/status/:id` | The employer who received it | Shortlists or rejects an application |

</details>

## Contributing

Pull requests are welcome, small ones and first ones too. Some ideas to start with:

- Search and filters on the jobs page
- A readable date and salary on the job details page
- Real numbers on the home page, where the counters, categories and companies are sample text
- On phones, the title of the application form is hidden behind the menu bar
- One setting for the backend address, so the app can go online. Nine frontend files use `http://localhost:4000` directly

Fork the repository, create a branch for your change and open a pull request. If something is unclear, ask in an [issue](https://github.com/exclusiveabhi/react-job-portal/issues).

Thank you to [everyone who has contributed so far](https://github.com/exclusiveabhi/react-job-portal/graphs/contributors)!

## Contact

Abhishek Rajput - [GitHub](https://github.com/exclusiveabhi)

If this project helps you, please give it a star ⭐ so that others can find it too.
