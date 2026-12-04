# Exam Proctoring: Database

MySQL schema and sample data for an online exam system.

## Tables

| Table | Purpose |
|---|---|
| `exam` | Exams, with title, duration and question count |
| `question` | Multiple-choice questions linked to an exam, with four options and the correct one |
| `record` | A user's score for an exam |
| `user` | Accounts, linked to a user type |
| `usertype` | Roles: `admin` and `student` |

## Set up

```bash
mysql -u root -p -e "CREATE DATABASE exams;"
mysql -u root -p exams < exams.sql
```

## Note

The accounts in `exams.sql` are sample data for local testing only. Do not reuse these credentials, and store hashed passwords in any real deployment.
