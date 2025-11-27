## Student
| Type  | Endpoint     | Description                              | Remark |
|-------|--------------|------------------------------------------|--------|
| GET   | /student     | Get the student's profile                |   -    |
| GET   | /student/:id | Get the profile of student with given id |   -    |
| PATCH | /student     | Update the student's profile             | use form data |

### PATCH /student
Data Fields:
```go
{
  "first_name":    string,
  "last_name":     string,
  "description":   string[0..4096],
  "is_alum":       string['0', '1', 'true', 'false']
  "gitHub":        string[0..256],
  "linkedin":      string[0..256],
  "facebook":      string[0..256],
  "instragram":    string[0..256],
  "twitter":       string[0..256],
  "profile_image": file,
  "cover_image":   file
}
```

## Company
| Type  | Endpoint      | Description                              | Remark |
|-------|---------------|------------------------------------------|--------|
| GET   | /company      | Get the company's profile                | -      |
| GET   | /company/:id  | Get the profile of company with given id | -      |
| PATCH | /company      | Update the company's profile             | use form data |
| GET   | /company/jobs | Get all jobs belonging to the company    | -      |

### PATCH /company
Data Fields:
```go
{
  "name":           string,
  "website":        string[0..256],
  "location":       string[0..256],
  "contact_email":  string[0..100],
  "contact_number": string[0..20],
  "description":    string[0..4096],
  "profile_image":  file,
  "cover_image":    file
}
```

## Job
| Type   | Endpoint   | Description                                                                                                     | Remark |
|--------|------------|-----------------------------------------------------------------------------------------------------------------|--------|
| GET    | /job       | Get all visible approved job postings                                                                           | -      |
| GET    | /job/:id   | Get the job posting with the given id, applicants of the job is returned if the user is the job posting's owner | -      |
| POST   | /job       | Create a job posting                                                                                            | -      |
| PATCH  | /job/:id   | Update the job posting with the given id                                                                        | -      |
| DELETE | /job/:id   | Delete the job posting with the given id                                                                        | -      |
| POST   | /job/apply | Create a job application                                                                                        | use form data |
| DELETE | /job/application/:id   | Delete the job application with the given id                                      |   |

### GET /job
Query Parameters:
```
location:          string
job_type:          string
employment_status: string
min_salary:        uint
max_salary:        uint
min_experience:    uint
max_experience:    uint
keyword:           string
limit:             uint
offset:            uint
```

### POST /job
Data Fields:
```go
{
  "title":              string[0..256],
  "location":           string[0..256],
  "job_type":           string['Software & Application Development', 'Data & AI', 'Cloud & Infrastructure', 'Cybersecurity', 'Product & Design', 'Testing & Quality', 'Hardware & Electronics', 'Management & Leadership', 'IT Support & Operations'],
  "employment_status":  string['part-time', 'full-time', 'contract', 'internship'],
  "min_salary":         uint,
  "max_salary":         uint,
  "min_experience":     uint,
  "max_experience":     uint,
  "description":        string[0..10240]
  "recaptcha_response": string
}

```

### PATCH /job/:id
Data Fields:
```go
{
  "title":              string[0..256],
  "location":           string[0..256],
  "job_type":           string['Software & Application Development', 'Data & AI', 'Cloud & Infrastructure', 'Cybersecurity', 'Product & Design', 'Testing & Quality', 'Hardware & Electronics', 'Management & Leadership', 'IT Support & Operations'],
  "employment_status":  string['part-time', 'full-time', 'contract', 'internship'],
  "min_salary":         uint,
  "max_salary":         uint,
  "min_experience":     uint,
  "max_experience":     uint,
  "description":        string[0..10240]
  "visibility":         bool
}
```

### POST /job/apply
Data Fields:
```go
{
  "job_id":             uint,
  "file":               file,
  "recaptcha_response": string
}
```

## File
| Type | Endpoint       | Description         | Remark |
|------|----------------|---------------------|--------|
| GET  | /file/:uuid    | Get the file with given uuid | - |

## Authentication
| Type | Endpoint       | Description         | Remark |
|------|----------------|---------------------|--------|
| POST | /auth/register/student | Register a student account | use form data |
| POST | /auth/register/company | Register a company account | -      |
| POST | /auth/login    | Login               | -      |

### POST /auth/register/student
Data Fields:
``` go
{
  "email":              string,
  "password":           string,
  "first_name":         string,
  "last_name":          string,
  "is_alum":            string['0', '1', 'false', 'true'],
  "transcript":         file,
  "recaptcha_response": string
}
```

### POST /auth/register/student
Data Fields:
``` go
{
  "email":              string,
  "password":           string,
  "name":               string,
  "location":           string,
  "contact_email":      string,
  "contact_number":     string,
  "recaptcha_response": string
}
```

### POST auth/login
Data Fields:
``` go
{
  "email":     string,
  "password":  string,
}
```

## Admin
| Type | Endpoint       | Description         | Remark |
|------|----------------|---------------------|--------|
| PATCH | /admin/review-company/:id | review a company | - |
| PATCH | /admin/review-student/:id | review a student | - |
| PATCH | /admin/review-job/:id | review a job | - |
| GET | /admin/companies | get all pending companies | - |
| GET | /admin/students| get all pending students | - |
| GET | /admin/jobs| get all pending jobs| - |

### PATCH /admin/review-*anything*
Data Fields:
``` go
{
  "approved": bool,
}
```