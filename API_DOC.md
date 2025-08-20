# University REST API — Docs (Day 11–12)

**Base URL:** `http://localhost:8087/uni`  
**Format:** JSON only (`Accept: application/json`)  
**Auth:** None (dev)

---

## Resources
- **Student**: `/student`
- **Course**: `/course`
- **Enrollment**: `/enrollment`
- **GPA (student)**: `/student/{id}/gpa`

> Note: Your app runs with contextPath `/uni`, so every path below is relative to `http://localhost:8087/uni`.

---

## Endpoints

### Student
| Method | URL | Query Params | Body (JSON) | Notes |
|---|---|---|---|---|
| GET | /student | `max`, `offset` | – | List students. Returns `items`, `total`, `max`, `offset` |
| GET | /student/{id} | – | – | Get one student |
| POST | /student | – | `{ "name": "Alice", "email": "alice@example.com" }` | Create student |
| PUT | /student/{id} | – | `{ "name": "New Name" }` | Update student |
| DELETE | /student/{id} | – | – | Delete student (204) |
| GET | /student/{id}/gpa | – | – | Compute & return GPA |

### Course
| Method | URL | Query Params | Body (JSON) | Notes |
|---|---|---|---|---|
| GET | /course | `max`, `offset` | – | List courses |
| GET | /course/{id} | – | – | Get one course |
| POST | /course | – | `{ "title": "Algorithms 101", "code": "CS101", "credits": 3, "description": "Optional" }` | Create course |
| PUT | /course/{id} | – | `{ "title": "New Title" }` | Update course |
| DELETE | /course/{id} | – | – | Delete course (204) |
| (Filter) | /course?studentId=1 | `studentId` | – | *Optional*: courses for a student (if added) |

### Enrollment
| Method | URL | Query Params | Body (JSON) | Notes |
|---|---|---|---|---|
| GET | /enrollment | `max`, `offset`, `studentId`, `courseId` | – | List enrollments; supports filters |
| GET | /enrollment/{id} | – | – | Get one enrollment |
| POST | /enrollment | – | `{ "studentId": 1, "courseId": 2, "grade": 88.5 }` | Enroll student in course |
| PUT | /enrollment/{id} | – | `{ "grade": 91 }` | Update enrollment (e.g., grade) |
| DELETE | /enrollment/{id} | – | – | Delete enrollment (204) |

---

## Status Codes
- **200 OK** – Successful read/update
- **201 Created** – Successful creation (returns created entity)
- **204 No Content** – Successful delete (no body)
- **400 Bad Request** – Missing/invalid parameters
- **404 Not Found** – Resource not found
- **422 Unprocessable Entity** – Validation errors (returns `errors`)

---

## cURL Examples

### Create Student
```bash
curl -X POST "http://localhost:8087/uni/student" \
  -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"name":"Alice","email":"alice@example.com"}'
```

### Create Course
```bash
curl -X POST "http://localhost:8087/uni/course" \
  -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"title":"Algorithms 101","code":"CS101","credits":3}'
```

### Enroll Student to Course
```bash
curl -X POST "http://localhost:8087/uni/enrollment" \
  -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"studentId":1,"courseId":1,"grade":88.5}'
```

### Filter Enrollments
```bash
curl -X GET "http://localhost:8087/uni/enrollment?studentId=1" -H "Accept: application/json"
curl -X GET "http://localhost:8087/uni/enrollment?courseId=1" -H "Accept: application/json"
```

### Student GPA
```bash
curl -X GET "http://localhost:8087/uni/student/1/gpa" -H "Accept: application/json"
```

---

## Test Checklist (copy/paste in PR)
- [ ] GET /student
- [ ] POST /student
- [ ] GET /student/{id}
- [ ] GET /student/{id}/gpa
- [ ] POST /course
- [ ] GET /course
- [ ] POST /enrollment
- [ ] GET /enrollment?studentId=1
- [ ] GET /enrollment?courseId=1
- [ ] PUT /enrollment/{id} (grade)
- [ ] DELETE /course/{id}