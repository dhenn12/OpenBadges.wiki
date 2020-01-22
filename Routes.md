# Routes
## API

### Login
- [x] POST sign up
- [x] POST sign in
- [x] POST sign out
- [x] POST refresh token
- [x] POST request reset password
- [x] POST reset password

### User
- [x] GET me
- [x] PUT me (user information)
- [x] PUT me (assigne badge)
- [x] DELETE one user
- [x] PUT course (register)

### Admin
- [x] POST sign up (adminAuthorization?)
- [x] POST sign in
- [x] GET all users
- [x] GET one user
- [x] GET all participants of a course
- [x] GET all badges (params: userId, issuerId, name, description)


### Course
- [x] POST create course
- [x] GET all courses (filter)
- [x] GET all users registered for the course
- [x] GET one course
- [x] PUT one course (information)
- [x] PUT one course ("DELETE" - make hidden, inactive)
- [ ] GET mail/ pdf with all Badges?

### Badge
- [x] GET all badges (params: me=true, issuerId, name, description)
- [x] GET my badges
- [x] POST one local badge
- [x] POST one global badge
- [x] PUT one local badge ???
- [x] PUT one global badge ???
- [ ] PUT one global badge ("DELETE" - make hidden, inactive)
- [ ] PUT one local badge ("DELETE" - make hidden, inactive)