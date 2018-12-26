After I created the 'user' database and implemented the sign-in, sign-out functionality, I was unable to sign up to the application. I kept receiving errors such as 'no method, current_sign_in_at, last_sign_in_ip' -- this was due to the fact that Devise has a module called 'trackable' which essentially tracks user sign in status. 

Further down the stack trace, I discovered that this error was 'Caused by: PG::UndefinedTable: ERROR:  relation "users" does not exist.' This gave me a clue that my database had not been created. So I went into db/migrate/users_create_users.rb, and saw that the methods required by the trackable module were commented out, therefore I removed the '#-comment' marks so that the methods can be included in the table (user-database).

I then ran the command: 'bin/rails db:migrate RAILS_ENV=development,' this migrated those (tables) methods into the database and the error was fixed!

If the above does not resolve your error then try this [solution](https://stackoverflow.com/questions/33008187/devise-error-undefined-method-current-sign-in-ip)