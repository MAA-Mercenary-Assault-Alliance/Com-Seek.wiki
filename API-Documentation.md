## Student
| Type  | Endpoint     | Description                              |
|-------|--------------|------------------------------------------|
| GET   | /student     | Get the student's profile                |
| GET   | /student/:id | Get the profile of student with given id |
| PATCH | /student     | Update the student's profile             |

### PATCH /student
Data Fields:
```go
{
  "first_name":  string,
  "last_name":   string,
  "description": string[0..4096],
  "is_alum":     bool,
  "gitHub":      string[0..256],
  "linkedin":    string[0..256],
  "facebook":    string[0..256],
  "instragram":  string[0..256],
  "twitter":     string[0..256],
}
```

## Company
| Type  | Endpoint     | Description                              |
|-------|--------------|------------------------------------------|
| GET   | /company     | Get the company's profile                |
| GET   | /company/:id | Get the profile of company with given id |
| PATCH | /company     | Update the company's profile             |

### PATCH /company
Data Fields:
```go
{
  "name":           string,
  "website":        string[0..256],
  "location":       string[0..256],
  "contact_email":  string[0..100],
  "contact_number": string[0..20],
  "description":    string[0..4096]
}
```

## Job
| Type   | Endpoint | Description                              |
|--------|----------|------------------------------------------|
| GET    | /job     | Get all job postings                     |
| GET    | /job/:id | Get the job posting with the given id    |
| POST   | /job     | Create a job posting                     |
| PATCH  | /job/:id | Update the job posting with the given id |
| DELETE | /job/:id | Delete the job posting with the given id |

### POST /job
Data Fields:
```go
{
  "title":              string[0..256],
  "location":           string[0..256],
  "job_type":           string['Software & Application Development', 'Data & AI', 'Cloud & Infrastructure', 'Cybersecurity', 'Product & Design', 'Testing & Quality', 'Hardware & Electronics', 'Management & Leadership', 'IT Support & Operations'],
  "employment_status":  string['part-time', 'full-time', 'contract', 'internship'],
  "salary":             uint,
  "description":        string[0..10240]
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
  "salary":             uint,
  "description":        string[0..10240]
}
```

## Authentication
| Type | Endpoint       | Description         |
|------|----------------|---------------------|
| POST | /auth/register | Register an account |
| POST | /auth/login    | Login               |