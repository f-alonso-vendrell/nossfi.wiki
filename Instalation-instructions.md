1. Clone the repository
2. bundle update
3. Rake db:migrate
4. Add a secret token
5. Configure

Configure your database as needed. Follow any of the docs to use other databases. Follo docs on how to execute the migrations to set up the database.

This implementation uses mailcatcher, if you plan to use a real database server configure in your <environment>.rb

config.action_mailer.default_url_options

config.action_mailer.delivery_method

config.action_mailer.smtp_settings

Also it is recommended to use SSL in doing so change

config.force_ssl = true

Change the admin email (currently no special privilege except being able to see /admin) and the regexp of allowed users

config.admin_email = 'admin@your domain'

config.loginval = 'a email regexp to match your nossfi domain'

Change email used for notifications ( config/initializers/devise.rb )

config.mailer_sender = 'admin@your domain'

bcrypt issue: ruby 2.2.2 windows 10
http://stackoverflow.com/questions/33588735/loaderror-cannot-load-such-file-bcrypt-ext-on-windows-2008-x64-server

6. Start rails server

7. Change /public/starthere.html to let users what this nossfi is about
