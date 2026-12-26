# Login system in Go with Gin and an embedded database

A login page with Matrix rain in front and a small Go server behind it.

![Login page](https://github.com/user-attachments/assets/5b3a5a81-e962-475a-a918-f5fc7774336f)

**[See the page](https://yashdhirajoza.github.io/Go-Login-Page/)** (the login itself needs the server on your computer)

## The database story

SQLite did not work on my machine. CockroachDB did not work either. An embedded key-value store did, in one file and with no installation: [bbolt](https://github.com/etcd-io/bbolt).

```mermaid
flowchart LR
    A["index.html"] -- "POST /login" --> B["Gin server"] --> C[("bbolt<br/>Users bucket")]
```

## Run it

```bash
go run main.go      # http://localhost:8080
```

Then open `index.html`. The server creates `user_login.db`, but there is no sign-up yet: until you add a user to the `Users` bucket, every login is refused.

> [!WARNING]
> Passwords are compared as plain text. Before any real use, store them with [bcrypt](https://pkg.go.dev/golang.org/x/crypto/bcrypt).

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
