In order to be cross-platform PSPBE uses MySql Database, however these instructions will help set up MySql instead of SQLite used by default.

## 1. Create default MVC project

```
dotnet new mvc --auth individual
```

We use authentication option in order quickly check changes in database settings

When we run the application we will see links leading to registration and login forms

```
dotnet run
```

We can register user, however the user will be added to default SQLite database, containing in the app.db file in the project root directory. 

Hitting <kbd>CTRL</kbd>+<kbd>C</kbd> stops running the application

To be able to work with MySql Database we need to install package `Pomelo.EntityFrameworkCore.MySql` or `MySql.Data.EntityFrameworkCore`. This time I have chosen Pomelo, but possibly in the future I will change my mind.

(to be continue...)