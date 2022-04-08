Welcome to the edge-partitioning-bipartite-graph wiki!

1. Sign up an account for Heroku
1. Create an application
1. Go to the application->resources->Add-ons to find and add Heroku Postgres
1. After we add the Heroku Postgres,connect our springboot to the Heroku Postgre database instead of local host
1. Go to Heroku Postgres-> Settings-> View credentials, to get the credentials for Springboot
1. Copy the credentials to `src->main->resources->application.properties` and change the url, username, password
1. - Url = jdbc:postgresql://<hostname in Heroku>:<port in Heroku>/<database in Heroku>
1. - Username = User in Heroku Postgres
1. - Passsword = password in Heroku Postgres
1. Run it to test whether it builds successfully 