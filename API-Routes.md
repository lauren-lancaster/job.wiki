METHOD | ENDPOINT | USAGE | RETURNS
-- | -- | -- | --
GET | `/api/v1/users/:id` | Gets single user | returns single user data 
POST | `/api/v1/users` | Adds a new user to the db | returns the created user 
GET | `/api/v1/users/:id/user_skillset` | Gets a single user's skillset ? returns skillset data
POST | `/api/v1/users/:id/user_skillset` | Adds a new skillset to the db | returns the created skillset
PATCH | `/api/v1/users/:id/user_skillset` | Updates an existing user skillset | STATUS 200
GET | `/api/v1/users/:id/jobs/` | Gets all jobs connected to the user db | returns all jobs connected to the user db
GET | `/api/v1/users/:id/jobs/:id` | Gets one job by id connected to a single user | returns one job
POST | `/api/v1/users/:id/jobs` | Adds a new job to the user db | returns the created job
PATCH | `/api/v1/users/:id/jobs/:id` | Updates one job by id connected to a single user | STATUS 200
DELETE | `/api/v1/users/:id/jobs/:id` | Deletes one job by id connected to a single user | STATUS 200
GET | `/api/v1/users/:id/jobs/:id/job_skillset` | Gets one job's skillset | returns one job's skillset
POST | `/api/v1/users/:id/jobs/:id/job_skillset` | Adds a new job skillset to the job db | returns the created job skillset
PATCH | `/api/v1/users/:id/jobs/:id/job_skillset/:id` | Updates one job's skillset by id| STATUS 200
GET | `/api/v1/users/:id/jobs/:id/apply` | Gets one job's application details | returns one job's application details
POST | `/api/v1/users/:id/jobs/:id/apply` | Adds a job's application details to the job db | returns the created job application details
PATCH | `/api/v1/users/:id/jobs/:id/apply` | Updates one job's application details | STATUS 200
